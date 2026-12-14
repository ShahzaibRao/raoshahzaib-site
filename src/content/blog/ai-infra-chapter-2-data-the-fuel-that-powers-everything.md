---
title: "AI Infra — Chapter 2: Data: The Fuel That Powers Everything"
description: "Data pipeline AI ka fuel hai: ingestion se inference tak paanch stages, Blob Storage vs local NVMe, data starvation bottleneck aur Azure CLI hands-on — Roman Urdu mein."
slug: "ai-infra-chapter-2-data-the-fuel-that-powers-everything"
---

By Rao Shahzaib · DevOps

---

*AI Infra series, Chapter 2 of 15. Ye article Ricardo Martins ke "AI for Infra Pros" handbook ke Chapter 2 par based hai aur isi chapter ki video ka written version hai. Previous: [Chapter 1 — Why AI Needs You](/blog/ai-infra-chapter-1-why-ai-needs-you/). Next: [Chapter 3 — Compute: Where Intelligence Comes to Life](/blog/ai-infra-chapter-3-compute-where-intelligence-comes-to-life/).*

Kya tum ne kabhi notice kiya hai ke sab se mehenge GPUs bhi achanak slow ho sakte hain, aur masla GPU mein nahi balkay data pipeline mein hota hai? Mujhe ye baat tab samajh aayi thi jab raat 12 bajay mera phone baja.

Sab kuch sahi kiya tha. ML team ne GPU cluster manga, main ne deliver kar diya—do nodes par aath NVIDIA A100 GPUs, high-bandwidth networking, latest CUDA drivers, bilkul textbook deployment. Team ne Friday shaam 6 bajay apni pehli training job shuru ki, aur main acha hafta guzarne ki khushi mein ghar aa gaya.

Raat 12 bajay phone buzz karta hai. Lead data scientist pareshan awaz mein kehta hai: "GPUs kaam nahi kar rahe. Jo training chaar ghantay mein honi chahiye thi, us ne pehla epoch bhi khatam nahi kiya." Main remote in karta hoon aur metrics nikalta hoon. GPU utilization 12 percent. GPU memory usage barely one-third. Phir nazar partti hai—disk I/O 100 percent par peg hai, aur read throughput sirf 60 MB per second par reng raha hai. Team ne 2 TB training images Blob Storage mein rakhi aur usay ek basic SMB share samajh kar treat kiya. Meri storage architecture rack ke sab se mehenge hardware ko data ke liye taras rahi thi.

Ye kahani har haftay organizations mein hoti hai. Teams GPUs par budget jhonk deti hain, aur baad mein pata chalta hai ke asal bottleneck unki data pipeline hai—wo hissa jiske owner infrastructure engineers hain. Data AI ke liye wahi hai jo fuel engine ke liye hai, lekin fuel line utni hi zaroori hai jitna fuel khud. Is chapter mein dekhte hain ke wo fuel line kaise banate hain jo GPUs ko bharpoor feed deti rahe.

## Data + Model + Compute = AI

Har AI system—ek simple image classifier se le kar trillion-parameter large language model tak—teen cheezon par chalta hai. Formula bohot seedha hai: Data plus Model plus Compute barabar AI. Kisi ek ko bhi nikal do to kuch nahi bachta. Lekin ek baat jo aksar infra engineers shuru mein miss karte hain: in teeno mein se data wo cheez hai jo har stage par infrastructure ko chhooti hai. Model code hai. Compute provision ho kar zyada tar chalta rehta hai. Lekin data ko ingest karna parta hai, store karna parta hai, prepare karna parta hai, training ke liye serve karna parta hai, aur inference mein deliver karna parta hai—aur har ek stage ek infrastructure problem hai.

Agar tum pehle se storage, networking, aur access control manage karte ho, to AI data stack ka 70 percent tum pehle se samajhte ho. Farq intensity ka hai—AI workloads read throughput, IOPS, aur sequential I/O ko us level par push karte hain jo pehle kam hi dekha hota hai.

## Data Ke Types

AI workloads mein data ke types alag hote hain aur yehi tay karte hain ke storage backend aur pipeline kaisi chahiye. Structured data mein SQL tables, CSVs, aur spreadsheets aate hain. Semi-structured mein JSON, XML, log files, aur YAML. Unstructured mein images, video, audio, free text, aur PDFs. Aur temporal mein time series, telemetry, aur IoT sensor data. Aaj ka modern AI zyada tar unstructured data par chalta hai—terabytes text, millions images, hazaron ghantay audio. Sab bara hota hai aur training ke waqt high throughput ke saath sequential read maangta hai.

