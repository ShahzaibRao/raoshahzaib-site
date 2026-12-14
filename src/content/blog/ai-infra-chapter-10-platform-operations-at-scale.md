---
title: "AI Infra — Chapter 10: AI Platform Operations at Scale"
description: "AI platform operations at scale — multi-tenancy, RBAC, ResourceQuota, NetworkPolicy, GPU scheduling, priority classes, Kueue, Volcano, SLO tiers, GitOps fleet management aur self-service onboarding, Roman Urdu mein YAML ke saath."
slug: "ai-infra-chapter-10-platform-operations-at-scale"
---

By Rao Shahzaib · DevOps

---

*AI Infra series, Chapter 10 of 15. Ye article Ricardo Martins ke "AI for Infra Pros" handbook ke Chapter 10 par based hai. Previous: [Chapter 9 — Cost Engineering for AI Workloads](/blog/ai-infra-chapter-9-cost-engineering/). Next: [Chapter 11 — Azure OpenAI: Tokens, Throughput, and Provisioned Capacity](/blog/ai-infra-chapter-11-azure-openai-tokens-throughput-and-provisioned-capacity/).*

Ek aisi cheez ki baat karte hain jo har infra engineer ke saath kabhi na kabhi hoti hai. Is article mein Kubernetes ki YAML files bhi chalayenge, aur har file ko aasan zubaan mein samjhayenge.

## Ek kahani se shuru karte hain

Chhe mahine pehle aap ne ML team ke liye ek GPU VM banayi thi. Drivers lagaye, storage mount ki, aur aage barh gaye. Ek aam request thi.

Aaj aap ke paas chaar teams hain. Teen AKS clusters. Kai darjan GPU node pools. Aur Azure OpenAI ke kai endpoints. Har team apne resources chahti hai, apni quota chahti hai, apna SLA chahti hai.

Aur aap ke Slack DMs ab help desk ban chuke hain. "Aur GPUs kab milenge?" "Meri training job Pending kyun hai?" "Saare A100 kaun use kar raha hai?" Aap ka poora din jawab dene mein guzarta hai, engineering kab karenge?

Ye wo mor hai jahan har infra team pahunchti hai. Pehle aap AI projects ko support karte the. Ab aap khud AI platform ka bottleneck ban gaye hain. Hal ye nahi ke aur mehnat karein. Hal ye hai ke aisa system banayein jahan teams khud apna kaam kar saken, aur control phir bhi aap ke paas rahe.

## Project se platform ka safar

Platform engineering koi nayi cheez nahi. Aap ye web apps, databases aur CI/CD ke saath pehle se karte aaye hain. Idea simple hai: reusable aur self-service infrastructure banao, jise teams bina ticket ke use karen. Isay golden path kehte hain, yaani ek tested raasta jis par chal kar team code se production tak pahunch jaye.

AI mein bhi wohi usool hai. Bas ab web apps aur SQL databases ki jagah GPU compute, model registries aur inference endpoints hain.

Lekin sab kuch self-service nahi hona chahiye. Faisla do cheezon par hota hai: ghalti ka nuksaan kitna bara ho sakta hai, aur cost kitni hai.

| Self-service rakhiye | Approval ke saath rakhiye |
| --- | --- |
| Dev aur test namespaces | Production inference endpoints |
| Chhote GPU allocations, 1 se 2 GPUs | Bari training jobs, 8 ya zyada GPUs |
| Jupyter notebooks | Naye clusters |
| Datasets ke liye storage | Azure OpenAI endpoints |

Rule of thumb simple hai. Agar ghalti ka nuksaan chand sau dollar se kam hai aur minutes mein wapas ho sakta hai, toh self-service. Agar mehnge resources, production traffic ya doosri teams par asar ho sakta hai, toh gate lagayiye.

## Multi-tenancy: ek infrastructure, kai teams

Yahan balance banana hota hai. Isolation kam hogi toh ek team ki bekabu job sab ko bhookha maar degi. Isolation zyada hogi toh aap kai darjan clusters sambhaal rahe honge aur GPU utilization kharab hogi.

