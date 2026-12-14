---
title: "AI Infra — Chapter 3: Compute: Where Intelligence Comes to Life"
description: "Training vs inference, CUDA aur Tensor Cores, Azure GPU VM families (NC, ND, NV) ki pricing, SKU availability vs quota aur pehli GPU VM banana — Roman Urdu mein."
slug: "ai-infra-chapter-3-compute-where-intelligence-comes-to-life"
---

By Rao Shahzaib · DevOps

---

*AI Infra series, Chapter 3 of 15. Ye article Ricardo Martins ke "AI for Infra Pros" handbook ke Chapter 3 par based hai aur isi chapter ki video ka written version hai. Previous: [Chapter 2 — Data: The Fuel That Powers Everything](/blog/ai-infra-chapter-2-data-the-fuel-that-powers-everything/). Next: [Chapter 4 — The GPU Deep Dive](/blog/ai-infra-chapter-4-the-gpu-deep-dive/).*

Kya tum ne kabhi notice kiya hai ke do din mein khatam hone wali training job sirf 90 minute mein poori ho sakti hai, aur farq fast GPU se nahi balkay sahi GPU chunne aur unhein sahi tareeqay se jorne se parta hai? Mujhe ye baat tab samajh aayi jab ML team ke liye ek training cluster deploy hua.

Tasveer dekho: ML team ne training ke liye GPU cluster manga, aur tum ne aath Standard_D16s_v5 VMs spin up kar deen—har ek mein 64 vCPUs, 128 GiB RAM, aur premium SSD storage. Kagaz par kaafi taqat lagti hai. Team ne training script chalayi, progress bar dikhati hai ke 47 ghantay lagenge, CPUs 100 percent par hain, network kuch khaas nahi chal raha, aur koi khush nahi hai. Phir ek colleague kehta hai ke do Standard_ND96asr_v4 nodes lo—har node mein aath A100 GPUs jo 200 Gb per second InfiniBand se juray hain. Wahi job, wahi dataset, wahi code, aur kaam 90 minute mein khatam. Farq sirf GPUs ka nahi tha—ye tha ke node ke andar NVLink se data kaise chalta hai, nodes ke darmiyan GPUs kaise baat karte hain, aur InfiniBand gradient synchronization ko bottleneck banne se kaise rokta hai.

## Training vs Inference

Kisi bhi VM SKU ko chunne se pehle tumhein ye pata hona chahiye ke workload training ka hai ya inference ka. Dono ki infrastructure profile bilkul ulti hoti hai. Training batch pattern par chalti hai—ghantay, din, ya haftay—aur har GPU core ko saturate karti hai, GPU memory par bojh hota hai weights, gradients, aur optimizer states ki wajah se, scale up hoti hai, total job cost ke hisaab se count hoti hai, fail ho to last checkpoint se restart karni parti hai, aur network ke liye bohot sensitive hoti hai. Inference real-time hoti hai—milliseconds mein response chahiye—aksar ek GPU ya CPU par bhi chal sakti hai, forward pass ki wajah se compute-bound hoti hai, load balancer ke peeche replicas ke zariye scale out hoti hai, cost per request dekhti hai, drop ho to milliseconds mein retry hoti hai, aur network sensitivity moderate hoti hai. Training ko ek baray batch job ki tarah samjho aur inference ko high-traffic API endpoint ki tarah.

Har AI workload ko GPU nahi chahiye hota. Chhotay classification models, search embeddings, ya edge deployments ke liye Standard_D ya Standard_F series VMs kaafi hoti hain. Agar model system RAM mein fit aata hai aur latency 50 milliseconds se zyada chal sakti hai to pehle CPU par benchmark karo—GPUs mehenge hotay hain, zaroorat na ho to mat lagao. Provision karne se pehle team se do sawal zaroor poochho: kya training hai ya inference, aur model ka parameter size kya hai? 350 million parameter model ka inference aksar CPU par ho jata hai, 70 billion parameter model ka nahi.

