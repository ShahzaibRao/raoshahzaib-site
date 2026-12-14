---
title: "AI Infra — Chapter 4: The GPU Deep Dive"
description: "7 billion model FP16 mein sirf 14 GB hai, phir 40 GB A100 par CUDA out of memory kyun aata hai? Parameters, gradients, optimizer states, activations, precision, quantization aur multi-GPU strategies — GPU memory ka poora hisab Roman Urdu mein."
slug: "ai-infra-chapter-4-the-gpu-deep-dive"
---

By Rao Shahzaib · DevOps

---

*AI Infra series, Chapter 4 of 15. Ye article Ricardo Martins ke "AI for Infra Pros" handbook ke Chapter 4 par based hai aur isi chapter ki video ka written version hai. Previous: [Chapter 3 — Compute: Where Intelligence Comes to Life](/blog/ai-infra-chapter-3-compute-where-intelligence-comes-to-life/) · Next: [Chapter 5 — Infrastructure as Code for AI](/blog/ai-infra-chapter-5-infrastructure-as-code-for-ai/).*

Raat ke do bajay phone bajta hai aur Slack par message aata hai ke training job crash kar gaya hai. Error aata hai **CUDA out of memory**. Team lead pareshan ho kar poochhta hai ke hamara model to seven billion parameters ka hai, FP16 mein bas 14 GB banta hai, aur hamare paas 40 GB wala A100 GPU hai, phir memory kyun khatam ho gayi?

Jab aap VM mein login kar ke `nvidia-smi` chalatay hain to memory 100 percent bhari nazar aati hai. Hisab lagatay hain to baat samajh nahi aati ke 14 GB ka model 40 GB kaise bhar sakta hai. Asal raaz ye hai ke jab koi kehta hai model itne GB ka hai, to wo sirf save hui checkpoint file ka size bata raha hota hai. Training ke dauran us se 4 se 8 guna zyada memory lagti hai, kyun ke GPU memory mein sirf model nahi baitha hota.

## GPU Memory ke Chaar Bunyadi Alfaaz

Is se pehle ke hum hisab lagayein, chaar bunyadi alfaaz ka matlab bilkul seedhay aur aasan andaz mein samajh letay hain, taake aagay chal kar koi lafz ajnabi na lagay.

Pehli cheez hai **model parameters** ya weights. Aasan lafzon mein ye model ki wo seekhi hui qadrein hain jin ki madad se wo koi jawab ya prediction deta hai. 7 billion parameters ko agar FP16, yani per parameter 2 bytes mein rakhein, to ye taqreeban 14 GB bantay hain. Agar aap ne inhein hi kam andaza lagaya to pehle step mein out of memory aa jayegi.

Doosri cheez hai **gradients**. Jab model jawab deta hai aur ghalti ka andaza lagata hai, to backpropagation ke dauran har parameter ke liye ek gradient banta hai jo batata hai ke us weight ko kitna aur kis simt mein badalna hai. Gradients ki jagah bhi taqreeban parameters jitni hi hoti hai, yani 7 billion par mazeed taqreeban 14 GB.

Teesri cheez hai **optimizer states**, aur ye asal chhupa hua qatil hai. Adam optimizer har parameter ke saath do izafi qadrein sambhalta hai: momentum, yani gradients ki chalti average, aur variance, yani gradients ke square ki chalti average. Ye aam taur par FP32 mein mahfooz hoti hain. 7 billion parameters ke liye 4 bytes zarb 2 states ka matlab hai taqreeban 56 GB sirf optimizer ke liye. Yehi wajah hai ke 40 GB ka A100 GPU akele kabhi fit nahi ho pata.

Chauthi cheez hai **activations**. Forward pass ke dauran neural network ki har layer jo darmiyani nataij paida karti hai, unhein backpropagation ke liye mahfooz rakha jata hai. Ye batch size aur sequence length ke hisaab se 8 se 20 GB tak ja sakti hain. Sequence lambi ho ya batch bara ho to training ke beech mein out of memory aa sakta hai.

