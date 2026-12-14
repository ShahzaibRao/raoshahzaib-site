---
title: "AI Infra — Chapter 1: Why AI Needs You"
description: "AI infra series ka pehla chapter: GPU VMs, TPM, data/model/infrastructure layers, GPU sprawl ke risks aur Azure par GPU SKU aur quota check karna — Roman Urdu mein."
slug: "ai-infra-chapter-1-why-ai-needs-you"
---

By Rao Shahzaib · DevOps

---

*AI Infra series, Chapter 1 of 15. Ye article Ricardo Martins ke "AI for Infra Pros" handbook ke Chapter 1 par based hai aur isi chapter ki video ka written version hai. Next: [Chapter 2 — Data: The Fuel That Powers Everything](/blog/ai-infra-chapter-2-data-the-fuel-that-powers-everything/).*

Kya tum ne kabhi socha hai ke ek AI model ko asal mein chalane ke liye peeche kya chahiye hota hai? Mujhe ye sawaal aaya tha ek Monday ki subah, jab Slack par ek message aaya.

Subah ke 8 baj kar 47 minute ho rahe hain. Monday ka din hai. Main aadhi coffee pee chuka hoon aur network redesign ka ek Terraform plan dekh raha hoon. Tabhi Slack ping hota hai—data science team ke lead ka message hai.

Wo likhte hain: "Humein Wednesday tak 8 GPU VMs chahiye ek fine-tuning job ke liye. Model inference API ke liye ek private endpoint bhi chahiye, aur TPM ki monitoring bhi set kar do. Shukriya."

Main message dobara parhta hoon. GPU VMs theek hai. Fine-tuning samajh aata hai. Private endpoint main ne sau dafa banaya hai, monitoring mera roz ka kaam hai. Lekin ye TPM kya hai? Trusted Platform Module to nahi hai... acha, Tokens Per Minute! Yani LLM ki throughput batane wala metric. Us waqt mujhe ye term nahi pata thi, lekin ek baat foran samajh aa gayi thi: is poori request ka baaki sab kuch to pure infrastructure hi hai.

## AI Bhi Ek Workload Hai

Dekho, hype ko side par rakhte hain aur seedhi baat karte hain. AI bhi aakhir mein ek workload hi hai. Ye compute khata hai, storage khata hai, aur network khata hai—bilkul waisi hi, jaisi wo har workload khati hai jo tum ne aaj tak manage ki hai. Farq sirf shape ka hai: zyada parallel compute, bara dataset, aur thore alag performance metrics.

## AI, Machine Learning Aur Deep Learning

AI, Machine Learning, aur Deep Learning ka farq bohot simple hai. AI sab se bara umbrella hai. Uske andar aati hai Machine Learning, jahan system data se khud pattern seekhta hai. Aur uske andar aati hai Deep Learning—neural networks ki kai layers, jo images, audio, aur language jaisi cheezein samajhti hain.

Har AI system teen layers par khara hota hai, aur teeno tum pehchante ho. Pehli Data, jo model ko seekhne ke liye examples deti hai—tumhari duniya mein ye storage hai, Blob, Data Lake, NFS, ya databases. Doosri Model, jo pattern seekhta hai aur predictions deta hai—ye tumhari application hai, jaise ek compiled binary jo compute par chalta hai. Aur teesri Infrastructure, jo sab kuch neeche se chalati hai—compute, network, security, observability—aur ye hissa tum ho.

![Diagram: AI workload ki layers — application, model, GPU compute, data/storage, network/identity](/images/ai-infra-chapter-1-why-ai-needs-you/ai-workload-layers.svg)
*AI system ki layers — neeche wali teen layers infra engineer sambhalta hai.*

Ab ek chhota sa translation samajh lo jo is poori series mein kaam aayega. Trained model ek compiled binary ya static artifact hai, jo build ho kar deploy hota hai. Training ek lamba chalne wala batch job hai, jo compute khata hai, data parhta hai, aur ek output model deta hai. Inference ek API call hai, request aati hai, model process karta hai, response jata hai—bilkul kisi microservice ki tarah. Fine-tuning ek existing binary ko apne data ke hisaab se patch ya tune karna hai, aur Model registry models ke liye versioned storage hai, bilkul Container Registry ki tarah.

| AI Term | Infra Equivalent |
|---|---|
| Trained model | Compiled binary / static artifact |
| Training | Lamba chalne wala batch job |
| Inference | API call (microservice ki tarah) |
| Fine-tuning | Existing binary ko patch / tune karna |
| Model registry | Container Registry (versioned storage) |