## CPU vs GPU: CUDA Aur Tensor Cores

Server CPU mein 32 se 128 cores hotay hain jo complex branching logic ke liye banay hain, jabke NVIDIA H100 jaise data-center GPU mein 16,896 CUDA cores aur 528 Tensor Cores hotay hain jo parallel matrix multiplication ke liye banay hain. Neural network ki har layer mein input matrix weight matrix se multiply hoti hai, bias add hota hai, aur activation function chalta hai. CPU sequential kaam karta hai aur GPU hazaron operations ek saath chalata hai. GPU ko aise samjho jaise SmartNIC packet processing CPU se offload karta hai—CPU orchestrate karta hai aur GPU heavy math chalata hai.

CUDA cores general-purpose parallel processors hain jo kisi bhi floating-point math ke liye hotay hain, jabke Tensor Cores mixed-precision matrix multiply-and-accumulate ek clock cycle mein kartay hain. FP16 ya BF16 precision mein Tensor Cores CUDA cores ke muqablay 8 guna tak zyada throughput de saktay hain, is liye specs dekhtay waqt Tensor Core count par nazar rakho. Google TPUs aur AWS Trainium cloud-specific accelerators hain jo vendor lock-in laa saktay hain, aur FPGAs deterministic latency wale khaas inference cases mein aatay hain, lekin Azure par NVIDIA GPUs standard hain kyun ke CUDA, cuDNN, NCCL, aur TensorRT ka ecosystem sab se mazboot hai.

## Azure GPU VM Families

Ab aate hain Azure GPU VM families ki decision matrix par. Jab hum option chuntay hain to humein dekhna parta hai ke kaunsa GPU kis kaam ke liye bana hai aur uska kharch kitna aata hai.

![Chart: Azure GPU SKUs ki approx price per hour — NV6ads A10 se ND96isr H100 tak, log scale](/images/ai-infra-chapter-3-compute-where-intelligence-comes-to-life/gpu-sku-ladder.svg)
*GPU SKUs ki qeemat ka farq — chhoti inference SKU se flagship H100 training node tak (log scale).*

NC T4 v3 mein `Standard_NC4as_T4_v3` aata hai. Is mein ek T4 GPU aur 16 GiB memory hoti hai, network Ethernet hota hai, aur rate lagbhag 0.53 dollar per hour hota hai. Ye sasta inference aur dev ya test ke kaam ke liye kaafi acha rehta hai. Is ke baray bhai `Standard_NC64as_T4_v3` mein chaar T4s aur 64 GiB memory hoti hai, jo lagbhag 4.25 dollar per hour mein aata hai, aur jab ek saath kai models serve karnay hon ya batch scoring karni ho to ye kaam aata hai.

Phir ND A100 v4 ki baat karein to `Standard_ND96asr_v4` mein aath A100 GPUs hotay hain, har ek 40 GB ka, yani kul 320 GiB memory, aur saath 200 Gb per second InfiniBand hota hai. Iska rate lagbhag 27.20 dollar per hour hai, aur ye distributed training aur baray fine-tuning ke liye banaya gaya hai.

Is se bhi upar ND H100 v5 mein `Standard_ND96isr_H100_v5` aata hai. Is mein aath H100 GPUs hotay hain, har ek 80 GB ka, yani 640 GiB memory, aur 400 Gb per second InfiniBand hota hai. Rate lagbhag 98.32 dollar per hour hai, aur ye baray flagship LLM training ke kaam aata hai.

NV A10 v5 mein do options miltay hain. `Standard_NV36ads_A10_v5` poora A10 aur 24 GiB memory deta hai lagbhag 1.80 dollar per hour mein. Aur `Standard_NV6ads_A10_v5` one-sixth A10 aur 4 GiB memory deta hai lagbhag 0.45 dollar per hour mein—jo dev/test ya chhotay workloads ke liye theek rehta hai.

