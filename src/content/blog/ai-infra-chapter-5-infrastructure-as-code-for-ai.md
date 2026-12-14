---
title: "AI Infra — Chapter 5: Infrastructure as Code for AI"
description: "Ek ghalat SKU type karne se 4,000 dollar ka nuqsan — AI infrastructure ko code mein kyun hona chahiye. Terraform, Bicep, Azure CLI, Pulumi, GPU node pool taints, governance, guardrails aur CI/CD pipelines Roman Urdu mein."
slug: "ai-infra-chapter-5-infrastructure-as-code-for-ai"
---

By Rao Shahzaib · DevOps

---

*AI Infra series, Chapter 5 of 15. Ye article Ricardo Martins ke "AI for Infra Pros" handbook ke Chapter 5 par based hai aur isi chapter ki video ka written version hai. Previous: [Chapter 4 — The GPU Deep Dive](/blog/ai-infra-chapter-4-the-gpu-deep-dive/) · Next: [Chapter 6 — Model Lifecycle and MLOps from an Infra Lens](/blog/ai-infra-chapter-6-model-lifecycle-and-mlops/).*

Pichlay chapter mein hum ne GPU ke andar ka dhancha, memory ka hisab, precision aur multi-GPU strategies samajh lein. Lekin GPU ko samajh lena aadhi baat hai; asal maharat tab saamne aati hai jab aap poora infrastructure ek command se bana sakein aur zaroorat khatam hotay hi mita sakein.

## Four Thousand Dollar ki Typo

Shuru kartay hain ek asli qissay se: **four thousand dollar ki typo**. Farz karein aap ne East US 2 mein ek AKS GPU cluster banaya—`Standard_NC6s_v3` node pool, accelerated networking, durust drivers aur taints ke saath. Training job kamyab rahi aur team khush ho gayi. Teen haftay baad wohi setup West US 3 mein chahiye. Aap portal khol kar clicks kartay hain, Slack aur wiki dekhtay hain aur do din mein setup tayar kar letay hain.

Magar type kartay huay ek ghalti ho gayi: GPU walay SKU ke bajaye `Standard_D16s_v5` likha gaya, jo aam CPU VM hai aur is mein GPU hai hi nahi. Job chalti hai, CUDA device nahi milta aur kaam CPU par sust raftaar se chalne lagta hai. Chunkay job fail nahi hoti, is liye teen din tak kisi ko khabar nahi hoti, aur tab tak taqreeban 4,000 dollar is VM par kharch ho chukay hotay hain jo is kaam ke liye bana hi nahi tha.

Yahan se ye sabaq milta hai ke AI infrastructure itna mehanga aur paicheeda hai ke isay kisi ki yaddasht ya dasti clicks ke bharosay nahi chhora ja sakta; isay code mein hona chahiye.

## AI ke Liye Infrastructure as Code Kyun Zaroori Hai

AI ke liye **Infrastructure as Code** koi izafi sahoolat nahi balkay baqa ka tareeqa hai. Aam web app mein ghalti mahinay mein thora kharch barha sakti hai, magar ghalat configure GPU cluster rozana hazaron dollar jala sakta hai. Is ki chaar bari wajohat hain:

Pehli wajah **paicheedgi** hai. Region aur subscription ke hisaab se GPU quota alag hota hai, driver aur CUDA version milanay partay hain, taints aur tolerations laganay partay hain, aur accelerated networking, InfiniBand, NVMe disks aur private endpoints jornay partay hain.

Doosri wajah **laagat** hai. Ek NVIDIA A100 VM taqreeban 3.67 dollar fi ghanta aur chaar nodes ka cluster taqreeban 14.68 dollar fi ghanta, yani din ke 350 dollar se zyada chalta hai. Infrastructure as Code se aap sirf zaroorat ke waqt resource banatay hain aur kaam hotay hi khatam kar detay hain.

Teesri wajah **reproducibility** hai. Agar mangal ko kisi model ki accuracy behtareen aayi hai, to budh ko wohi SKU, driver, network aur storage dobara banna chahiye.