Ek practical rule yaad rakho: jab data science team kahe ke hamare paas taqreeban 500 GB training data hai, to maan lo ke chhe mahine mein wo 5 TB ho jayega. Augmentation, versioning, aur preprocessing variants dataset ka size multiply kar dete hain. Storage account aur throughput limits us hisaab se plan karo.

## Data Pipeline Ke Paanch Stages

Data rukta nahi, ek pipeline mein flow karta hai, aur har stage ki infra tumhari hai. Pehli stage ingestion hai—REST APIs, event streams, batch uploads, ya database replication se data andar aata hai. Yahan Azure Event Hubs, Azure Data Factory, aur AzCopy kaam aate hain. Ek ahem baat: jo ingestion pipeline 10 GB par mast chalti hai, wo 10 TB par phat sakti hai. Hamesha expected volume se 10 guna par test karo, aur AzCopy mein `--cap-mbps` se daytime throttle aur raat ko full speed chala sakte ho.

![Diagram: Data pipeline ke paanch stages — ingestion, storage, preparation, training, inference](/images/ai-infra-chapter-2-data-the-fuel-that-powers-everything/data-pipeline.svg)
*Data pipeline ke paanch stages — ingestion se inference tak har stage infra ki zimmedari hai.*

Doosri stage storage hai. Active training ke liye Hot tier, kam aane wale experiments ke liye Cool ya Cold tier, compliance aur retention ke liye Archive tier, aur hierarchical analytics ke liye Data Lake Gen2.

![Diagram: Hot, Cool, Cold aur Archive storage tiers — access frequency aur cost ka comparison](/images/ai-infra-chapter-2-data-the-fuel-that-powers-everything/storage-tiers.svg)
*Storage tiers: jitna kam access, utni kam cost — lekin Archive training ke liye nahi hota.*

Teesri stage preparation aur transformation hai. Raw data seedha model-ready nahi hota—cleaning, normalization, deduplication, aur feature engineering chahiye. Ye compute-heavy stage hai jahan Azure Databricks, Azure Synapse Analytics, ya Azure Data Factory kaam aate hain. Traditional data warehousing ki ETL jaisa hi hai, farq ye hai ke yahan Parquet files, TFRecords, ya preprocessed image directories banti hain.

![Diagram: Raw data preparation ke baad Parquet, TFRecord aur image directories mein badalta hai](/images/ai-infra-chapter-2-data-the-fuel-that-powers-everything/data-formats.svg)
*Preparation stage raw data ko model-ready formats mein badal deti hai.*

Chauthi stage training hai. Model poore dataset ko baar baar parhta hai—har pass ko epoch kehte hain. Ek training run mein wahi data 50 se 100 dafa parha jata hai, har dafa alag shuffle ke saath. Is liye storage ko ghantay ya dinon tak sustained high-throughput sequential reads deni parti hain. PyTorch aur TensorFlow ke data loaders CPU par batches prefetch karte hain jab GPU current batch process kar raha ho—lekin tabhi jab storage saath de sake. Aur saath hi checkpoints likhe jaate hain, aksar 1 se 10 GB har snapshot, taake failure ke baad recovery ho sake.

Paanchvi stage inference hai. Yahan direction ulti hoti hai—individual requests aati hain, model process karta hai, aur result wapas jata hai. Focus throughput se hat kar latency par aa jata hai, milliseconds mein jawab chahiye. Real-time features ke liye Cosmos DB ya Redis, batch inference input-output ke liye Blob Storage, aur routing ya throttling ke liye API Management kaam aata hai.

## Storage Architecture Decision Matrix

Ab storage architecture ka decision matrix dekhte hain. Blob Storage unstructured datasets, model artifacts, aur checkpoints ke liye best hai, account ke hisaab se 60 Gbps tak throughput aur Hot tier mein kam cost. Data Lake Gen2 analytics-heavy pipelines aur structured datasets ke liye hierarchical namespace aur fine-grained ACLs deta hai. Local NVMe training scratch space aur data loader cache ke liye 3 se 7 GB per second per disk aur ultra-low microsecond latency deta hai, lekin VM deallocate hone par data ud jata hai. Azure Files NFS multi-node shared datasets aur POSIX compliance ke liye, SMB legacy ya Windows workloads ke liye, Cosmos DB aur SQL Database feature stores aur metadata ke liye.

| Storage | Best For | Note |
|---|---|---|
| Blob Storage | Unstructured datasets, model artifacts, checkpoints | 60 Gbps tak throughput, Hot tier mein kam cost |
| Data Lake Gen2 | Analytics-heavy pipelines, structured datasets | Hierarchical namespace, fine-grained ACLs |
| Local NVMe | Training scratch space, data loader cache | 3–7 GB/s per disk, VM deallocate ho to data ud jata hai |
| Azure Files (NFS / SMB) | Multi-node shared datasets (NFS), legacy ya Windows workloads (SMB) | NFS ke saath POSIX compliance |
| Cosmos DB / SQL Database | Feature stores, metadata | — |