Aur agar GPU ki zaroorat hi nahi hai to `Standard_D16s_v5` aata hai, bina GPU ke, accelerated networking ke saath, lagbhag 0.77 dollar per hour mein—jo data preprocessing aur CPU inference ke liye kaafi hai.

| SKU | GPU | GPU Memory | Approx. $/Hour | Use |
|---|---|---|---|---|
| `Standard_NV6ads_A10_v5` | A10 (1/6) | 4 GiB | ~0.45 | Dev/test, chhotay workloads |
| `Standard_NC4as_T4_v3` | T4 | 16 GiB | ~0.53 | Sasta inference, dev/test |
| `Standard_D16s_v5` | — (CPU only) | — | ~0.77 | Data preprocessing, CPU inference |
| `Standard_NV36ads_A10_v5` | A10 (full) | 24 GiB | ~1.80 | Poora A10 GPU chahiye ho to |
| `Standard_NC64as_T4_v3` | 4× T4 | 64 GiB | ~4.25 | Kai models ek saath serve karna, batch scoring |
| `Standard_ND96asr_v4` | 8× A100 | 320 GiB (8×40) | ~27.20 | Distributed training, bara fine-tuning |
| `Standard_ND96isr_H100_v5` | 8× H100 | 640 GiB (8×80) | ~98.32 | Flagship LLM training |

Yahan ek zaroori baat yaad rakhna, jo real kaam mein bohot kaam aati hai. Purani P40-based ND-series SKUs—jaise `ND6s`, `ND12s`, `ND24s`, aur `ND24rs`—September 2023 mein retire ho chuki hain. Agar tum kahin purana template ya script utha kar deploy karoge to wo fail ho sakta hai. Lekin ye retirement NDv2 ya naye ND families par laagu nahi hoti.

## Kaunsi SKU Choose Karein

Ab choose kaise karna hai? Inference shuru karna ho to `Standard_NC4as_T4_v3` se start karo, jo INT8 aur FP16 support karta hai. Agar 10 billion parameter se kam ka model fine-tune karna hai to NVLink ke saath ek `Standard_ND96asr_v4` node aksar kaafi hota hai. Agar 70B se baray parameter model ko scratch se train karna hai to multiple `Standard_ND96isr_H100_v5` nodes chahiye hongay InfiniBand ke saath, aur DeepSpeed ya PyTorch FSDP chalana parega. Aur dev/test ke liye `Standard_NV6ads_A10_v5` ya simple CPU VMs chalao—Jupyter notebooks chalane ke liye mehanga ND quota mat phoonko.

![Chart: Per-GPU memory comparison — T4 16 GB, A10 24 GB, A100 40 GB, H100 80 GB](/images/ai-infra-chapter-3-compute-where-intelligence-comes-to-life/gpu-memory.svg)
*Per-GPU memory ka comparison — model ka VRAM mein fit hona sab se pehli shart hai.*

## SKU Availability vs Quota

Ek aur bohot zaroori farq samajh lo: kisi region mein SKU hona aur tumhare paas uska quota hona, ye do alag cheezein hain. Pehle ye command chala kar dekho ke region mein SKU hai ya nahi: `az vm list-skus --location eastus2 --resource-type virtualMachines --query "[?contains(name,'Standard_N')].{Name:name, Zones:locationInfo[0].zones, Restrictions:restrictions[0].reasonCode}" -o table`.

Uske baad alag se quota check karo: `az vm list-usage --location eastus2 -o table`. Agar region mein SKU dikh raha hai lekin tumhara N-family quota zero hai ya poora use ho chuka hai, to Azure portal mein Usage + quotas mein ja kar quota increase maangna parega.

## Workload Distribute Kab Karein

Ab dekhte hain ke workload ko distribute kab karna parta hai. Teen wajah hoti hain: ya to model itna bara hai ke ek GPU ki memory mein nahi aata, ya ek node par training bohot slow chal rahi hai, ya phir inference requests itni zyada hain ke ek VM sambhal nahi sakti.