Chauthi wajah **compliance aur auditability** hai. Jab code Git mein hota hai, to har tabdeeli pull request, review aur commit hash ke zariye track ho sakti hai.

![Infrastructure as Code flow: code Git mein, plan, review/PR, apply, Azure resources](/images/ai-infra-chapter-5-infrastructure-as-code-for-ai/iac-flow.svg)
*Infrastructure as Code ka flow — code Git mein, pehle plan aur review, phir apply.*

## Tools ka Landscape — Terraform, Bicep, Azure CLI aur Pulumi

Ab dekhtay hain **tools ka landscape**. **Terraform** multi-cloud ke liye industry standard hai aur is mein state file wazeh hoti hai. **Bicep** Azure ki apni declarative language hai jo ARM templates mein compile hoti hai aur is mein alag state file nahi hoti kyun ke Azure Resource Manager khud state sambhalta hai. **Azure CLI** imperative hai aur quota check karnay, features register karnay ya fori automation ke liye bohot karamad hai. **Pulumi** un teams ke liye hai jo Python, TypeScript, Go ya C# mein infrastructure likhna chahti hain. Amali duniya mein teams aksar in tools ko mila kar istemal karti hain.

![Terraform vs Bicep comparison: scope, state file aur khaas baatein](/images/ai-infra-chapter-5-infrastructure-as-code-for-ai/terraform-vs-bicep.svg)
*Terraform aur Bicep ka muqabla — farq scope aur state sambhalne ke tareeqay ka hai.*

## Terraform — Validation aur GPU Node Pool Taints

Terraform mein provider, variables aur validation blocks bohot faida mand hotay hain. Agar aap GPU VM size par validation laga dein ke naam `Standard_N` se shuru ho, to ghalat SKU bill aanay se pehlay plan ke marhalay mein hi pakra jata hai. AKS cluster mein system node pool ke saath auto-scaling wala GPU node pool, Cilium networking aur **`sku=gpu:NoSchedule`** taint lagaya jata hai, taake monitoring ya logging jaisay non-GPU pods mehangay GPU nodes par na baithein aur sirf mumasil toleration walay pods hi wahan jayein.

## Bicep, Governance aur Guardrails

Bicep mein alag state file ki jhanjhat nahi rehti, NVIDIA driver extension se drivers khud ba-khud install ho saktay hain, aur modules pattern se poori tanzeem mein meyaari setup dobara istemal kiya ja sakta hai. Is ke saath governance aur guardrails bhi zaroori hain: Azure Policy, wazeh naam rakhnay ke patterns jaisay `rg-{project}-{env}` ya `aks-{project}-{env}`, tagging hikmat-e-amli—khaas taur par tajarbaat ka kharch alag jannay ke liye—aur manzoor shuda module registries.

## CI/CD Pipelines aur Hands-on Workflow

CI/CD pipelines mein GitHub Actions ke saath OIDC authentication aur plan, approve, apply pattern istemal hota hai. Aur hands-on mein pehlay GPU quota check karein, phir Terraform initialize karein, plan mein resources aur SKU dekhein, apply karein, cluster mein taint aur GPU ki tasdeeq karein, aur kaam mukammal honay par clean up zaroor karein; yahan tak ke development clusters ko weekend par schedule ke zariye khatam kar ke kharch 65 percent tak ghataya ja sakta hai.

![CI/CD pipeline stages: commit, validate, plan, approval, deploy, monitor](/images/ai-infra-chapter-5-infrastructure-as-code-for-ai/cicd-pipeline.svg)
*AI infrastructure ki CI/CD pipeline — validate aur plan ke baghair deploy nahi hota.*

Ab jab infrastructure code mein aa chuka hai, to aglay chapter yani Chapter 6 mein hum dekhein gay ke isi platform par chalnay walay models ka lifecycle aur MLOps infrastructure ki nazar se kaisay sambhala jata hai. Miltay hain Chapter 6 mein. Allah Hafiz.
