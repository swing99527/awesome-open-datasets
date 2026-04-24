<p align="center">
  <h1 align="center">🐟 Awesome Open Datasets</h1>
  <p align="center">
    <strong>精选高质量、可下载的开源数据集合集</strong>
  </p>
  <p align="center">
    <em>A curated list of high-quality, downloadable open datasets for ML/AI/Data Science</em>
  </p>
  <p align="center">
    <a href="#-计算机视觉">CV</a> •
    <a href="#-自动驾驶--3d">自动驾驶</a> •
    <a href="#-机器人--强化学习">机器人</a> •
    <a href="#-工业检测--制造">工业制造</a> •
    <a href="#-医疗健康--生物信息">医疗</a> •
    <a href="#-金融--风控">金融</a> •
    <a href="#-语音--音频">语音</a> •
    <a href="#-nlp-任务">NLP</a> •
    <a href="#-推荐系统--图网络">推荐</a> •
    <a href="#-时间序列--异常检测">时序</a> •
    <a href="#-零售--电商">零售</a> •
    <a href="#-ocr--文档理解">OCR</a> •
    <a href="#-遥感--地理空间">遥感</a> •
    <a href="#-能源--智慧城市">能源</a> •
    <a href="#-经典-ml-基准">经典ML</a>
  </p>
</p>

---

## 📖 About

A curated collection of **200+ open datasets across 15 domains**, each with:

- 📏 **Scale** — data size, annotation count, etc.
- 📜 **License** — commercial-friendly or research-only
- 🔗 **Download links** — direct access
- 💡 **Use cases** — typical applications

> Excludes LLM pre-training / fine-tuning datasets. Focused on practical, task-specific data resources.

---

## 🗺️ Table of Contents

