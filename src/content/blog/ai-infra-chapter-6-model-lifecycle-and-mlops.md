---
title: "AI Infra — Chapter 6: Model Lifecycle and MLOps from an Infra Lens"
description: "model_final_v2_FIXED.pt production mein kaise jaye? Model registry, deployment CI/CD pipeline, A/B testing, canary deployments, automated rollback, model supply chain security aur feature store — MLOps ek infra engineer ki nazar se, Roman Urdu mein."
slug: "ai-infra-chapter-6-model-lifecycle-and-mlops"
---

By Rao Shahzaib · DevOps

---

*AI Infra series, Chapter 6 of 15. Ye article Ricardo Martins ke "AI for Infra Pros" handbook ke Chapter 6 par based hai aur isi chapter ki video ka written version hai. Previous: [Chapter 5 — Infrastructure as Code for AI](/blog/ai-infra-chapter-5-infrastructure-as-code-for-ai/) · Next: [Chapter 7 — Monitoring and Observability for AI Workloads](/blog/ai-infra-chapter-7-monitoring-and-observability/).*

Pichlay chapter mein hum ne dekha ke AI infrastructure ko code mein kaise laya jata hai. Ab Chapter 6 mein hum dekhein gay ke us infrastructure ke upar jo models chalte hain, unka poora lifecycle aur MLOps ek infra engineer ki nazar se kaise sambhala jata hai.

## The Model That Arrived Without a Birth Certificate

Aao ek aam aur bari mushkil se shuru kartay hain: "The Model That Arrived Without a Birth Certificate". Farz karo ek data scientist team channel mein ek link bhejti hai ke ye 15 GB ka PyTorch checkpoint hai, jumay tak production mein chahiye. Folder kholo to wahan sirf ek file pari hoti hai: `model_final_v2_FIXED.pt`.

Ab sawaal shuru hotay hain: iska version kya hai? Kis data par train hua? Predictions ghalat aayin to rollback ka kya plan hai? Latency aur throughput SLA kya hai? Kaunsa framework aur CUDA version chahiye? Jawab aata hai: "Bas latest hai, mere laptop par chal raha hai, API ke peeche laga do."

Infra engineers ke liye ye koi nayi kahani nahi hai—bas kirdar badlay hain. Pehle developers compiled binary ya image de kar kehtay thay ke deploy kar do, aur us afra-tafri se bachne ke liye hum ne container registries, CI/CD pipelines, versioning, aur automated rollback banaye. Models bhi artifacts hain—baray, versioned, aur environment par depend karne walay artifacts—aur unhein bhi wahi discipline chahiye.

## Model Lifecycle, Container Lifecycle Jaisa Hi Hai

Agar tum ne kabhi container registry se image pull ki hai, Git mein tag lagaya hai, ya staging se production mein build promote kiya hai, to model lifecycle ki bunyad tumhe pehle hi aati hai. Compiled binary ya image ke barabar model checkpoint hota hai; container registry ke barabar model registry; CI build ke barabar training run; CD pipeline ke barabar model deployment pipeline; Dockerfile ke barabar training configuration; artifact signature ke barabar lineage ya provenance; aur blue-green deployment ke barabar traffic splitting wala A/B test.

Asal baat ye hai ke baghair metadata ke model file aisi hai jaise baghair tag ki container image—deploy to ho sakti hai, lekin reproduce, audit, ya safely rollback nahi ho sakti.

![Model lifecycle: data, train, evaluate, register, deploy, monitor aur retrain loop](/images/ai-infra-chapter-6-model-lifecycle-and-mlops/model-lifecycle.svg)
*Model ka poora lifecycle — data se monitor tak, aur drift aaye to dobara training ka loop.*

## Model Registry

**Model Registry** tumhari trained models ki single source of truth hoti hai, jahan weights ke saath version, metrics, lineage, aur deployment status mehfooz rehta hai. Azure ML Model Registry workspace ke saath mil kar immutable versions, tags, aur model collections deti hai taake pooray ensemble ko aik saath promote ya rollback kiya ja sakay. MLflow open-source standard hai jo PyTorch, TensorFlow, scikit-learn aur doosray frameworks ko aik common packaging format mein wrap karta hai, aur iske stages—None, Staging, Production, Archived—seedha promotion workflow se match kartay hain. Aur jab model container inference server jaisay Triton, TorchServe, ya FastAPI ke zariye serve ho raha ho, to Azure Container Registry (ACR) hi model aur container dono ka registry ban jata hai.

![MLflow model registry stages: None, Staging, Production, Archived](/images/ai-infra-chapter-6-model-lifecycle-and-mlops/registry-stages.svg)
*MLflow registry ke stages — har version promotion workflow se guzar kar production tak jata hai.*

| Stage | Matlab |
| --- | --- |
| None | Model register ho gaya hai, abhi promote nahi hua |
| Staging | Production jaisa mahol — holdout accuracy, latency aur security scans check hotay hain |
| Production | Live traffic isi version par jata hai |
| Archived | Purana version mehfooz rehta hai taake rollback mumkin ho |