| Isolation level | Cost | Security boundary | Kis ke liye |
| --- | --- | --- | --- |
| Namespace | Sab se sasta | Kam | Un teams ke liye jin par aap bharosa karte hain |
| Node pool | Darmiyana | Darmiyani | Dedicated GPU types ke liye |
| Cluster | Mehnga | Zyada | Jahan compliance needs alag hon |
| Subscription | Sab se mehnga | Sab se zyada | Regulated workloads aur alag billing |

![Isolation ke chaar levels — namespace sab se sasta lekin security boundary kam, subscription sab se zyada isolation lekin sab se mehnga](/images/ai-infra-chapter-10-platform-operations-at-scale/isolation-levels.svg)
*Isolation ke chaar levels — sasta chahiye to namespace, pakki boundary chahiye to cluster ya subscription.*

Aksar organizations hybrid par pahunchti hain: ek ya do shared clusters, jin mein har team ka namespace aur dedicated GPU node pool hota hai, aur production inference aur regulated workloads ke liye alag clusters.

Ab teen cheezein lagate hain: RBAC, quota aur network policy.

### RBAC: team ko sirf apne namespace tak rakhna

`team-data-science-role.yaml`:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  namespace: team-data-science
  name: gpu-workload-role
rules:
  - apiGroups: [""]
    resources: ["pods", "services", "configmaps", "persistentvolumeclaims"]
    verbs: ["get", "list", "create", "delete", "watch"]
  - apiGroups: ["batch"]
    resources: ["jobs"]
    verbs: ["get", "list", "create", "delete"]
  - apiGroups: ["apps"]
    resources: ["deployments"]
    verbs: ["get", "list", "create", "update", "delete"]
```

Is file ko aasan zubaan mein samjhte hain.

`kind: Role` aur `namespace: team-data-science` ka matlab hai ke ye permission sirf is namespace ke andar chalti hai, poore cluster par nahi.

`rules` mein likha hai ke team kya kar sakti hai. Pehla rule: pods, services, configmaps aur storage claims dekh sakti hai, bana sakti hai aur delete kar sakti hai. Doosra rule: jobs bana aur hata sakti hai. Teesra rule: deployments bana, update aur delete kar sakti hai. Matlab team apne namespace mein kaam kar sakti hai, lekin doosri teams ya cluster ki settings ko haath nahi laga sakti.

```bash
kubectl apply -f team-data-science-role.yaml
```

Ab sirf role bana dena kaafi nahi. Isay team ke Entra ID group se bind karna parta hai.

`team-data-science-rolebinding.yaml`:

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  namespace: team-data-science
  name: gpu-workload-binding
subjects:
  - kind: Group
    name: "<entra-group-object-id>"
    apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: Role
  name: gpu-workload-role
  apiGroup: rbac.authorization.k8s.io
```

Yahan `subjects` mein team ka Entra ID group hai, aur `roleRef` mein wo role jo us group ko milega. Group ka object ID apni wali lagayiye.

```bash
kubectl apply -f team-data-science-rolebinding.yaml
```

### Quota: warna ek team saare GPUs kha jayegi

`team-data-science-quota.yaml`:

```yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  namespace: team-data-science
  name: gpu-quota
spec:
  hard:
    requests.cpu: "64"
    requests.memory: 256Gi
    requests.nvidia.com/gpu: "8"
    limits.cpu: "128"
    limits.memory: 512Gi
    limits.nvidia.com/gpu: "8"
    pods: "50"
```

`hard` ka matlab hai pakki hadd. Is team ke paas zyada se zyada 8 GPUs, 64 CPU cores ki requests, 256 GiB memory ki requests, aur 50 pods hain. Wo isay jaise chahe baant sakti hai: ek job mein 8 GPUs, ya aath jobs mein 1 1 GPU. Lekin total se zyada nahi.

```bash
kubectl apply -f team-data-science-quota.yaml
kubectl describe resourcequota gpu-quota -n team-data-science
```

Doosri command dikhati hai ke quota mein se kitna use ho chuka hai aur kitna bacha hai.

