---
title: "AI Infra — Chapter 9: Cost Engineering for AI Workloads"
description: "AI workloads ki cost engineering — GPU SKU pricing, purchasing models, Spot aur checkpointing, right-sizing, Standard banam PTU aur FinOps guardrails, Roman Urdu mein."
slug: "ai-infra-chapter-9-cost-engineering"
---

By Rao Shahzaib · DevOps

---

*AI Infra series, Chapter 9 of 15. Ye article Ricardo Martins ke "AI for Infra Pros" handbook ke Chapter 9 par based hai aur isi chapter ki video ka written version hai. Previous: [Chapter 8 — Security in AI Environments](/blog/ai-infra-chapter-8-security-in-ai-environments/).*

Cloud ka masla kharcha nahi hai. Cloud ka masla visibility hai. Ek `ND96isr_H100_v5` agar weekend par chalta reh jaye to taqreeban 4,700 dollar ka bill banta hai. Wahi ghalti ek aam general-purpose VM par sirf 9 dollar ki parti hai. Ye Chapter 9 hai, Cost Engineering for AI Workloads.

![Weekend bill comparison — aam general-purpose VM taqreeban 9 dollar, ND96isr_H100_v5 taqreeban 4,700 dollar](/images/ai-infra-chapter-9-cost-engineering/weekend-bill.svg)
*Wahi weekend wali ghalti — aam VM par taqreeban $9, H100 node par taqreeban $4,700. Isi liye auto-shutdown zaroori hai.*


Pichlay chapter mein hum ne security dekhi. Ab sawal ye hai ke ye sab chalana kitne ka parta hai, aur bill ko control mein kaise rakhein. Is chapter mein hum GPU costs ka hisaab lagana seekhenge, budget udane wali ghaltiyon se bachna seekhenge, aur FinOps ka wo tareeqa dekhenge jo AI ko economically sustainable rakhta hai.

## AI ki Cost Aam Cloud Cost se Mukhtalif Kyun Hai

Sab se pehle ye samajhte hain ke AI ki cost aam cloud cost se mukhtalif kyun hai. Pehli baat, GPU VMs general-purpose VMs se 10 se 500 guna zyada mehngi hoti hain. Doosri baat, training bursty hoti hai, do haftay zero GPU, phir paanch din ke liye 64 GPU. Teesri baat, token-based pricing ek doosra variable jor deti hai jo prompt ki lambai aur agent steps ke saath barhta hai. Aur chauthi baat, experimentation tez rehna chahiye, is liye guardrails automatic honay chahiyein, insani approval par nahi rukne chahiyein.

## GPU Cost Modeling

Ab GPU cost modeling. Char aam SKUs yaad rakhiye. `NC4as_T4_v3`, ek T4 GPU, 16 GB memory, taqreeban 0.53 dollar per hour, inference aur halki fine-tuning ke liye. Agar model 16 GB se bara ho to out of memory, aur bari training is par bohat slow hogi.

`NC24ads_A100_v4`, ek A100, 80 GB, taqreeban 3.67 dollar per hour, training aur inference ke liye. Is kaam ke liye H100 lena 25 guna zyada mehnga parta hai.

`ND96asr_v4`, aath A100, 320 GB, taqreeban 27.20 dollar per hour, large-scale training ke liye. Agar isay sirf inference ke liye liya to aap us InfiniBand ke paisay de rahe hain jo aap use hi nahi kar rahe.

Aur `ND96isr_H100_v5`, aath H100, 640 GB, taqreeban 98 dollar per hour, frontier training ke liye. Is se chhoti cheez ke liye ye A100 se 3 se 4 guna mehnga hai, faida mamuli sa.

| SKU | GPU | Memory | Taqreeban price | Kis kaam ke liye |
|---|---|---|---|---|
| `NC4as_T4_v3` | Ek T4 GPU | 16 GB | 0.53 dollar per hour | Inference aur halki fine-tuning |
| `NC24ads_A100_v4` | Ek A100 | 80 GB | 3.67 dollar per hour | Training aur inference |
| `ND96asr_v4` | Aath A100 | 320 GB | 27.20 dollar per hour | Large-scale training |
| `ND96isr_H100_v5` | Aath H100 | 640 GB | 98 dollar per hour | Frontier training |

Ab hisaab ke do formula yaad rakhiye. Training cost taqreeban barabar hai GPU count guna hours guna price per GPU-hour, jama storage, jama networking. Aur inference cost taqreeban barabar hai requests guna average tokens guna price per hazaar tokens.

Ek misaal dekhiye. 7B model ko 2 A100 par 18 ghante fine-tune karna taqreeban 135 dollar ka parta hai. Aur 70B model ko 8 H100 VMs par 72 ghante pre-train karna taqreeban 56 hazaar dollar. Farq sirf right-sizing ka hai.