## Total Memory ka Formula aur Gradient Checkpointing

Ab total memory ka formula yoon banta hai: parameters jama gradients jama optimizer states jama activations. 7 billion model ke liye ye sab mila kar taqreeban 92 se 104 GB banta hai. Isi liye 80 GB ka A100 bhi tang par jata hai aur humein do GPUs ya ZeRO ki zaroorat parti hai. Aur agar activation memory bohot zyada ho jaye to **gradient checkpointing** kaam aati hai. Is mein hum saari activations mahfooz karne ke bajaye kuch dobara hisab kar letay hain, jis se taqreeban 20 se 30 percent speed lagti hai lekin activation memory 60 se 80 percent tak bach jati hai.

![7B model training GPU memory breakdown: parameters 14 GB, gradients 14 GB, optimizer 56 GB, activations 8-20 GB](/images/ai-infra-chapter-4-the-gpu-deep-dive/gpu-memory-breakdown.svg)
*7 billion model ki training memory ka hisab — sab se bara hissa optimizer states ka hai, is liye 14 GB ka model 92 se 104 GB tak le jata hai.*

## GPU ke Andar ka Dhancha — SMs, HBM aur Cache

GPU ke andar ka dhancha bhi ek seedhay model se samajh lein. GPU mein streaming multiprocessors yani SMs hotay hain jin ke andar cores aur cache hotay hain; A100 mein 108 aur H100 mein 132 SMs hotay hain. Jaise CPU mein cache layers raftaar par asar dalti hain aur RAM gunjaish tay karti hai, waise hi GPU mein HBM tay karti hai ke model samaye ga ya nahi, aur cache o cores tay kartay hain ke kaam kitni tezi se hoga.

## Precision — FP32, TF32, BF16 aur FP16

Ab baat kartay hain **precision** ki, yani har number ko kitni bits aur bytes mein zahir kiya jaye. Isay bilkul tasveer ke meyaar ki tarah samjhein: FP32 full precision aur master weights ke liye 4 bytes leti hai, jaise uncompressed RAW tasveer, jo baray models ki training mein fit nahi aati. TF32 internally 19 bits aur storage mein 32 bits leti hai aur A100 ya is se upar ke cards mein matrix zarb ke liye default hoti hai. BF16 2 bytes leti hai aur training ke liye pasandeeda hai kyun ke is ki range FP32 jaisi hoti hai. FP16 bhi 2 bytes leti hai, jo loss scaling ke saath training aur inference mein chalti hai, magar baghair loss scaling ke overflow ka khatra rehta hai.

## Quantization — INT8 aur INT4

Phir aati hai quantization, yani numbers ko chhota kar ke memory aur kharch ghatana. INT8 1 byte leti hai aur quantized inference ke liye aati hai, lekin training mein istemal ho to quality tabah ho sakti hai. INT4 sirf aadha byte leti hai aur aggressive inference quantization ke liye hoti hai, jis se quality gir sakti hai aur training ke liye ye bilkul mauzoon nahi hai. Amali taur par scratch se training ya fine-tuning ke liye BF16 mixed, kam latency inference ke liye INT8 ya FP16, kam laagat inference ke liye GPTQ ya AWQ ke saath INT4, aur puranay legacy code ke liye FP32 mauzoon rehti hai.

![Precision ladder: FP32 4 bytes, BF16/FP16 2 bytes, INT8 1 byte, INT4 0.5 bytes](/images/ai-infra-chapter-4-the-gpu-deep-dive/precision-ladder.svg)
*Precision ki seedhi — har step par memory aadhi hoti hai, lekin quality ka trade-off saath aata hai.*

