---
title: "AI Infra — Chapter 11: Azure OpenAI: Tokens, Throughput, and Provisioned Capacity"
description: "Azure OpenAI ke tokens, throughput aur capacity — 429 throttling, token fundamentals, deployment types Standard, Global Standard, Data Zone aur PTU, aur exponential backoff, Roman Urdu mein."
slug: "ai-infra-chapter-11-azure-openai-tokens-throughput-and-provisioned-capacity"
---

By Rao Shahzaib · DevOps

---

*AI Infra series, Chapter 11 of 15. Ye article Ricardo Martins ke "AI for Infra Pros" handbook ke Chapter 11 par based hai. Previous: [Chapter 10 — Platform Operations at Scale](/blog/ai-infra-chapter-10-platform-operations-at-scale/).*

Model chalana aasan hai, asal kaam scale par usay tez, available, aur budget mein rakhna hai. Aaj Chapter 11 mein hum Azure OpenAI ke tokens, throughput, aur capacity ko bilkul seedhi zuban mein dekhte hain.

## 1. The 429 That Changed Everything

Socho tumhari team ne somwar ko GPT-4o par ek internal chatbot launch kiya. Pehle din sab khush hain, teesray din bot slow lagne lagta hai, aur paanchway din 30 percent requests par HTTP 429 errors aane lagtay hain.

![429 timeline — somwar ko GPT-4o chatbot launch, teesray din slow, paanchway din 30 percent requests par HTTP 429, 80K TPM limit cross](/images/ai-infra-chapter-11-azure-openai-tokens-throughput-and-provisioned-capacity/429-timeline.svg)
*Launch ke paanch din ke andar 80K TPM limit cross — sirf limit barhana design ka masla hal nahi karta.*

Jab tum dekhte ho to pata chalta hai ke 80K TPM limit cross ho rahi hai. Team kehti hai limit barha do, par quota foran nahi barhta, aur sirf limit barhane se design ka masla hal nahi hota. Kuch sawalon par 4,000 tokens lag rahe hain jabke 200 mein kaam chal sakta tha, system prompt akele 1,800 tokens ka hai, aur retries baghair ruke maar rahe hain. Humein sirf bara pipe nahi chahiye, humein system ko samajhna hai.

## 2. Token Fundamentals

Token lafz ka aik chhota tukra ya subword piece hota hai. English mein taqreeban chaar characters ya lafz ka teen-chauthai hissa ek token hota hai, jaise "the" ek token aur "infrastructure" teen tokens. Har call mein input tokens aur output tokens dono gintay hain.

Tokens ka andaza lagane ke liye ye aam hisaab rakho:

* English prose mein har 1,000 characters par taqreeban 250 tokens
* Source code mein har 1,000 characters par taqreeban 300 se 350 tokens
* JSON ya XML mein har 1,000 characters par taqreeban 350 se 400 tokens
* Mixed RAG content mein har 1,000 characters par taqreeban 280 tokens

| Content | Har 1,000 characters par taqreeban tokens |
|---|---|
| English prose | 250 |
| Source code | 300 se 350 |
| JSON ya XML | 350 se 400 |
| Mixed RAG content | 280 |

Ek request ka seedha hisab hai: system prompt tokens, user input tokens, aur output tokens ka majmooa. Maslan 500 ka system prompt, 300 ka sawal, aur 800 ka jawab mil kar 1,600 tokens bantay hain.

![Tokenizer aur request ka hisaab — the ek token, infrastructure teen tokens, 500 jama 300 jama 800 barabar 1,600 tokens, 100K ki ek request 62 chhoti requests jitni capacity](/images/ai-infra-chapter-11-azure-openai-tokens-throughput-and-provisioned-capacity/tokenizer-request-math.svg)
*Token chhota tukra hai, lekin request ka hisaab system prompt, sawal aur jawab teeno ko jor kar banta hai.*

