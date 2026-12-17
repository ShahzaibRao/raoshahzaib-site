---
title: "Kubernetes v1.38 Aa Gaya — DevOps Engineer Ke Liye Asal Baatein"
description: "Kubernetes v1.38 release ki asal baatein Roman Urdu mein — Pod-level resources Stable, DRA GPU partitioning, kubectl WebSocket, streaming list aur upgrade par seedhi raaye."
slug: "kubernetes-v1-38-whats-new"
---

By Rao Shahzaib · DevOps

![Kubernetes v1.38 — The Lotus of the Heart](/images/kubernetes-v1-38-whats-new/k8s-v1.38.svg)

16 December 2026 ko Kubernetes v1.38 release ho gaya. Is release mein kul 69 enhancements hain: 12 Stable, 28 Beta aur 29 Alpha. Release ka theme hai "The Lotus of the Heart".

Har feature parhne ki zaroorat nahi. Jo cheezein ek DevOps ya platform engineer ke roz ke kaam ko asal mein badalti hain, wo ye hain.

## 1. Pod-level resources ab Stable hain

Ab tak har container ke liye alag CPU aur memory requests/limits likhna parta tha. v1.38 mein aap poore Pod ke liye ek shared budget de sakte hain, `spec.resources` ke zariye. Pod ke andar ke containers is budget ko share karte hain.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: example
spec:
  resources:
    requests:
      cpu: "500m"
      memory: "512Mi"
    limits:
      cpu: "1"
      memory: "1Gi"
  containers:
    - name: app
      image: nginx
```

Aur agar workload ki zaroorat badal jaye, to Pod ko delete karke dobara banaye baghair us ki CPU/memory requests aur limits adjust bhi kar sakte hain — in-place Pod-level resize bhi Stable ho gaya hai. Dono features Linux nodes par default enabled hain. Ek warning: agar aap ke nodes `LimitedSwap` use karte hain, to upgrade se pehle swap behavior ki tabdeeli zaroor parh lein.

Ye un teams ke liye khaas kaam ki hai jahan sidecar containers main container ke saath resources share karte hain, aur har container ka alag hisaab rakhna sirf sar dard tha.

## 2. GPU ab tukron mein bhi mil sakta hai — DRA partitionable devices Stable

Dynamic Resource Allocation (DRA) mein partitionable devices Stable ho gaye hain. Matlab: har workload ko poora GPU dena zaroori nahi. Device driver bata sakta hai ke physical device kin hisson mein bant sakta hai, workload poora device ya chhota hissa maang sakta hai, aur scheduler is baat ka khayal rakhta hai ke do conflicting partitions ek saath allocate na hon.

Is ke asal use cases NVIDIA MIG partitions on-demand banana aur multi-host TPUs schedule karna hain. AI workloads chalane walon ke liye ye seedha paisa bachane wali baat hai: chhoti inference job ko poora GPU dena ab majboori nahi rahi.

Saath mein DRA consumable capacity aur device binding conditions bhi Stable hue hain — yani ek hi device ka hissa alag alag ResourceClaims le sakte hain, aur scheduler Pod ko tab tak bind nahi karta jab tak external device ready na ho jaye.

## 3. kubectl ki streaming ab WebSocket par hai — Stable

`kubectl exec`, `attach`, `cp` aur `port-forward` ab WebSocket streaming par Stable hain. Purana protocol SPDY 2015 se deprecated tha aur bohat se proxies aur load balancers usay support hi nahi karte thay. WebSocket modern proxies ke saath behtar chalta hai.

Agar aap API server ke aage koi proxy ya load balancer lagate hain — jaise HA setup mein hota hai — to ye tabdeeli aap ke liye achi khabar hai. v1.38 mein API server aur kubelet ke feature gates ab band bhi nahi kiye ja sakte, aur kubectl ke wo environment variables bhi hata diye gaye hain jin se WebSocket opt-out hota tha.

## 4. API server ki memory par bojh kam — streaming list Stable

Bare clusters mein informers ki **list** requests kube-apiserver ko bohat memory khilati thin. Ab informers etcd se page karne ke bajaye watch kholte hain, jo API server ke watch cache se stream hoti hai, aur aakhir mein bookmark event se pata chalta hai ke informer sync ho gaya hai.

5000-node scale test mein streamed pod list ki P99 latency 60 second se gir kar taqreeban 30 second reh gayi. Jo log apna control plane khud chalate hain, un ke liye ye API server ki sehat ki seedhi behtari hai.

## 5. kuberc Stable — apni kubectl pasand alag file mein

`kuberc` file ab Stable hai. Is mein aap apne command aliases aur default flag values rakh sakte hain, kubeconfig ko chhue baghair — kubeconfig mein cluster addresses aur credentials hote hain, wahan personal habits ki jagah nahi. Command line par likha flag phir bhi default par jeet-ta hai. Is mein ye policy bhi set ho sakti hai ke kubectl kin credential plugins ko chala sakta hai, allowlist ke saath. `kubectl kuberc` command se file dekhi aur edit ki ja sakti hai.

## 6. Aane wali cheez: Dynamic Pods (Alpha)

Alpha mein ek dilchasp feature aaya hai: chalte hue Pod mein containers add aur remove karna, naye `pods/dynamic` subresource ke zariye. Ye AI agents jaisi workloads ke liye hai jo chhote kaamon ke liye baar baar naye containers shuru karte hain — har kaam ke liye naya Pod banane ke bajaye maujooda Pod reuse ho sakta hai. Abhi Alpha hai, production ke liye nahi, lekin nazar rakhne wali cheez hai.

## Beta mein khaas

- **Workload-aware scheduling** aage barha hai: topology-aware scheduling, CompositePodGroup API aur Job integration Beta mein hain. Job ki scheduling requirements ab seedha `spec.scheduling` mein likh sakte hain. Ye distributed aur ML training jobs ke liye hai jahan Pods ka ek saath ya ek hi network topology mein schedule hona zaroori hota hai. Feature abhi opt-in hai.
- **gRPC probes mein TLS** Beta mein gaya hai — health probe ab `mode: TLS` ke saath chal sakta hai.
- **Container stop signals** Pod spec mein set karna Beta mein hai — pehle ye sirf image ke andar STOPSIGNAL se hota tha, jo pre-built images mein badla nahi ja sakta tha.

## Upgrade karna hai ya rukna hai?

Meri raaye seedhi hai: naya release aate hi production cluster upgrade nahi karte. Pehle ye dekhein ke aap ke kaam ki cheez Stable hui hai ya nahi. v1.38 mein Pod-level resources, DRA partitioning aur kubectl WebSocket — ye teenon asal kaam ki hain. Lekin upgrade se pehle apne add-ons, CNI aur ingress ki v1.38 compatibility check karein, aur ek version ek waqt mein aage barhein.

Jo log Kubernetes andar se samajhna chahte hain — API server, etcd, scheduler, kubelet asal mein karte kya hain — un ke liye har release yehi sabak deta hai: features badalte rehte hain, architecture samajhna hi asal skill hai.

*Source: [Kubernetes v1.38 release blog](https://kubernetes.io/blog/2026/12/16/kubernetes-v1-38-release/)*