| Format | Bytes | Istemal |
| --- | --- | --- |
| FP32 | 4 bytes | Full precision aur master weights; purana legacy code |
| TF32 | Storage mein 32 bits (internally 19 bits) | A100 ya is se upar matrix zarb ke liye default |
| BF16 | 2 bytes | Training ke liye pasandeeda — range FP32 jaisi |
| FP16 | 2 bytes | Loss scaling ke saath training aur inference; baghair loss scaling overflow ka khatra |
| INT8 | 1 byte | Quantized inference; training mein quality tabah ho sakti hai |
| INT4 | 0.5 bytes | Aggressive inference quantization (GPTQ / AWQ); quality gir sakti hai, training ke liye mauzoon nahi |

## Multi-GPU Strategies — Data, Tensor aur Pipeline Parallelism

Jab model ek GPU mein na aaye ya training mein din lag jayein, to kaam ko **multi-GPU strategies** ke zariye banta jata hai. Data parallelism mein har GPU par poora model hota hai aur data bant kar chalaya jata hai. DeepSpeed ZeRO aur Fully Sharded Data Parallel yani FSDP memory tornay walay tareeqay hain: ZeRO-1 optimizer states, ZeRO-2 optimizer states aur gradients, aur ZeRO-3 ya FSDP parameters, gradients aur optimizer states sab ko tukron mein bant detay hain. Isi wajah se 7 billion model jo ek A100 80 GB par bhi tang tha, aath A100 40 GB GPUs par ZeRO-3 ke saath aaram se train ho sakta hai.

Tensor parallelism ke liye NVLink lazmi hai, PCIe par ye bekar ho jati hai. Pipeline parallelism mein network ka bojh kam hota hai magar latency ki hassasiyat zyada hoti hai. Aur bohot baray models mein in sab ko mila kar 3D parallelism banti hai, jahan GPU memory, NVLink, InfiniBand aur storage sab ba-waqt dabao mein aatay hain. Agar model 1 billion se kam ho to single GPU ya 1 se 8 GPUs par data parallelism aur PCIe kafi hai, 1 se 10 billion par DP jama ZeRO-2 ke saath 4 se 16 GPUs aur NVLink behtar hai, 10 se 70 billion par 8 se 64 GPUs par ZeRO-3 ya FSDP ke saath NVLink aur InfiniBand chahiye, aur 70 se 200 billion plus par 64 se 512 plus GPUs par 3D parallelism ke saath NVLink aur InfiniBand donon zaroori hain.

![Multi-GPU strategies: Data Parallel, Tensor Parallel, Pipeline Parallel, ZeRO/FSDP](/images/ai-infra-chapter-4-the-gpu-deep-dive/multi-gpu-strategies.svg)
*Chaar multi-GPU strategies — model ya data ko GPUs mein bantne ke mukhtalif tareeqay.*

## Software Stack aur Troubleshooting

Aakhir mein software stack aur troubleshooting ki baat bhi zehen mein rakhein. Sab se upar model code hota hai, phir framework jaise PyTorch, TensorFlow ya JAX, phir cuDNN aur NCCL, aur neechay CUDA toolkit aur driver aatay hain. Kisi bhi layer ka mismatch error ya ghalat nateeja de sakta hai. NVLink ki tasdeeq ke liye ND series SKU, durust driver aur support ka dhyan rakhein, jabke NC aur NV series mein PCIe hota hai. Aur GPU naslon ka farq bhi samjhein: Ampere mein TF32 aur sparsity, Hopper mein FP8 aur Transformer Engine, aur Blackwell mein FP4, 192 GB HBM fi GPU aur NVLink 5.0 aata hai.

Ab jab aap ko parameters, gradients, optimizer, activations, precision aur multi-GPU strategies ki bunyad samajh aa gayi hai, to aglay chapter yani Chapter 5 mein hum Part II shuru karein gay aur dekhein gay ke AI ke liye Infrastructure as Code kaise banaya jata hai. Miltay hain Chapter 5 mein. Allah Hafiz.