GPT-4o, GPT-4o-mini, aur GPT-4 Turbo mein 128K aur GPT-3.5 Turbo mein 16K context window hoti hai, par har request ko bharna zaroori nahi. Ek 100K tokens ki request utni capacity le leti hai jitni 1,600 tokens ki 62 chhoti requests.

| Model | Context window |
|---|---|
| GPT-4o | 128K |
| GPT-4o-mini | 128K |
| GPT-4 Turbo | 128K |
| GPT-3.5 Turbo | 16K |

Networking ki misaal se samjho to tokens payload hain, TPM bandwidth ceiling hai, aur RPM packets-per-second ki had hai.

## 3. Deployment Types

Apni zaroorat ke mutabiq sahi deployment type chuno:

* **Standard**: Pay-per-token hota hai, is mein TPM aur RPM quota milta hai, variable traffic aur dev/test ke liye acha hai, par peak par slow ya 429 aa sakta hai.
* **Global Standard**: Pay-per-token hi hota hai, par Microsoft requests ko global infrastructure par route karta hai, jis se aksar higher default quotas aur behtar availability milti hai—lekin processing kisi bhi Azure region mein ho sakti hai, is liye strict region compliance ho to ye mat lo.
* **Data Zone**: Data processing US, EU, ya APAC jaise defined zone ke andar rehti hai, aur saath hi us zone mein availability ka faida bhi milta hai.
* **PTU (Provisioned Throughput Units)**: Dedicated capacity milti hai, hourly ya 1-month aur 1-year reservation ke saath, capacity ke andar 429 nahi aata aur latency consistent rehti hai, par scale-to-zero nahi hota aur zero traffic par bhi fixed bill chalta hai.

| Deployment type | Khaas baat | Kab acha hai / kab nahi |
|---|---|---|
| Standard | Pay-per-token, TPM aur RPM quota | Variable traffic aur dev/test; peak par slow ya 429 aa sakta hai |
| Global Standard | Global infrastructure par routing, aksar higher default quotas | Behtar availability; strict region compliance ho to mat lo |
| Data Zone | Processing US, EU ya APAC zone ke andar | Zone ke andar availability ka faida |
| PTU | Dedicated capacity, capacity ke andar 429 nahi, consistent latency | Scale-to-zero nahi, zero traffic par bhi fixed bill |

Is ke ilawa Batch (asynchronous, 24-hour target, Global Standard se taqreeban 50% kam qeemat) aur Developer (sirf fine-tuned models ke evaluation ke liye, baghair SLA ya data residency guarantee ke) bhi hotay hain.

Yaad rakho, har PTU ka fixed TPM number rat kar mat chalna, kyunke asal throughput model, prompt length, aur output length ke mix par depend karta hai, is liye hamesha Azure OpenAI capacity calculator aur real traffic test use karo. Aksar hybrid best rehta hai: baseline ke liye PTU aur peaks ke liye Standard ya Global Standard.

## 4. Throttling Aur 429 Ka Hal

TPM (ek minute mein kul tokens) ya RPM (ek minute mein kul requests) ki limit paar ho jaye to HTTP 429 aata hai.

Jab 429 aaye to foran bar-bar hit karne ke bajaye exponential backoff with jitter use karo—yani retries ke darmiyan waqt barhao aur thora sa random delay joro taake saaray clients ek saath dobara load na daalein.

![Deployment types aur backoff — Standard, Global Standard, Data Zone, PTU, aur 429 par exponential backoff with jitter](/images/ai-infra-chapter-11-azure-openai-tokens-throughput-and-provisioned-capacity/deployment-types-backoff.svg)
*Baseline ke liye PTU aur peaks ke liye Standard ya Global Standard — aur 429 par retries ko backoff ke saath roko.*

Khulasa yehi hai: tokens ka hisab samjho, sahi deployment type chuno, aur 429 ko smart backoff ke saath sambhalo.