Aur jab meeting mein data science team epochs, hyperparameters, ya loss functions ki baat kare, to ghabrana mat. Ye unke tuning knobs hain—jaise tumhare connection pool sizes, cache TTLs, ya autoscale thresholds. Tum ko unke knobs master karne ki zaroorat nahi hai. Tum ko bas ye samajhna hai ke unke knobs tumhari infrastructure se kya maangte hain.

## Kya Naya Hai, Kya Same Rehta Hai

Ab dekhte hain ke AI mein kya naya aata hai aur kya same rehta hai. Compute mein CPU ke saath ya uski jagah GPUs aate hain—jaise NVIDIA T4, A100, ya H100. Storage mein Data Lakes, high-throughput tiers, aur fast scratch ke liye local NVMe aate hain. Networking mein InfiniBand aata hai—400 se 800 Gb per second per GPU tak. Aur cost mein Per VM per hour ki jagah per GPU per hour ka hisaab chalta hai, jo CPU se 10 se 30 guna mehenga ho sakta hai.

![Diagram: CPU ke few powerful cores vs GPU ke thousands of small parallel cores](/images/ai-infra-chapter-1-why-ai-needs-you/cpu-vs-gpu.svg)
*CPU ke chand powerful cores sequential kaam karte hain, GPU ke hazaron chhote cores parallel math chalate hain.*

Lekin jo nahi badalta, wo zyada important hai. Security nahi badalti—GPU VM ko bhi NSG chahiye, inference API ko bhi authentication chahiye. Networking nahi badalti—VNets, subnets, DNS, load balancing, sab wahi hai. IaC nahi badalti—Terraform ho ya Bicep, GPU VMs bhi cloud resources hi hain. Aur incident response nahi badalta—raat 2 bajay inference API down ho to triage to kisi ko karna hi hai, aur wo aksar tum hi hoge.

## Teen Teams, Teen Classic Problems

AI projects mein aksar teen teams ka context alag hota hai. Developers app aur APIs dekhte hain, lekin GPU infra se door rehte hain. Data scientists model banate hain, lekin production ops, security, aur cost se door rehte hain. Aur infra engineers reliability, security, aur cost dekhte hain, lekin AI ki vocabulary aur model lifecycle se door rehte hain.

Jab in mein common language na ho, to teen classic problems hoti hain. Pehli ungoverned GPU sprawl—data scientist portal se chaar `Standard_NC24ads_A100_v4` VMs utha leta hai, na tags, na auto-shutdown, na budget alert, teen haftay baad bhi chal rahi hain, kisi ko yaad nahi kis ne banayi thin, mahine ka bill 35,000 dollar se ooper nikal aata hai. Doosri exposed inference endpoint—test ke naam par model API ko public IP par expose kar diya jata hai, na private endpoint, na WAF, na API management. Aur teesri observability blind spot—team sirf model accuracy dekhti hai, infra health nahi, jab latency 200 millisecond se 8 second par jump karti hai, to kisi ko pata nahi hota ke masla model mein hai, GPU mein hai, ya network mein.

## 13,000 Dollar Wali Kahani

Mujhe ek kahani sab se zyada yaad rehti hai. Ek team ne Friday afternoon ko 8 `Standard_ND96asr_v4` VMs—A100 GPUs wali—spin up keen, ek training run ke liye jo Saturday subah tak khatam hona tha. Raat 3 bajay training job crash ho gaya, checkpoint storage ki misconfiguration ki wajah se. Lekin VMs chalti rahin. Na auto-shutdown tha, na budget alert. October 2026 ke East US pay-as-you-go rate ke hisaab se—taqreeban 27 dollar 20 cent per hour per VM—Monday subah tak 60 ghantay ka idle GPU time jama ho gaya. Lagbhag 13,000 dollar ka nuqsan. Baad mein ek infra engineer ne auto-shutdown lagaya, 5,000 dollar par budget alert set kiya, aur checkpoints ko Blob lifecycle policies ke saath manage kiya. Taqreeban 15 minute ka kaam tha, aur aage chal kar lagbhag 8,000 dollar bach gaye.

## Tum Zero Se Shuru Nahi Kar Rahe

Achi baat ye hai ke tum zero se shuru nahi kar rahe. VM provisioning, networking, Kubernetes, storage, IaC, monitoring, security, cost governance, incident response—ye sab skills AI infra mein seedha transfer hoti hain.