Alag kaam ke liye alag platform aata hai. AKS microservices aur baray inference scale ke liye kaam aata hai, jahan GPU node pools, device plugin, aur taints hotay hain. Azure Machine Learning experiment tracking aur managed training clusters ke liye hota hai. VMSS homogeneous batch workloads aur custom images ke saath chalta hai. Aur Ray, DeepSpeed, ya Horovod distributed training frameworks ke liye aatay hain. AKS mein GPU node pool par `sku=gpu:NoSchedule` taint laga hota hai, is liye tumhare GPU pods mein matching toleration aur `resources.limits` mein `nvidia.com/gpu` hona zaroori hai.

## Networking: Hidden Multiplier

Networking ko halka mat lo, ye AI compute ka hidden multiplier hai. InfiniBand aur RDMA host CPU aur OS network stack ko bypass kar ke GPU-to-GPU direct memory transfer dete hain, jo multi-node training mein bohot farq daalta hai.

![Diagram: NC series single GPU PCIe/Ethernet vs ND series 8 GPUs NVLink aur InfiniBand ke saath](/images/ai-infra-chapter-3-compute-where-intelligence-comes-to-life/nd-vs-nc.svg)
*NC single-GPU inference ke liye, ND NVLink aur InfiniBand ke saath multi-GPU training ke liye.*

Accelerated Networking single-VM network latency aur jitter kam karta hai. Inference ya single-node jobs ke liye standard Ethernet ya Accelerated Networking kaam chalata hai, jabke multi-node distributed training ke liye InfiniBand chahiye. Aur proximity placement groups VMs ko data center ke andar qareeb rakhtay hain taake network latency kam rahe.

## Pehli GPU VM Banao

Ab aao, khud ek pehli GPU VM bana kar dekhtay hain. Pehle apne variables set karo: `RESOURCE_GROUP="rg-gpu-lab"`, `LOCATION="eastus2"`, `VM_NAME="vm-gpu-demo"`, aur `VM_SIZE="Standard_NC4as_T4_v3"`.

Phir quota check karo: `az vm list-usage --location $LOCATION -o table`. Uske baad resource group banao: `az group create --name $RESOURCE_GROUP --location $LOCATION`. Phir VM banao: `az vm create --resource-group $RESOURCE_GROUP --name $VM_NAME --image Ubuntu2204 --size $VM_SIZE --admin-username azureuser --generate-ssh-keys`.

Drivers daalne ka sab se behtar tareeqa Azure VM Extension hai—jaise `NvidiaGpuDriverLinux`—taake OS aur kernel ke mutabiq driver lagay, aur zaroorat par manual CUDA installation bhi kiya ja sakta hai.

Check karne ke liye VM par SSH kar ke `nvidia-smi` chalao, jis se GPU model, driver version, aur memory nazar aa jayegi. Aur jab practice ya kaam khatam ho jaye to bill bachane ke liye cleanup zaroor karo: `az group delete --name $RESOURCE_GROUP --yes --no-wait`.

## Monitoring Aur Security

Monitoring mein GPU utilization, GPU memory usage, temperature, power draw, aur NVLink ya InfiniBand throughput dekhtay rehna chahiye—agar GPU utilization kam ho to aksar data loader ya batch size ka masla nikalta hai. Security mein NSGs, private endpoints, RBAC, managed identities, aur updated drivers ya container images ka khayal rakhna parta hai.

## Khulasa

To is chapter ki main baatein yehi hain: training aur inference ki infra zarooratein bilkul alag hoti hain; jahan CPU se kaam chal sakay wahan GPU mat lo; Tensor Cores AI throughput barhatay hain; SKU availability ke saath quota pehle check karo; multi-node training ke liye NVLink, InfiniBand, aur proximity placement groups zaroori hain; aur monitoring aur cleanup se faltu GPU kharch bachaya ja sakta hai.

Agli video mein, Chapter 4 mein, hum Part II shuru karein gay aur infrastructure as code for AI dekhein gay. Milte hain Chapter 4 mein. Allah Hafiz.