Ek production gotcha. ResourceQuota sirf scheduling ke waqt kaam karti hai. Agar aap quota ko current usage se neeche kar dein, toh chalte hue pods band nahi honge, lekin naye pods reject ho jayenge. Is liye quota badalna ho toh maintenance window mein badaliye.

### Network: ek team ki traffic doosri se alag

`deny-cross-namespace.yaml`:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  namespace: team-data-science
  name: deny-other-namespaces
spec:
  podSelector: {}
  policyTypes:
    - Ingress
  ingress:
    - from:
        - podSelector: {}
```

Yahan `podSelector: {}` ka matlab hai ye policy namespace ke saare pods par lagti hai. `policyTypes: Ingress` kehta hai ke hum andar aane wali traffic control kar rahe hain. Aur `ingress` rule mein `from: podSelector: {}` ka matlab hai: sirf isi namespace ke pods se traffic aa sakti hai. Baaki saari namespaces se traffic band.

Shared services, jaise model registry ya monitoring, ke liye aap ko alag se rules add karne parenge.

```bash
kubectl apply -f deny-cross-namespace.yaml
```

## GPU scheduling: yahan asli takleef shuru hoti hai

GPUs mehngi bhi hain aur limited bhi. Ek NC24ads A100 v4 East US mein taqreeban 3 dollar 67 cent per hour ki hai. Jab 20 nodes aur 4 teams hon, toh Kubernetes ka seedha first-come-first-served scheduling jhagre paida karta hai. Training jobs ghanton tak GPUs pakri rehti hain. Inference bhookhi reh jati hai. Aur data scientist ek saath 10 jobs bhejta hai aur sochta hai sirf 2 kyun chal rahi hain.

### Pehla step: har GPU job mein requests aur limits

`training-job.yaml`:

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: bert-fine-tuning
  namespace: team-nlp
spec:
  template:
    spec:
      containers:
        - name: trainer
          image: myregistry.azurecr.io/bert-trainer:v2.1
          resources:
            requests:
              cpu: "8"
              memory: 32Gi
              nvidia.com/gpu: "4"
            limits:
              cpu: "16"
              memory: 64Gi
              nvidia.com/gpu: "4"
      restartPolicy: Never
      tolerations:
        - key: "sku"
          operator: "Equal"
          value: "gpu"
          effect: "NoSchedule"
      nodeSelector:
        accelerator: nvidia-a100
```

Ye file kuch is tarah padhiye.

`kind: Job` ka matlab hai ye ek batch kaam hai jo khatam hota hai, jaise training.

`resources.requests` mein hum Kubernetes ko batate hain ke is job ko kam se kam 8 CPU, 32 GiB memory aur 4 GPUs chahiye. `limits` mein upar ki hadd hai.

Ek tip: GPU ki requests aur limits hamesha barabar rakhiye, jaise yahan dono 4 hain. CPU aur memory ki tarah GPU overcommit nahi hota.

`tolerations` aur `nodeSelector` mil kar tay karte hain ke job kahan chalegi. GPU nodes par aksar ek "taint" lagi hoti hai, jo aam pods ko door rakhti hai. `tolerations` kehta hai "mujhe us taint se masla nahi." Aur `nodeSelector` kehta hai "mujhe sirf A100 wale node par chalna hai."

```bash
kubectl apply -f training-job.yaml
kubectl get pods -n team-nlp
```

Agar GPU nodes nahi hain toh pod Pending mein dikhega. Ye wohi Pending hai jis ke baare mein sab Slack par poochte hain.

### Doosra step: priority classes

`priority-classes.yaml`:

```yaml
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: production-inference
value: 1000000
globalDefault: false
preemptionPolicy: PreemptLowerPriority
description: "Production model-serving workloads — never preempted by training."
---
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: scheduled-training
value: 100000
globalDefault: false
preemptionPolicy: PreemptLowerPriority
description: "Scheduled training jobs with deadlines."
---
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: exploratory
value: 1000
globalDefault: true
preemptionPolicy: Never
description: "Interactive notebooks, experiments — can be preempted."
```

Teen levels hain. `value` jitna bara, workload utni zaroori. Production inference ki value 10 lakh hai, scheduled training ki 1 lakh, aur exploratory ki sirf 1,000.

