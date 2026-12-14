---
title: "AI Infra — Chapter 9: Cost Engineering for AI Workloads"
description: "AI workloads ki cost engineering — GPU SKU pricing, purchasing models, Spot aur checkpointing, right-sizing, Standard banam PTU aur FinOps guardrails, Roman Urdu mein."
slug: "ai-infra-chapter-9-cost-engineering"
---

By Rao Shahzaib · DevOps

---

*AI Infra series, Chapter 9 of 15. Ye article Ricardo Martins ke "AI for Infra Pros" handbook ke Chapter 9 par based hai. Previous: [Chapter 8 — Security in AI Environments](/blog/ai-infra-chapter-8-security-in-ai-environments/). Next: [Chapter 10 — AI Platform Operations at Scale](/blog/ai-infra-chapter-10-platform-operations-at-scale/).*

Ek example se shuru karte hain. Ek H100 GPU VM Friday shaam ko chalta chhor dein aur Monday subah wapas aayein, toh bill hota hai taqreeban 4,700 dollar. Wahi ghalti ek aam VM ke saath ho, toh bill sirf 9 dollar. Ghalti same hai, bas VM badal gayi. Chapter 1 wali 13,000 dollar ki kahani bhi yehi thi.

Is liye aaj ka message ye hai: cloud ka masla kharcha nahi, visibility hai. Jab kharcha dikhta hai, tab hum usay control kar sakte hain.

![Weekend bill comparison — aam general-purpose VM taqreeban 9 dollar, ND96isr_H100_v5 taqreeban 4,700 dollar](/images/ai-infra-chapter-9-cost-engineering/weekend-bill.svg)
*Wahi weekend wali ghalti — aam VM par taqreeban $9, H100 node par taqreeban $4,700. Isi liye auto-shutdown zaroori hai.*

## AI ka cost alag kyun hai

Teen wajah.

GPU VMs aam VMs se 10 se 500 guna mehngi hoti hain. Training ek jaisi nahi chalti, do hafte zero GPU, phir paanch din 64 GPUs. Aur token pricing ek aur variable hai, prompt jitna lamba, bill utna zyada.

Experiments tez rehne chahiye, is liye guardrails automatic honi chahiye.

## GPU ka hisaab

| VM | GPU | Memory | Taqreeban rate | Kis kaam ke liye |
| --- | --- | --- | --- | --- |
| NC4as T4 | 1× T4 | 16 GB | $0.53/hour | Inference aur halki fine-tuning |
| NC24ads A100 | 1× A100 | 80 GB | $3.67/hour | Training aur inference, dono |
| ND96asr v4 | 8× A100 | — | $27.20/hour | Bari training |
| ND96isr H100 v5 | 8× H100 | — | $98/hour | Sirf frontier training |

NC4as T4 par model 16 GB se bara ho toh OOM error aayega. NC24ads A100 wale kaam ke liye H100 liya toh 25 guna mehnga. ND96asr v4 sirf inference ke liye li, toh aap InfiniBand ke paise de rahe hain jo use hi nahi ho raha. ND96isr H100 v5 chhote kaam ke liye A100 se 3 se 4 guna mehnga hai.

Ek 7B model ko do A100 par 18 ghante fine-tune karein, toh taqreeban 135 dollar. Ek 70B model ko 8 H100 VMs par 72 ghante pre-train karein, toh taqreeban 56,000 dollar. Isi farq ko right-sizing kehte hain.

## GPU kharidein kaise

| Tareeqa | Discount | Kis ke liye |
| --- | --- | --- |
| Pay-as-you-go | Koi nahi, koi commitment nahi | Experiments |
| 1 saal reserved | Taqreeban 30–40% | Steady inference |
| 3 saal reserved | Taqreeban 50–60% | Lambe arse ke clusters |
| Spot | 60–90%, lekin Azure kabhi bhi VM wapas le sakta hai | Fault-tolerant training |

![Purchasing models ka discount comparison — Pay-as-you-go 0%, 1-Year Reserved 30–40%, 3-Year Reserved 50–60%, Spot 60–90%](/images/ai-infra-chapter-9-cost-engineering/purchasing-models.svg)
*Discount comparison — commitment lambi to discount zyada, lekin Spot par eviction ka risk bhi sab se zyada hai.*

Sab se zaroori rule: 2 se 3 mahine ka utilization data aane se pehle reserve mat kijiye. Pehle pay-as-you-go, phir napiye, phir sirf wohi hissa reserve kijiye jo hamesha use hoga.

## Spot: sab se zyada bachat, sab se zyada khatra

Spot tab safe hai jab training checkpoint aur resume support kare, aur checkpoint durable storage par likha jaye. Warna har eviction par training zero se shuru hogi, aur kharcha pay-as-you-go se bhi zyada ho sakta hai.

Spot mat lijiye jab deadline fix ho, checkpointing na ho, job ek ghante se chhoti ho, ya production inference chal rahi ho.

Ek simple hisaab. Job 50 dollar per hour ki hai, toh har 15 minute baad checkpoint lijiye. Eviction par zyada se zyada 12 dollar 50 cent ka kaam zaya hoga. Checkpoint Blob ya Azure Files par likhiye, local SSD par nahi, kyunke Spot sirf 30 second ka notice deta hai.