## Purchasing Models: Pay-as-you-go, Reserved aur Spot

Ab purchasing models. Chaar tareeqay hain. Pay-as-you-go, koi discount nahi, koi commitment nahi, eviction ka koi risk nahi, experimentation ke liye best hai.

1-Year Reserved, taqreeban 30 se 40 percent discount, ek saal ki commitment, steady inference ke liye. 3-Year Reserved, taqreeban 50 se 60 percent discount, teen saal ki commitment, long-term clusters ke liye.

Aur Spot VMs, taqreeban 60 se 90 percent discount, koi commitment nahi, lekin eviction ka risk high hai. Ye fault-tolerant training ke liye hain.

| Purchasing model | Discount | Commitment | Eviction ka risk | Kis ke liye |
|---|---|---|---|---|
| Pay-as-you-go | Koi discount nahi | Koi commitment nahi | Koi risk nahi | Experimentation |
| 1-Year Reserved | Taqreeban 30 se 40 percent | Ek saal | — | Steady inference |
| 3-Year Reserved | Taqreeban 50 se 60 percent | Teen saal | — | Long-term clusters |
| Spot VMs | Taqreeban 60 se 90 percent | Koi commitment nahi | High | Fault-tolerant training |

![Purchasing models ka discount comparison — Pay-as-you-go 0%, 1-Year Reserved 30–40%, 3-Year Reserved 50–60%, Spot 60–90%](/images/ai-infra-chapter-9-cost-engineering/purchasing-models.svg)
*Discount comparison — commitment lambi to discount zyada, lekin Spot par eviction ka risk bhi sab se zyada hai.*


Ghalti kahan hoti hai? Bohat jaldi reserve kar liya to idle capacity ke paisay dete rahenge. Spot bina checkpoint ke liya to kaam zaya hoga aur ulta zyada mehnga parega. Bursty training par lambi commitment le li to unused capacity mein phans jayenge. Aur production inference Spot par chalayi to outages aayenge.

Usool ye hai. Jab tak aap ke paas 2 se 3 mahine ka utilization data na ho, reserve mat kijiye. Pay-as-you-go se shuru kijiye, measure kijiye, phir sirf wo baseline reserve kijiye jis ke baray mein aap ko yaqeen hai ke wo chalta rahega.

## Spot VMs aur Checkpointing

Ab Spot ko training ke liye istemal karna. Spot sirf tab safe hai jab aap ka framework checkpoint-and-resume support kare, durable storage par. Is ke baghair har eviction ka matlab hai shuru se dobara, aur ye pay-as-you-go se bhi mehnga par sakta hai.

Spot kab na lein? Jab deadline fixed ho. Jab checkpointing implemented na ho. Jab job ek ghante se chhoti ho. Aur jab production inference serve kar rahe hon.

Checkpoint kitni dair mein lein? Agar job 50 dollar per hour ki hai to har 15 minute mein checkpoint lein, is se rework taqreeban 12.50 dollar par cap ho jata hai. Checkpoint Blob ya Azure Files par likhiye, local SSD par nahi. Aur yaad rakhiye, Spot sirf 30 second ka notice de sakta hai, 5 minute mein likha jaane wala checkpoint zaya ho jayega.

Kabhi kabhaar eviction ke bawajood, fault-tolerant training par Spot aam taur par 50 se 80 percent ki net bachat deta hai.

## Right-Sizing: Sahi GPU Chunna

Ab right-sizing. Sab se mehnga GPU wo hai jo kuch kar hi nahi raha, ya wo kaam kar raha hai jo sasta GPU bhi kar sakta tha.

Workload ke hisaab se starting SKU ye hai. 13B tak ki inference ke liye NC T4. Is par A100 ya H100 lagana 5 se 185 guna zyada mehnga hai, faida koi nahi. 13B se 70B inference ke liye NC A100. H100 yahan us capacity ke paisay hai jis ki zaroorat hi nahi.

13B tak ki fine-tuning ke liye 1 se 2 A100. Multi-node H100 yahan bina zaroorat ki cost hai. 70B ya us se bari fine-tuning ke liye ND A100, aath GPU wala. Chhota single GPU yahan out of memory dega. Aur pre-training ke liye ND H100, kyunke sirf A100 par shayad waqt par khatam hi na ho, ya fit hi na aaye.

| Workload | Starting SKU |
|---|---|
| 13B tak ki inference | NC T4 |
| 13B se 70B inference | NC A100 |
| 13B tak ki fine-tuning | 1 se 2 A100 |
| 70B ya us se bari fine-tuning | ND A100, aath GPU wala |
| Pre-training | ND H100 |

![Right-sizing ladder — 13B tak inference ke liye NC T4, 13–70B ke liye NC A100, fine-tuning aur pre-training ke liye baray SKU](/images/ai-infra-chapter-9-cost-engineering/right-sizing.svg)
*Right-sizing ladder — chhota kaam chhotay GPU par, bara GPU sirf jab workload waqai usay maangay.*