| # | Domain | Count | Guide | Typical Use Cases |
|---|--------|-------|-------|-------------------|
| 1 | [👁️ Computer Vision](#-计算机视觉) | 20+ | [docs/cv.md](docs/cv.md) | Detection, segmentation, face, action |
| 2 | [🚗 Autonomous Driving & 3D](#-自动驾驶--3d) | 15+ | [docs/autonomous-driving.md](docs/autonomous-driving.md) | Perception, point cloud, SLAM |
| 3 | [🤖 Robotics & RL](#-机器人--强化学习) | 10+ | [docs/robotics.md](docs/robotics.md) | Manipulation, navigation, policy |
| 4 | [🏭 Industrial Inspection](#-工业检测--制造) | 15+ | [docs/industrial.md](docs/industrial.md) | Defect detection, anomaly, QC |
| 5 | [🏥 Medical & Bio](#-医疗健康--生物信息) | 18+ | [docs/medical.md](docs/medical.md) | Imaging, genomics, clinical |
| 6 | [💰 Finance & Risk](#-金融--风控) | 12+ | [docs/finance.md](docs/finance.md) | Fraud, credit, quantitative |
| 7 | [🔊 Speech & Audio](#-语音--音频) | 12+ | [docs/speech-audio.md](docs/speech-audio.md) | ASR, audio events, speaker ID |
| 8 | [📝 NLP Tasks](#-nlp-任务) | 12+ | [docs/nlp.md](docs/nlp.md) | Sentiment, classification, QA, NER |
| 9 | [🛒 RecSys & Graphs](#-推荐系统--图网络) | 12+ | [docs/recommendation.md](docs/recommendation.md) | Recommendation, knowledge graph, GNN |
| 10 | [⏱️ Time Series](#-时间序列--异常检测) | 15+ | [docs/timeseries.md](docs/timeseries.md) | Forecasting, anomaly detection, RUL |
| 11 | [🛍️ Retail & E-commerce](#-零售--电商) | 10+ | [docs/retail.md](docs/retail.md) | Demand, customer, supply chain |
| 12 | [📄 OCR & Document](#-ocr--文档理解) | 12+ | [docs/ocr.md](docs/ocr.md) | Scene text, receipt, table, handwriting |
| 13 | [🌍 Remote Sensing](#-遥感--地理空间) | 10+ | [docs/remote-sensing.md](docs/remote-sensing.md) | Satellite, land use, disaster |
| 14 | [⚡ Energy & Smart City](#-能源--智慧城市) | 10+ | [docs/energy.md](docs/energy.md) | Predictive maintenance, grid, IoT |
| 15 | [📊 Classic ML](#-经典-ml-基准) | 12+ | [docs/classic-ml.md](docs/classic-ml.md) | Benchmarking, learning, prototyping |

---

## 👁️ 计算机视觉

> 📄 Full guide → [docs/cv.md](docs/cv.md)

| Dataset | Scale | License | Use Case |
|---------|-------|---------|----------|
| **MS COCO** | 330K images / 80 classes / 1.5M annotations | CC BY 4.0 | Detection, segmentation, keypoints |
| **Open Images v7** | 9M images / 600+ classes | CC BY 4.0 | Large-scale detection |
| **ImageNet** | 14M images / 20K+ classes | Research | Backbone pre-training |
| **VGGFace2** | 3.3M images / 9K identities | CC BY-SA | Face recognition |
| **Kinetics-700** | 650K+ videos / 700 classes | Research | Action recognition |

---

## 🚗 自动驾驶 & 3D

> 📄 Full guide → [docs/autonomous-driving.md](docs/autonomous-driving.md)

| Dataset | Sensors | Scale | Use Case |
|---------|---------|-------|----------|
| **Waymo Open** | LiDAR + Camera | 1150 scenes / 12M 3D labels | Full-stack perception |
| **nuScenes** | LiDAR + Radar + Camera | 1000 scenes / 1.4M 3D boxes | Multi-modal fusion |
| **KITTI** | LiDAR + Stereo | 15K frames | 3D detection benchmark |
| **BDD100K** | Camera | 100K videos | Visual driving / ADAS |
| **ScanNet** | RGB-D | 1513 indoor scans | Indoor 3D understanding |

---

## 🤖 机器人 & 强化学习

> 📄 Full guide → [docs/robotics.md](docs/robotics.md)

| Dataset | Scale | Use Case |
|---------|-------|----------|
| **NVIDIA Physical AI** | 15TB / 320K+ trajectories | Unified robotics + AV |
| **Open X-Embodiment** | Multi-institution | Generalist robot policy |
| **DROID** | 76K+ trajectories / 22 robots | Cross-robot generalization |
| **BridgeData V2** | 60K+ episodes | Tabletop manipulation |
| **D4RL** | Multiple environments | Offline RL benchmark |

---

## 🏭 工业检测 & 制造

> 📄 Full guide → [docs/industrial.md](docs/industrial.md)

| Dataset | Scale | License | Use Case |
|---------|-------|---------|----------|
| **MVTec AD** | 5K+ images / 15 classes | CC BY-NC-SA | Anomaly detection gold standard |
| **VisA** | 10K+ images / 12 classes | CC BY 4.0 | Complex electronic defects |
| **Kaputt (Amazon)** | 238K images | Apache 2.0 | Product damage detection |
| **MSDD** | 138K images | Research | Metal surface defects |
| **Wafer Map** | 38K images | Research | Semiconductor yield |

---

## 🏥 医疗健康 & 生物信息

> 📄 Full guide → [docs/medical.md](docs/medical.md)

| Dataset | Scale | Modality | Use Case |
|---------|-------|----------|----------|
| **MIMIC-IV** | 400K+ ICU admissions | EHR | Clinical prediction |
| **NIH Chest X-ray** | 110K+ images | X-ray | Thoracic disease detection |
| **CheXpert** | 220K+ images | Chest X-ray | Radiology AI |
| **TCIA** | Multi-cancer | CT/MRI/PET | Tumor imaging |
| **gnomAD** | 760K+ exomes | Genomics | Variant interpretation |

---

## 💰 金融 & 风控

> 📄 Full guide → [docs/finance.md](docs/finance.md)

| Dataset | Scale | Use Case |
|---------|-------|----------|
| **Credit Card Fraud** | 285K transactions | Fraud detection |
| **IEEE-CIS Fraud** | 590K+ transactions | Online payment fraud |
| **Lending Club** | Millions of loans | Credit scoring |
| **Elliptic Bitcoin** | 200K+ transactions (graph) | AML / illicit detection |
| **SEC EDGAR** | All US public filings | Financial analysis |

---

## 🔊 语音 & 音频

> 📄 Full guide → [docs/speech-audio.md](docs/speech-audio.md)

| Dataset | Scale | License | Use Case |
|---------|-------|---------|----------|
| **Common Voice** | 20K+ hours / 100+ languages | CC0 | Multilingual ASR |
| **LibriSpeech** | 1000h English | CC BY 4.0 | ASR benchmark |
| **AudioSet** | 2M+ clips / 632 classes | CC BY 4.0 | Audio event detection |
| **VoxCeleb** | 7K+ speakers | Research | Speaker verification |
| **People's Speech** | 30K+ hours | CC BY-SA | Large-scale ASR |

---

## 📝 NLP 任务

> 📄 Full guide → [docs/nlp.md](docs/nlp.md)

| Dataset | Scale | Use Case |
|---------|-------|----------|
| **Amazon Reviews** | 230M+ reviews | Sentiment / recommendation |
| **IMDb Reviews** | 50K reviews | Sentiment benchmark |
| **AG News** | 120K articles | Text classification |
| **SQuAD 2.0** | 150K+ QA pairs | Reading comprehension |
| **CoNLL-2003** | Standard NER | Named entity recognition |

---

## 🛒 推荐系统 & 图网络

> 📄 Full guide → [docs/recommendation.md](docs/recommendation.md)

| Dataset | Scale | Use Case |
|---------|-------|----------|
| **MovieLens 25M** | 25M ratings | Collaborative filtering |
| **Amazon Product Data** | 230M+ interactions | E-commerce recommendation |
| **Yelp Open Dataset** | 6.9M reviews | POI / local recommendation |
| **OGB** | Multiple graph benchmarks | Graph neural networks |
| **SNAP** | Large-scale networks | Social / citation graphs |

---

## ⏱️ 时间序列 & 异常检测

> 📄 Full guide → [docs/timeseries.md](docs/timeseries.md)

| Dataset | Use Case |
|---------|----------|
| **Monash TS Repository** | Multi-domain forecasting benchmark |
| **NAB (Numenta)** | Real-time anomaly detection |
| **NASA SMAP & MSL** | Equipment fault prediction |
| **SWaT** | Industrial control security |
| **M5 Forecasting** | Hierarchical retail forecasting |

---

## 🛍️ 零售 & 电商

> 📄 Full guide → [docs/retail.md](docs/retail.md)

| Dataset | Scale | Use Case |
|---------|-------|----------|
| **Instacart Market Basket** | 3M orders / 200K users | Basket analysis |
| **M5 Forecasting (Walmart)** | 42K SKUs / 1941 days | Demand forecasting |
| **H&M Recommendations** | 31M+ transactions | Fashion recommendation |
| **Olist Brazilian E-Commerce** | 100K orders | End-to-end e-commerce |
| **UCI Online Retail** | 1M+ transactions | Customer segmentation |

---

## 📄 OCR & 文档理解

> 📄 Full guide → [docs/ocr.md](docs/ocr.md)

| Dataset | Scale | Use Case |
|---------|-------|----------|
| **CORD** | 11K+ receipts | Receipt / invoice parsing |
| **PubTables-1M** | 1M tables | Table detection & structure |
| **DocVQA** | 12K images / 50K+ QA | Document question answering |
| **PubLayNet** | 360K+ images | Document layout analysis |
| **IAM Handwriting** | Standard | Handwriting recognition |

---

## 🌍 遥感 & 地理空间

> 📄 Full guide → [docs/remote-sensing.md](docs/remote-sensing.md)

| Dataset | Resolution | Use Case |
|---------|-----------|----------|
| **Sentinel-2** | 10m multispectral | Agriculture / urban / environment |
| **SpaceNet** | High-res / 7 challenges | Building / road extraction |
| **BigEarthNet** | 590K Sentinel-2 patches | Land use classification |
| **xView** | 1M+ objects / 60 classes | Overhead object detection |
| **xBD** | Pre/post disaster | Damage assessment |

---

## ⚡ 能源 & 智慧城市

> 📄 Full guide → [docs/energy.md](docs/energy.md)

| Dataset | Use Case |
|---------|----------|
| **NASA C-MAPSS** | Remaining useful life prediction |
| **Backblaze Hard Drive** | Disk failure prediction (real production) |
| **ASHRAE Energy** | Building energy optimization |
| **UCI Smart Meter** | Load forecasting |
| **NYC Open Data** | Urban analytics |

---

## 📊 经典 ML 基准

> 📄 Full guide → [docs/classic-ml.md](docs/classic-ml.md)

| Dataset | Task | Source |
|---------|------|--------|
| **Titanic** | Binary classification | Kaggle |
| **House Prices** | Regression | Kaggle |
| **Credit Card Fraud** | Anomaly detection | Kaggle |
| **Adult Income** | Binary classification | UCI |
| **Wine Quality** | Classification / regression | UCI |

---

## 🔧 Tools

| Tool | Purpose | Install |
|------|---------|---------|
| `datasets` (HF) | Load any HF dataset in one line | `pip install datasets` |
| `kaggle` CLI | Download Kaggle datasets | `pip install kaggle` |
| Roboflow | CV dataset format conversion | [roboflow.com](https://roboflow.com) |
| DVC | Data version control | `pip install dvc` |
| Label Studio | Data annotation | `pip install label-studio` |

---

## 📜 License Guide

| License | Commercial Use | Common Datasets |
|---------|---------------|-----------------|
| CC BY 4.0 | ✅ | COCO, Open Images |
| CC BY-NC | ❌ | CelebA, some academic |
| Apache 2.0 | ✅ | Some HF datasets |
| Custom Research | ❌ | ImageNet, Cityscapes, MIMIC |
| Public Domain | ✅ | LibriSpeech, Landsat |

---

## 🤝 Contributing

PRs welcome! Please follow this format:

```markdown
| **Dataset Name** | Scale | License | Use Case |
```

## 📄 License

This repository is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

---

<p align="center">
  <sub>⭐ Found it useful? Give it a Star!</sub>
</p>