![Diagram: AI infrastructure ke gird infra engineer ke kaam — GPU clusters, data pipelines, networking, security, cost governance](/images/ai-infra-chapter-1-why-ai-needs-you/infra-roles.svg)
*AI infrastructure ke gird infra engineer ke paanch bare kaam.*

Gap kaafi chhota hai. Tum ko bas GPU basics seekhne hain, jaise NC, ND, NV families, CUDA compatibility, aur VRAM as a capacity constraint. Model lifecycle seekhna hai ke training se le kar deployment tak flow kya hota hai. Aur AI observability seekhni hai, yani tokens per second, time-to-first-token, GPU utilization, aur VRAM pressure. Ek baat clear rakho: tum ko Python, TensorFlow, ya PyTorch seekhne ki zaroorat nahi hai. Tum ko sirf ye samajhna hai ke wo tools infrastructure se kya maangte hain. Agar data scientist kahe ke meri job ko NVLink ke saath 8 A100 GPUs aur 2 TB NVMe scratch chahiye, to tum ko SKU map karna aana chahiye.

## Career Ke Chaar Rastay

Career ke chaar clear rastay hain. AI Infrastructure Engineer jo GPU compute, storage, aur networking sambhalta hai; MLOps Engineer jo model lifecycle, automation, aur CI/CD sambhalta hai; AI Cloud Architect jo end-to-end platform design aur governance dekhta hai; aur AI Platform Engineer jo internal self-serve platforms banata hai, aksar Kubernetes ke aas-paas. Main khud Kubernetes aur platform side se aata hoon, is liye mera rasta AI Platform Engineer wala hai—lekin pehla step sab ka same hai.

## Terminal Par: GPU SKUs Aur Quota

Chalo ab terminal par chalte hain. Pehli command chalate hain: `az vm list-skus --location eastus2 --size Standard_N --output table`. Yahan humein dikhta hai `Standard_NC24ads_A100_v4`—24 vCPUs, 220 GB RAM, aur ek A100 GPU 80 GB ke saath. Neeche `Standard_ND96asr_v4`—96 vCPUs, 900 GB RAM, aur 8 A100 GPUs. Aur NV series mein `Standard_NV36ads_A10_v5`. Yahin se clear hota hai ke kis region mein kaunsi SKU available hai aur NC, ND, NV ka kya role hai.

Ab doosri command chalate hain quota check karne ke liye: `az vm list-usage --location eastus2 --query "[?contains(name.value, 'NCS') || contains(name.value, 'NDS') || contains(name.value, 'NVS')]" --output table`. Maalo `Standard NCASv3 Family` mein current use 0 hai aur limit 24 hai, ya `Standard NDASv4 Family` mein limit 96 hai. 0 dekh kar ghabrana nahi—wo current usage hai, limit tumhara quota hai. Aur agar quota 0 ho, to deploy se pehle quota increase request daalni parti hai. GPU quota approval mein 24 se 72 ghantay lag sakte hain—is liye Wednesday ki deadline ho to Tuesday ka wait mat karna.

Aur output mein jo GPU specs dikhte hain—jaise A100 80 GB, V100 16 GB, A10 24 GB—yehi VRAM wali capacity limit hai. Model run karne ke liye uska VRAM mein fit hona zaroori hai; fit na ho to OOM, yani Out of Memory aata hai. Chahe single GPU wala NC ho ya 8-GPU wala ND, math wahi rehti hai—bas scale barh jata hai. Pehle workload ki demand dekho, hardware limit se match karo, phir SKU pick karo.

## Khulasa

To aaj ka khulasa bohot seedha hai. AI ek infra workload hai, koi jaadu ya mystery nahi. Data storage hai, model app hai, aur infrastructure tumhari zimmedari hai. Nayi cheezein aati hain jaise GPUs, InfiniBand, aur tokens, lekin core infra fundamentals nahi badalte. Python ya ML theory ke baghair bhi tum strong AI infra engineer ban sakte ho, agar tum demands aur hardware limits ko samajhte ho.

Agli video, Chapter 2 mein, hum us fuel ko dekhenge jo is sab ko chalata hai: data. Data raw storage se trained model tak kaise flow karta hai, aur I/O bottleneck aksar teams ko itni dair se kyun pakar mein aata hai. Milte hain Chapter 2 mein. Allah Hafiz.