Measure kaise karein? Agar GPU compute utilization 30 percent se neechay rehta hai, ya memory 50 percent se neechay, to ya SKU oversized hai ya data pipeline bottleneck hai. Scale up karne se pehle measure kijiye.

Aur ek production gotcha. Har dev aur test GPU VM par auto-shutdown hona chahiye. Ek H100 node Friday shaam se Monday subah tak chalta rahe to taqreeban 4,700 dollar. Har experiment ko owner aur expected end date ke saath tag kijiye. Date guzar jaye aur koi jawab na de to deallocate kar dijiye.

## Azure OpenAI Pricing: Standard banam PTU

Ab Azure OpenAI ki pricing, Standard banam PTU. Standard pay-per-token hai, har hazaar tokens ke hisaab se. Variable traffic ke liye best hai, scale to zero ho jata hai, lekin latency shared aur variable hoti hai, aur burst mein 429 errors aate hain. High sustained volume par is ki cost traffic ke saath seedhi line mein barhti rehti hai.

PTU, yani Provisioned Throughput Units, fixed hourly ya monthly cost hai. Steady high volume ke liye hai, latency dedicated aur consistent milti hai, lekin scale to zero nahi hota. Kam volume par PTU ka matlab hai idle capacity ke paisay, aur oversized PTU unused throughput ke paisay.

| | Standard | PTU (Provisioned Throughput Units) |
|---|---|---|
| Pricing | Pay-per-token, har hazaar tokens ke hisaab se | Fixed hourly ya monthly cost |
| Kis traffic ke liye | Variable traffic, scale to zero ho jata hai | Steady high volume, scale to zero nahi hota |
| Latency | Shared aur variable, burst mein 429 errors | Dedicated aur consistent |
| Cost note | High sustained volume par cost traffic ke saath seedhi line mein barhti rehti hai | Kam volume par idle capacity ke paisay, oversized PTU par unused throughput ke paisay |

PTU aam taur par tab jeetna shuru karta hai jab utilization reserved throughput ke taqreeban 60 se 70 percent ya us se zyada par sustained rahe, us model aur request shape ke liye. Capacity calculator use kijiye. Break-even model, region, cache rate aur current pricing par depend karta hai. 60 se 70 percent ko universal qanoon mat samajhiye.

Aur hybrid bhi chalta hai. Baseline ke liye PTU, bursts ke liye Standard.

## Kab Kya Istemal Karein

Aakhir mein ye table yaad rakhiye, kab kya istemal karein. Unpredictable experiments ke liye pay-as-you-go aur auto-shutdown. Jaldi reserve kiya to idle capacity mein phanse, auto-shutdown na lagaya to weekend ka bill.

Steady inference baseline ke liye Reserved ya PTU. Pay-as-you-go yahan zyada unit cost dega, oversized PTU idle spend.

Fault-tolerant training ke liye Spot aur checkpoint. Bina checkpoint ke Spot mein rework bachat se barh jayega, aur production inference Spot par outages degi.

High sustained token volume ke liye calculator ke baad PTU. Standard par rahe to cost traffic ke saath barhti rahegi, PTU jaldi liya to unused capacity ke paisay.

Aur dev test GPU ke liye auto-shutdown aur tagging. Policy na ho to 4 hazaar dollar se zyada ke weekend surprises tayyar hain.

| Situation | Kya istemal karein | Dhyaan dein |
|---|---|---|
| Unpredictable experiments | Pay-as-you-go aur auto-shutdown | Jaldi reserve kiya to idle capacity mein phanse, auto-shutdown na lagaya to weekend ka bill |
| Steady inference baseline | Reserved ya PTU | Pay-as-you-go zyada unit cost dega, oversized PTU idle spend |
| Fault-tolerant training | Spot aur checkpoint | Bina checkpoint ke Spot mein rework bachat se barh jayega, production inference Spot par outages degi |
| High sustained token volume | Calculator ke baad PTU | Standard par cost traffic ke saath barhti rahegi, PTU jaldi liya to unused capacity ke paisay |
| Dev test GPU | Auto-shutdown aur tagging | Policy na ho to 4 hazaar dollar se zyada ke weekend surprises tayyar hain |

Toh dosto, AI cost engineering ka khulasa ye hai. Pehle measure kijiye, phir reserve kijiye. Sahi size ka GPU chuniye, sab se bara nahi. Training ke liye Spot aur checkpoint, inference ke liye steady baseline par Reserved ya PTU. Aur har dev GPU par auto-shutdown, taake weekend aap ka budget na kha jaye.

Agli video mein hum Chapter 10 dekhenge. Milte hain agli video mein. Allah Hafiz.