`preemptionPolicy: PreemptLowerPriority` ka matlab hai ke ye workload zaroorat par chhoti priority wali workload ko hata kar jagah le sakti hai. Yani production inference training ko hata sakti hai, aur training notebooks ko.

Aur exploratory par `preemptionPolicy: Never` hai. Matlab wo kisi ko nahi hatati, bas intezar karti hai. Is se 50 notebooks ek doosre ko hatane ki daur mein nahi phansti. `globalDefault: true` ka matlab hai jis pod par priority na likhi ho, usay yehi mil jati hai.

```bash
kubectl apply -f priority-classes.yaml
```

![GPU scheduling ke teen hisse — priority classes tay karti hain kaun pehle, Kueue queue mein rokta hai, Volcano gang scheduling se sab ek saath shuru karta hai](/images/ai-infra-chapter-10-platform-operations-at-scale/gpu-scheduling.svg)
*GPU scheduling — priority classes, Kueue ki queue aur Volcano ki gang scheduling mil kar jhagra khatam karte hain.*

### Teesra step: Kueue, yaani job queue

Kubernetes ko job queue samajh nahi aati. Agar aap 100 training jobs bhejein aur capacity sirf 10 ki ho, toh Kubernetes 100 pending pods bana deta hai. Kueue is ka hal hai.

`cluster-queue.yaml`:

```yaml
apiVersion: kueue.x-k8s.io/v1beta1
kind: ClusterQueue
metadata:
  name: gpu-cluster-queue
spec:
  namespaceSelector: {}
  resourceGroups:
    - coveredResources: ["cpu", "memory", "nvidia.com/gpu"]
      flavors:
        - name: a100-spot
          resources:
            - name: "cpu"
              nominalQuota: 128
            - name: "memory"
              nominalQuota: 512Gi
            - name: "nvidia.com/gpu"
              nominalQuota: 16
        - name: a100-ondemand
          resources:
            - name: "cpu"
              nominalQuota: 64
            - name: "memory"
              nominalQuota: 256Gi
            - name: "nvidia.com/gpu"
              nominalQuota: 8
  preemption:
    withinClusterQueue: LowerPriority
---
apiVersion: kueue.x-k8s.io/v1beta1
kind: LocalQueue
metadata:
  namespace: team-nlp
  name: team-nlp-queue
spec:
  clusterQueue: gpu-cluster-queue
```

Is file mein do queues hain.

Pehli, `ClusterQueue`. Ye poore cluster ki capacity sambhalti hai. `flavors` mein do tarah ki capacity hai: `a100-spot` jis mein 16 GPUs hain, aur `a100-ondemand` jis mein 8 GPUs. `nominalQuota` wo hissa hai jo is queue ka apna hai. Aur `preemption: LowerPriority` kehta hai ke queue ke andar bari priority wali job chhoti priority wali ko hata sakti hai.

Doosri, `LocalQueue`. Ye team ki apni queue hai, namespace `team-nlp` mein. `clusterQueue` batata hai ke ye kis ClusterQueue se judi hai. Team apni jobs yahan submit karti hai, aur ClusterQueue global capacity dekhti hai.

Natija ye ke "100 pending pods" wala masla khatam. Jobs queue mein rehti hain, scheduler par bojh nahi parta, aur jagah milte hi priority ke hisaab se andar jati hain.

```bash
kubectl apply -f cluster-queue.yaml
```

### Chautha step: Volcano, gang scheduling

Distributed training mein kai nodes par kai GPUs ek saath start hone chahiye. Normal Kubernetes 4 mein se 3 pods schedule kar sakta hai, aur wo teenon chauthi ke intezar mein GPUs pakre baithe rehte hain.

`distributed-training-volcano.yaml`:

```yaml
apiVersion: batch.volcano.sh/v1alpha1
kind: Job
metadata:
  name: distributed-llm-training
  namespace: team-nlp
spec:
  minAvailable: 4
  schedulerName: volcano
  plugins:
    svc: ["--publish-not-ready-addresses"]
  tasks:
    - replicas: 4
      name: worker
      template:
        spec:
          containers:
            - name: trainer
              image: myregistry.azurecr.io/llm-trainer:v1.0
              resources:
                requests:
                  nvidia.com/gpu: "4"
                limits:
                  nvidia.com/gpu: "4"
              env:
                - name: WORLD_SIZE
                  value: "4"
          restartPolicy: OnFailure
```