Itni care ke saath Spot aam taur par 50 se 80 percent bachat deta hai.

Spot VM banane ki command:

```bash
az vm create \
  --resource-group rg-ai-cost \
  --name vm-spot-demo \
  --image Ubuntu2204 \
  --size Standard_D2s_v5 \
  --priority Spot \
  --max-price -1 \
  --eviction-policy Deallocate \
  --admin-username azureuser \
  --generate-ssh-keys
```

Ye command Spot VM banati hai. `--priority Spot` se Spot, `--max-price -1` ka matlab normal price tak dene ko tayyar, aur `--eviction-policy Deallocate` ka matlab Azure VM wapas le toh usay delete nahi, stop kare. Spot mein capacity ki guarantee nahi hoti, yehi iska trade-off hai.

## Right-sizing

Sab se mehnga GPU wo hai jo kuch kar hi nahi raha.

| Kaam | Sahi size |
| --- | --- |
| 13B tak ki inference | T4 |
| 13B se 70B inference | A100 |
| 13B tak ki fine-tuning | 1–2 A100 |
| 70B se bari fine-tuning | 8 A100 wali ND VM |
| Pre-training | ND H100 |

![Right-sizing ladder — 13B tak inference ke liye NC T4, 13–70B ke liye NC A100, fine-tuning aur pre-training ke liye baray SKU](/images/ai-infra-chapter-9-cost-engineering/right-sizing.svg)
*Right-sizing ladder — chhota kaam chhotay GPU par, bara GPU sirf jab workload waqai usay maangay.*

Agar GPU utilization 30 percent se neeche, ya memory 50 percent se neeche rehti hai, toh ya SKU zaroorat se bara hai, ya data pipeline slow hai. Scale up karne se pehle napiye.

Aur har dev aur test GPU VM par auto-shutdown aur tags lagayiye.

Tags lagane ki command:

```bash
az tag update \
  --resource-id $(az vm show --resource-group rg-ai-cost --name vm-demo --query id -o tsv) \
  --operation merge \
  --tags owner=ali expires=2026-12-20 purpose=fine-tuning
```

Ye command VM par teen tags lagati hai: kis ki hai, kab tak chalegi, aur kis kaam ke liye. `merge` ka matlab purane tags ko hataye baghair naye jod do.

Auto-shutdown ki command:

```bash
az vm auto-shutdown \
  --resource-group rg-ai-cost \
  --name vm-demo \
  --time 1900
```

Ye command VM ko roz ek fix time par band kar deti hai. Time UTC mein hota hai, to 1900 ka matlab Pakistan mein raat 12 baje.

Ek zaroori baat. VM ke andar se shutdown karna kaafi nahi, compute ka bill phir bhi chalta rehta hai. Bill rokne ke liye usay deallocate karna parta hai:

```bash
az vm deallocate \
  --resource-group rg-ai-cost \
  --name vm-demo
```

Is ke baad sirf disk ka chhota sa kharcha chalta hai.

Budget alert ke liye Azure portal mein Cost Management, phir Budgets, phir Add. Monthly budget 5,000 dollar, 80 percent par email alert. Is se jab kharcha budget ke 80 percent tak pahunchta hai toh email aa jati hai. Chapter 1 wale weekend par agar ye alert hota, toh Friday raat ko hi pata chal jata.

## Azure OpenAI: Standard banam PTU

| | Standard | PTU |
| --- | --- | --- |
| Billing | Har 1,000 tokens ke paise | Fix hourly ya monthly rate |
| Traffic zero ho toh | Bill zero | Paise phir bhi lagte hain |
| Capacity | Achanak traffic barhe toh 429 errors aa sakte hain | Dedicated capacity, consistent latency |

Aam taur par PTU tab faida deta hai jab reserved throughput ka taqreeban 60 se 70 percent musalsal use ho. Ye universal rule nahi hai, is liye capacity calculator zaroor chalayiye. Aur ek achha raasta hybrid hai: baseline ke liye PTU, achanak traffic ke liye Standard.

## Kis situation mein kya chunein

| Situation | Chunaav |
| --- | --- |
| Unpredictable experiments | Pay-as-you-go aur auto-shutdown |
| Steady inference | Reserved ya PTU |
| Fault-tolerant training | Spot aur checkpoint |
| High sustained tokens | Calculator chala kar PTU |
| Dev aur test GPU | Auto-shutdown aur tagging |

Checklist ek nazar mein: har dev GPU par auto-shutdown. Har experiment par owner aur expiry tag. Budget alert. Reserve karne se pehle 2 se 3 mahine ka data. Spot sirf checkpoint ke saath. GPU ka size sahi, aur utilization napte rahiye. PTU se pehle calculator.

## Khulasa

AI ka cost control karne ke liye koi nayi science nahi chahiye. Tagging, auto-shutdown, budget alerts aur sahi purchasing model, ye sab infrastructure engineer pehle se jaanta hai. Bas ab ek ghalti ki keemat 9 dollar ki jagah 4,700 dollar ho gayi hai.