Production mein sab se common pattern two-tier approach hai: raw datasets ko Blob Storage ya Data Lake Gen2 mein rakho durability aur cost ke liye, aur active training data ko local NVMe par stage karo performance ke liye. Blob ko warehouse samjho aur NVMe ko workbench. Ek aur baat: Blob Storage ko kabhi HDD aur SSD ke purane khane mein mat daalo—iski performance access tiers Hot, Cool, Cold, Archive aur premium block blob par chalti hai. Training ke liye data Hot mein rakho ya premium block blob aur local NVMe staging use karo; Archive offline hota hai, training ke liye nahi.

## I/O Bottleneck Aur Data Starvation

Ab aate hain sab se chhupay hue bottleneck par—I/O performance. AI infra ki ek ulajhne wali sachai ye hai ke low GPU utilization ki sab se bari wajah aksar GPU nahi, storage hoti hai. Jab data loader GPU ko time par batches nahi khila pata, to GPU data ka intezar karte hue idle baitha rehta hai. Isay data starvation kehte hain, aur ye tumhare 30,000 dollar per month wale GPU cluster ko ek mehenga room heater bana deta hai.

Data starvation pakarne ke liye teen nishaniyan dekho: training ke dauran GPU utilization 80 percent se kam ho to aksar data pipeline ka masla hota hai; disk I/O 100 percent ho aur GPU utilization kam ho to classic storage bottleneck hai; aur data loader workers max out ho rahe hon to CPU preprocessing ya I/O limit hit ho rahi hai.

PyTorch aur TensorFlow jaise frameworks aksar chahte hain ke data filesystem path ke zariye mile, aur BlobFuse2 Blob Storage ko filesystem ki tarah mount karne mein madad deta hai. Bulk data movement ke liye AzCopy tez CLI transfer deta hai, aur GPU VMs par local NVMe scratch space high-speed cache aur temporary training data ke liye kaam aati hai.

## Data Security Aur Governance

Data security aur governance bhi utni hi zaroori hai. Data classification, encryption at rest—khaas kar PII, medical, aur financial data ke liye—RBAC access control, aur governance tools ke zariye datasets ko protect karna parta hai.

Pipelines ki shakal do tarah ki hoti hai: ek simple training pipeline jahan storage se data load ho kar model train hota hai, aur ek full production pipeline jahan ingestion, transformation, tiered storage, high-speed training I/O, model artifacts, aur low-latency inference sab jure hotay hain.

## Azure CLI Hands-On

Chalo ab Azure CLI se practical hands-on dekhte hain. Pehle resource group banate hain: `az group create --name rg-ai-data-lab --location eastus2`. Phir Data Lake Gen2 enabled storage account banate hain: `az storage account create --name staidatalab01 --resource-group rg-ai-data-lab --location eastus2 --sku Standard_LRS --kind StorageV2 --hierarchical-namespace true`.

Agla step RBAC permissions assign karna hai: `az role assignment create --assignee <user-or-sp-object-id> --role "Storage Blob Data Contributor" --scope $(az storage account show --name staidatalab01 --resource-group rg-ai-data-lab --query id -o tsv)`. Phir container banate hain aur sample file upload karte hain: `az storage container create --name training-data --account-name staidatalab01 --auth-mode login` aur `az storage blob upload --account-name staidatalab01 --container-name training-data --name sample.txt --file ./sample.txt --auth-mode login`.

Files list aur download karne ke liye: `az storage blob list --account-name staidatalab01 --container-name training-data --auth-mode login --output table` aur `az storage blob download --account-name staidatalab01 --container-name training-data --name sample.txt --file ./downloaded.txt --auth-mode login`. Aur baray datasets ke bulk upload ke liye AzCopy: `azcopy login` aur `azcopy copy "./dataset/*" "https://staidatalab01.blob.core.windows.net/training-data" --recursive`.

## Khulasa

To aaj ka khulasa ye hai ke data har stage par infrastructure ko chhoota hai, dataset size tezi se barhta hai, storage ka choice performance aur cost dono tay karta hai, data starvation mehenge GPUs ko idle rakhta hai, aur security, RBAC, aur lifecycle management kabhi optional nahi hotay.

Agli video mein, Chapter 3 mein, hum compute ki taraf aayenge—jahan intelligence asal mein zinda hoti hai aur GPUs ka deep dive dekhte hain. Milte hain Chapter 3 mein. Allah Hafiz.