Yahan sab se zaroori line hai `minAvailable: 4`. Iska matlab: jab tak chaaron workers ke liye jagah na ho, koi worker shuru mat karo. Ya sab ek saath, ya koi nahi. Isay gang scheduling kehte hain.

`schedulerName: volcano` Kubernetes ko batata hai ke is job ko default scheduler nahi, Volcano schedule karega. `replicas: 4` ka matlab chaar workers, har ek 4 GPUs ka. Aur `WORLD_SIZE` training framework ko batata hai ke total chaar workers hain.

Distributed training mein GPU hours zaya hone ki ye sab se aam wajah hai, aur Volcano isay rok deta hai.

```bash
kubectl apply -f distributed-training-volcano.yaml
```

## Quota aur capacity

Yaad rakhiye, quota kai layers par hoti hai, aur kisi ek par bhi atak gaye toh kaam ruk jata hai.

| Layer | Quota kahan hoti hai |
| --- | --- |
| 1. Azure subscription | Regional vCPU quota, jo cloud admin deta hai |
| 2. AKS cluster | Node pool ki scaling limits |
| 3. Kubernetes namespace | ResourceQuota |
| 4. Kueue | ClusterQueue |
| 5. Team | LocalQueue |

Production inference jo scheduling delay nahi seh sakti, uske liye Azure Capacity Reservation use kijiye. Is se guarantee milti hai ke us VM size ki capacity aap ke region mein maujood hogi.

```bash
az capacity reservation group create \
  --resource-group rg-ai-platform \
  --name crg-inference-prod \
  --location eastus

az capacity reservation create \
  --resource-group rg-ai-platform \
  --capacity-reservation-group crg-inference-prod \
  --name cr-a100-inference \
  --sku Standard_NC24ads_A100_v4 \
  --capacity 4
```

Pehli command ek group banati hai. Doosri us group mein 4 A100 VMs ki capacity reserve karti hai. Dhyan rakhiye, reserved capacity ke paise dene parte hain, chahe use karein ya na karein. Lekin real-time inference ke liye ye sauda aksar faide ka hota hai.

GPU allocation jo self-service limit se upar ho, uske liye halka phulka approval workflow banayiye. Koi GitHub issue template ya Teams form jo Logic App ko trigger kare. Is mein poochiye: kaun si team, kitne GPUs, kitne din, training ya inference, aur business justification. Maqsad bureaucracy nahi, visibility hai. Aap ko bari allocations pehle pata honi chahiye, quota khatam hone ke baad nahi.

Aur quota napne ke liye ye command:

```bash
az vm list-usage --location eastus \
  --query "[?contains(name.value,'NC') || contains(name.value,'ND')].{Name:name.localizedValue, Current:currentValue, Limit:limit}" \
  --output table
```

Ye command NC aur ND families ki current usage aur limit ek table mein dikhati hai. Alert 80 percent par lagayiye. 80 par aap ke paas increase mangne ka waqt hota hai. 95 par aap ek training job door hain hard stop se.

Aur GPU quota increase mein din lag sakte hain. Request tab daaliye jab usage 60 percent par ho, 90 par nahi.

## SLO: inference endpoints ke liye "achha" kya hai

Agar SLO nahi hai, toh har latency spike fire drill ban jata hai, aur har team ka workload "critical" lagta hai.

Teen tiers hain. Ye sirf misaal hain, har jagah ke liye pakke targets nahi.

| Tier | P99 latency | Availability | Throughput | Kis ke liye |
| --- | --- | --- | --- | --- |
| Real-time | 200 millisecond se kam | 99.95% | 1,000 se zyada requests/second | Customer-facing chat aur search ranking |
| Near-real-time | 2 second se kam | 99.9% | 100 se zyada requests/second | Content moderation aur recommendations |
| Batch | Ek ghante se kam | 99.5% | Job-based | Document processing aur embeddings |