Ek bari ghalti se bachna: shared drive ya blob storage ko registry mat banao, warna `model_final_v2_FIXED_actually_final.pt` jaisi files paida hoti rehti hain.

## Model Deployment ki CI/CD Pipeline

Model deployment bhi manual nahi hona chahiye—is ki bhi **CI/CD pipeline** hoti hai, jahan functional tests ke saath statistical validation bhi aati hai. Dev stage mein data scientists GPU compute par models train kartay hain aur pass honay walay models register hotay hain. Staging stage production jaisa hona chahiye—wohi VM SKU, network, aur inference server—jahan holdout data par accuracy, load par latency, aur security scans check hotay hain. Production stage mein CI/CD workflow—jaise GitHub Actions—new version aane par validation ke baad traffic shift karta hai. Is poore safar mein infra engineer compute, isolated VNets aur private endpoints, storage aur retention policies, Key Vault aur managed identity, aur monitoring o rollback triggers ka zimmedar hota hai.

## A/B Testing aur Canary Deployments

Production mein model achanak switch flip kar ke nahi daalna chahiye—**A/B testing aur canary deployments** ka istemal karo. Canary mein pehle thora traffic—jaise 90/10 se 70/30 aur phir 0/100—naye model par bheja jata hai; Azure ML managed endpoints mein `--traffic` flag isi kaam aata hai. Blue/Green mein do pooray production environments saath chaltay hain aur DNS ya load balancer switch hota hai, jis se rollback foran ho jata hai lekin deployment ke dauran cost double hoti hai. Shadow ya dark launch mein 100 percent live traffic purane model par jata hai aur aik copy naye model ko offline compare karne ke liye milti hai, jis se users ko risk nahi hota lekin inference compute double lagta hai.

![Canary deployment traffic split: 90/10, phir 70/30, phir 0/100](/images/ai-infra-chapter-6-model-lifecycle-and-mlops/canary-deployment.svg)
*Canary deployment mein traffic aahista aahista naye model par shift hota hai — 90/10 se 0/100 tak.*

Aur raat ke teen bajay insaan ke jaagne ka intezar mat karo—**automated rollback triggers** pehle se tay karo. Maslan P95 latency paanch minute tak baseline se dugni ho jaye, error rate teen minute tak 1 percent se barh jaye, ya prediction confidence distribution had se barh jaye, to traffic foran wapas purane version par chala jaye.

## Model Supply Chain Security

Ab baat **Model Supply Chain Security** ki. Model files—khaas kar jab Python pickle mein hon—executable code ki tarah bartao kar sakti hain, is liye unhein baghair bharosay ke mat chalao. Har model ka provenance ya chain of custody hona chahiye ke kis ne train kiya, kaunsa code, data, aur hyperparameters thay, kab register hua, aur kis compute o region mein chala. Models sirf private registries mein rakho, pipeline ke liye service principal secrets ke bajaye Managed Identity use karo, network isolation ke liye private endpoints rakho, aur registered versions ko immutable rakho—overwrite nahi, sirf append.

## Reproducible Training Environment

Jab data drift ya kisi bug ki wajah se dobara training karni paray, to **reproducible training environment** zaroori hota hai. Chaaro cheezein pin karni chahiyen: framework versions jaisay PyTorch aur Transformers; runtime jaisay CUDA, cuDNN, aur Python; data ka version ya snapshot; aur hardware jaisay GPU SKU aur count. Khud se CUDA stack jorne ke bajaye Azure ML curated environments ya ACPT jaisi tested base images lena zyada bharosay mand rehta hai. Storage mein intermediate checkpoints ke liye hot tier ke saath lifecycle policies, metrics ke liye experiment tracking, versioned datasets ke liye ADLS Gen2, aur code ke saath Git mein configurations rakho.

## Feature Store — Offline aur Online

Aakhir mein **Feature Store** ko infra ki nazar se dekho. Feature wo transformed data hota hai jo model ko input milta hai—jaise pichlay saat din ki average transaction—aur aik hi feature kai models ko chahiye hota hai. Offline store historical aur batch kaam ke liye hota hai, jis ke liye ADLS Gen2 achi fit hai. Online store real-time inference ke liye sub-10ms lookup deta hai, jis ke liye Azure Cache for Redis ya Cosmos DB istemal hotay hain, aur darmiyan mein aik sync pipeline—jaise Data Factory ya Spark—data materialise karti hai. Online feature store ko caching layer ki tarah treat karo kyun ke wo critical path mein aata hai.

Ab jab models ke paas versioned lifecycle, CI/CD, canary/rollback, supply chain security, aur feature store aa chukay hain, to aglay chapter yani Chapter 7 mein hum dekhein gay ke production mein chalte huay AI workloads ki **monitoring aur observability** kaise ki jati hai. Milte hain Chapter 7 mein. Allah Hafiz.