Har workload ko ek tier de dijiye. Isi se architecture tay hota hai. Real-time ko autoscaling aur capacity reservation chahiye. Batch Spot par bhi chal sakta hai.

Phir error budget. 99.9 percent availability ka matlab hai mahine mein taqreeban 43 minute ka downtime. Ye aap ka budget hai. Agar pehle hafte mein 50 percent budget khatam ho gaya, toh changes rok kar reliability par kaam kijiye. Budget healthy ho, toh deployments aur experiments ki jagah hai.

### Health probes

Model containers aise tareeqon se fail hote hain jo normal health checks pakar nahi paate. Container chal raha hota hai, lekin model load nahi hua. Ya GPU kharab hai. Ya inference bekar jawab de rahi hai.

`inference-deployment.yaml` (partial):

```yaml
livenessProbe:
  httpGet:
    path: /health
    port: 8080
  initialDelaySeconds: 120
  periodSeconds: 30
  failureThreshold: 3
readinessProbe:
  httpGet:
    path: /ready
    port: 8080
  initialDelaySeconds: 60
  periodSeconds: 10
  failureThreshold: 2
startupProbe:
  httpGet:
    path: /health
    port: 8080
  initialDelaySeconds: 30
  periodSeconds: 10
  failureThreshold: 30
```

Teen probes hain.

`livenessProbe` poochti hai: "container zinda hai?" Har 30 second baad `/health` check hota hai, aur 3 baar fail hua toh container restart.

`readinessProbe` poochti hai: "kya ye traffic lene ke liye tayyar hai?" Har 10 second `/ready` check hota hai. Fail hua toh traffic is pod ko nahi bheji jati.

Aur `startupProbe` model load hone tak intezar karti hai. Ye 10 second ke gap se 30 baar try karti hai, yaani 5 minute tak.

Ek production gotcha. Bare models ko GPU memory mein load hone mein 5 se 10 minute lag sakte hain. `startupProbe.failureThreshold` itna bara rakhiye ke sab se bare model ka load time cover ho jaye. Warna Kubernetes container ko marta rahega aur wo restart loop mein phans jayega.

Aur jab model overload ya down ho, toh error mat do, graceful degradation kijiye. Chaar tareeqe hain. Fallback model: primary slow ho toh chhoti, tez model par bhej do. Cached responses: aam sawalon ka purana jawab de do. Queue: request ko queue mein rakh lo aur client ko "processing" bata do. Aur circuit breaker: failing endpoint par traffic bhejna band kar do taake wo sambhal sake.

## Fleet management aur GitOps

Bare scale par ek cluster nahi hota, kai hote hain.

| Cluster | Region | Maqsad | GPUs | Scaling |
| --- | --- | --- | --- | --- |
| prod-inference-eastus | East US | Real-time serving | A100, A10G | Capacity reserved |
| prod-inference-westeu | West Europe | Real-time serving, DR | A100, A10G | Capacity reserved |
| training-eastus | East US | Training, fine-tuning | A100, H100 | Spot + on-demand |
| dev-eastus | East US | Dev/test, notebooks | T4, A10G | Sirf Spot |

Har cluster ka ek maqsad hai, aur wohi us ki configuration tay karta hai. Ek cluster se sab kuch karwane ki koshish mat kijiye. Chaar focused clusters sambhalna ek bhari cluster se aasan hai.

Ab sawal ye hai ke in sab ko consistent kaise rakhein? Jawab hai GitOps.

Idea simple hai. Cluster ki poori configuration Git repository mein hoti hai. Har cluster us repo se khud apni configuration kheenchta hai, aur Git se match karta hai. Change karna hai? Pull request banayiye, review hoga, merge hoga, aur har cluster khud update ho jayega. Koi kubectl apply haath se chalane ki zaroorat nahi. Is ke liye do tools mashhoor hain: Flux aur ArgoCD.

`fleet-config` repo ka folder structure:

```text
fleet-config/
├── base/
│   ├── namespaces/
│   ├── rbac/
│   ├── resource-quotas/
│   ├── network-policies/
│   ├── priority-classes/
│   └── kueue/
├── clusters/
│   ├── prod-eastus/
│   │   ├── kustomization.yaml
│   │   └── patches/
│   ├── prod-westeurope/
│   │   ├── kustomization.yaml
│   │   └── patches/
│   └── dev-eastus/
│       ├── kustomization.yaml
│       └── patches/
```

Is structure ko dekhiye. `base` folder mein wo cheezein hain jo har cluster mein ek jaisi hain: namespaces, RBAC, quotas, network policies, priority classes aur Kueue. Yaani wohi YAML files jo humne abhi dekhi hain, yahan Git mein rakhi hain.

`clusters` folder mein har cluster ka apna folder hai. Us mein `kustomization.yaml` batati hai ke `base` se kya lena hai, aur `patches` mein sirf wo farq hain jo is cluster ke liye alag hain. Maslan dev cluster ki quota chhoti aur prod ki bari.

Is ka fayda dekhiye. Naya team jodna hai? `base` mein uska namespace aur quota bana dijiye, pull request merge kijiye, aur har cluster agle sync par utha lega. Kisi cluster mein kisi ne haath se kuch badal diya? GitOps usay wapas Git jaisa kar deta hai.

![Fleet aur GitOps — fleet-config repo ke base folder se har cluster apni configuration kheenchta hai, prod East US, prod West Europe aur dev](/images/ai-infra-chapter-10-platform-operations-at-scale/fleet-gitops.svg)
*GitOps — ek repo, base mein shared configuration, har cluster apna folder follow karta hai.*

Chaliye ek cluster ko Flux se Git se jodte hain.

```bash
flux bootstrap github \
  --owner=<your-github-user-or-org> \
  --repository=fleet-config \
  --branch=main \
  --path=clusters/prod-eastus \
  --personal

flux get kustomizations
```

Pehli command cluster mein Flux install karti hai, GitHub repo se jodti hai, aur `--path=clusters/prod-eastus` ka matlab hai ke ye cluster us folder ko follow karega. Is ke baad cluster us path ki configuration khud apply karta rehta hai. Doosri command dikhati hai ke Flux ne Git se kya kya sync kiya aur sab theek hai ya nahi.

### Upgrades aur GPU drivers

GPU drivers ke ilawa CUDA, container runtime aur Kubernetes ke versions bhi sab clusters mein coordinate karne parte hain. Version mismatch "dev mein chalta hai, prod mein nahi" wale bugs ki sab se bari wajah hai.

Ek compatibility matrix rakhiye jis mein har cluster ke har component ka exact version likha ho. Jab data scientist kahe ke job dev par chalti hai aur prod par fail hoti hai, toh pehle yehi dekhiye.

Ek tip: production clusters ke versions barabar rakhiye, aur dev cluster ko ek version aage rakhiye. Naya CUDA kisi training framework ko tora toh aap ko dev mein pata chale, do hafte ki production training ke beech mein nahi.

GPU driver upgrades sab se khatarnak kaam hain. Kharab driver silent data corruption, kernel panic ya poora GPU fail kar sakta hai. Ek gotcha: kabhi sab clusters par ek saath upgrade mat kijiye. Canary strategy lagayiye. Pehle dev cluster par upgrade, 48 ghante validation workloads. Phir ek production cluster par, aur 48 ghante intezar. Phir baaqi sab par. Silent GPU errors ko training loss curves mein nazar aane mein din lag sakte hain.

Aur drivers ko boot ke waqt install mat kijiye, wo slow aur fragile hota hai. Azure Image Builder ya Packer se aisi VM image banayiye jis mein drivers pehle se hon, taake har node par wahi version ho.

## Observability: sab kuch ek nazar mein

Multiple clusters hon toh ek jagah se dekhna zaroori hai. Azure Monitor Container Insights clusters ka data jama kar sakta hai, lekin GPU ke liye DCGM Exporter ko central Prometheus ya Azure Monitor Managed Prometheus mein bhejna behtar hai.

Ye metrics centralize kijiye aur alerts lagayiye:

| Metric | Alert threshold | Matlab |
| --- | --- | --- |
| GPU utilization | Ek ghante tak 20% se neeche | Paise barbaad |
| GPU memory | 95% se upar | OOM ka khatra |
| GPU temperature | 83 degree se upar | Garam GPU |
| Inference latency P99 | SLO se upar | Endpoint slow |
| Kueue pending jobs | 50 se zyada | Queue lambi |
| Node pool utilization | 85% se upar | Capacity tang |
| Quota consumption | 80% se upar | Increase mangne ka waqt |

Top-level Grafana dashboard 10 second mein teen sawalon ka jawab de. Kya kuch toota hua hai? Kya kuch zaya ho raha hai? Aur kya kuch khatre mein hai? Aur drill-down aise ho ke "prod-eastus par GPU utilization kam hai" se seedha "team-nlp ke namespace mein 4 GPUs ek khatam ho chuki job ke liye pakri hui hain" tak pahunch saken.

Cost attribution pehle din se kijiye, baad mein lagana bohot mushkil hota hai. Har resource par team ka tag, aur Kubernetes labels consistent:

```yaml
metadata:
  labels:
    team: data-science
    project: recommendation-engine
    cost-center: cc-4521
    environment: production
```

Ye chaar labels har workload par lagayiye: kaun si team, kaun sa project, kaun sa cost center, aur kaun sa environment. In ko Azure Cost Management, Kubecost ya OpenCost mein feed kijiye, aur har mahine team aur project ke hisaab se report dijiye. Jin teams ko apna GPU kharcha dikhta hai, wo khud idle resources saaf karti hain.

Aur capacity planning. Purane utilization data se agle mahinon ka andaza lagayiye. Aur jo bare projects aane wale hain, unhein bhi pehle se shamil kijiye. GPU capacity 8 se 12 hafte pehle plan kijiye, taake quota increase, reserved instances aur naye node pools ke liye waqt ho.

## Self-service: Slack wapas aap ka

Team onboarding ticket nahi, pull request hona chahiye. Terraform modules ya Backstage templates banayiye jo ek hi baar mein sab kuch bana dein: namespace aur quota, RBAC, network policies, Kueue LocalQueue, Container Registry access, storage, aur team ke namespace ke monitoring dashboards.

```bash
terraform apply -var="team_name=robotics" \
  -var="gpu_quota=4" \
  -var="cpu_quota=32" \
  -var="memory_quota=128Gi" \
  -var="aad_group_id=<group-object-id>" \
  -target=module.team_onboarding
```

Ek command, paanch minute. Team ke paas wo sab hai jo use chahiye. Koi ticket nahi, koi intezar nahi, koi Slack message nahi.

Aur data scientists ko Docker images ya Kubernetes manifests nahi chahiye, unhein GPU wala notebook chahiye. JupyterHub on AKS mein wo ek profile chunte hain, jaise "2 A100, PyTorch, CUDA", launch dabate hain, aur GPU wala notebook mil jata hai. VS Code Dev Containers mein repo clone karte hi poora environment ready. Aur training job templates mein wo bas script, dataset aur GPUs ki ginti batate hain, aur platform Job manifest bana kar Kueue mein submit kar deta hai aur logs ka link bhej deta hai.

Ye wohi pattern hai jo aap pehle dekh chuke hain. VMs containers bane, containers serverless functions bane, aur ab GPU access ek dropdown profile ban raha hai.

## Checklist

- Har team ki isolation boundary tay ho
- ResourceQuotas har namespace par
- RBAC Entra ID groups ke saath
- Network policies
- Priority classes
- Kueue aur Volcano
- Capacity reservations
- Quota alerts 80 percent par
- SLO tiers aur health probes
- GitOps se fleet management
- GPU driver upgrades canary ke saath
- Central observability
- Cost attribution
- Self-service onboarding

## Nichod

Aap AI environment bana chuke hain, ab AI platform chalana hai. Aur platform ka matlab hai: teams khud kaam karen, aur control aap ke paas rahe. RBAC, quotas, network policies, priority classes, Kueue, Volcano, SLOs aur GitOps, jab ye sab jagah par hon, toh aap Slack help desk se nikal kar asli platform engineer ban jate hain.
