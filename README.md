<p align="center">
  <h1 align="center">🐟 Awesome Open Datasets</h1>
  <p align="center">
    <strong>高价值、可下载、具有商业潜力的开源数据集精选指南</strong>
  </p>
  <p align="center">
    <em>A curated collection of high-value, downloadable open datasets with commercial potential</em>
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

## 📖 关于本项目

本仓库系统性整理了 **15 个技术方向、200+ 个高价值开源数据集**，每个数据集都附带：

- 🏷️ **商业价值评级**（⭐~⭐⭐⭐⭐⭐）
- 📏 **规模信息**（数据量、标注数等）
- 📜 **许可证信息**（是否可商用）
- 🔗 **直接下载链接**
- 💡 **适用场景与落地建议**

> **不含 LLM 预训练/微调数据集**，专注于有实际工程和商业落地价值的数据资源。

### 商业价值评级标准

| 评级 | 含义 |
|------|------|
| ⭐⭐⭐⭐⭐ | 直接支撑千万级以上商业场景，行业必备 |
| ⭐⭐⭐⭐ | 高商业价值，可直接用于产品研发 |
| ⭐⭐⭐ | 中等价值，适合原型验证和研究 |
| ⭐⭐ | 学术价值为主，间接商业用途 |
| ⭐ | 入门学习和教学 |

---

## 🗺️ 导航目录

| # | 方向 | 数据集数 | 详细文档 | 核心商业场景 |
|---|------|---------|---------|-------------|
| 1 | [👁️ 计算机视觉](#-计算机视觉) | 20+ | [docs/cv.md](docs/cv.md) | 安防监控、零售分析、内容审核 |
| 2 | [🚗 自动驾驶 & 3D](#-自动驾驶--3d) | 15+ | [docs/autonomous-driving.md](docs/autonomous-driving.md) | 自动驾驶、机器人导航、数字孪生 |
| 3 | [🤖 机器人 & 强化学习](#-机器人--强化学习) | 10+ | [docs/robotics.md](docs/robotics.md) | 工业机器人、仓储物流 |
| 4 | [🏭 工业检测 & 制造](#-工业检测--制造) | 15+ | [docs/industrial.md](docs/industrial.md) | 质量检测、缺陷识别、智能制造 |
| 5 | [🏥 医疗健康 & 生物信息](#-医疗健康--生物信息) | 18+ | [docs/medical.md](docs/medical.md) | 医学影像AI、药物研发、精准医疗 |
| 6 | [💰 金融 & 风控](#-金融--风控) | 12+ | [docs/finance.md](docs/finance.md) | 反欺诈、信用评估、量化交易 |
| 7 | [🔊 语音 & 音频](#-语音--音频) | 12+ | [docs/speech-audio.md](docs/speech-audio.md) | 语音助手、智能客服、音频内容分析 |
| 8 | [📝 NLP 任务](#-nlp-任务) | 12+ | [docs/nlp.md](docs/nlp.md) | 舆情分析、内容分类、信息抽取 |
| 9 | [🛒 推荐系统 & 图网络](#-推荐系统--图网络) | 12+ | [docs/recommendation.md](docs/recommendation.md) | 电商推荐、社交网络、知识图谱 |
| 10 | [⏱️ 时间序列 & 异常检测](#-时间序列--异常检测) | 15+ | [docs/timeseries.md](docs/timeseries.md) | 预测性维护、容量规划、故障预警 |
| 11 | [🛍️ 零售 & 电商](#-零售--电商) | 10+ | [docs/retail.md](docs/retail.md) | 需求预测、客户分析、供应链 |
| 12 | [📄 OCR & 文档理解](#-ocr--文档理解) | 12+ | [docs/ocr.md](docs/ocr.md) | 票据识别、合同解析、档案数字化 |
| 13 | [🌍 遥感 & 地理空间](#-遥感--地理空间) | 10+ | [docs/remote-sensing.md](docs/remote-sensing.md) | 城市规划、农业监测、灾害预警 |
| 14 | [⚡ 能源 & 智慧城市](#-能源--智慧城市) | 10+ | [docs/energy.md](docs/energy.md) | 电力调度、设备维护、碳排放 |
| 15 | [📊 经典 ML 基准](#-经典-ml-基准) | 12+ | [docs/classic-ml.md](docs/classic-ml.md) | 教学培训、算法验证、快速原型 |

---

## 👁️ 计算机视觉

> 📄 **完整指南** → [docs/cv.md](docs/cv.md)

### 🔥 TOP 5 高商业价值数据集

| 数据集 | 规模 | 商业价值 | 许可证 | 核心场景 |
|--------|------|---------|--------|---------|
| **MS COCO** | 33万图/80类/150万标注 | ⭐⭐⭐⭐⭐ | CC BY 4.0 | 通用检测/分割，工业基础 |
| **Open Images v7** | 900万图/600+类 | ⭐⭐⭐⭐⭐ | CC BY 4.0 | 大规模长尾类别识别 |
| **ImageNet** | 1400万图/2万+类 | ⭐⭐⭐⭐⭐ | 研究用途 | 预训练骨干网络 |
| **VGGFace2** | 330万图/9131人 | ⭐⭐⭐⭐ | 研究用途 | 人脸识别/验证 |
| **CelebA** | 20万+图/40属性 | ⭐⭐⭐⭐ | 非商用 | 人脸属性/生成/编辑 |

---

## 🚗 自动驾驶 & 3D

> 📄 **完整指南** → [docs/autonomous-driving.md](docs/autonomous-driving.md)

### 🔥 TOP 5

| 数据集 | 传感器 | 商业价值 | 核心场景 |
|--------|--------|---------|---------|
| **Waymo Open** | LiDAR+Camera | ⭐⭐⭐⭐⭐ | 自动驾驶全栈感知 |
| **nuScenes** | LiDAR+Radar+Camera | ⭐⭐⭐⭐⭐ | 多模态融合感知 |
| **KITTI** | LiDAR+Camera | ⭐⭐⭐⭐ | 3D检测经典基准 |
| **BDD100K** | Camera | ⭐⭐⭐⭐ | 视觉驾驶/ADAS |
| **ScanNet** | RGB-D | ⭐⭐⭐⭐ | 室内3D场景理解 |

---

## 🤖 机器人 & 强化学习

> 📄 **完整指南** → [docs/robotics.md](docs/robotics.md)

### 🔥 TOP 5

| 数据集 | 规模 | 商业价值 | 核心场景 |
|--------|------|---------|---------|
| **NVIDIA Physical AI** | 15TB/32万+轨迹 | ⭐⭐⭐⭐⭐ | 通用机器人/AV安全 |
| **Open X-Embodiment** | 多机构联合 | ⭐⭐⭐⭐⭐ | 通用机器人策略 |
| **DROID** | 7.6万+轨迹/22种机器人 | ⭐⭐⭐⭐ | 多机器人泛化 |
| **BridgeData V2** | 6万+episodes | ⭐⭐⭐⭐ | 桌面操作 |
| **D4RL** | 多环境 | ⭐⭐⭐ | 离线RL基准 |

---

## 🏭 工业检测 & 制造

> 📄 **完整指南** → [docs/industrial.md](docs/industrial.md)

### 🔥 TOP 5

| 数据集 | 规模 | 商业价值 | 核心场景 |
|--------|------|---------|---------|
| **MVTec AD** | 5000+图/15类 | ⭐⭐⭐⭐⭐ | 工业异常检测金标准 |
| **VisA** | 10000+图/12类 | ⭐⭐⭐⭐⭐ | 电子元件复杂缺陷 |
| **Kaputt (Amazon)** | 23.8万图 | ⭐⭐⭐⭐⭐ | 零售物流损伤检测 |
| **MSDD** | 13.8万图 | ⭐⭐⭐⭐ | 金属表面缺陷 |
| **Wafer Map** | 3.8万图 | ⭐⭐⭐⭐ | 半导体良率 |

---

## 🏥 医疗健康 & 生物信息

> 📄 **完整指南** → [docs/medical.md](docs/medical.md)

### 🔥 TOP 5

| 数据集 | 规模 | 商业价值 | 核心场景 |
|--------|------|---------|---------|
| **MIMIC-IV** | 百万级ICU记录 | ⭐⭐⭐⭐⭐ | 临床预测/药物研发 |
| **NIH Chest X-ray** | 11万+图 | ⭐⭐⭐⭐⭐ | 胸部疾病AI筛查 |
| **CheXpert** | 22万+图 | ⭐⭐⭐⭐⭐ | 放射学AI |
| **TCIA** | 多癌症类型 | ⭐⭐⭐⭐ | 肿瘤影像分析 |
| **gnomAD** | 全基因组 | ⭐⭐⭐⭐ | 基因变异解读 |

---

## 💰 金融 & 风控

> 📄 **完整指南** → [docs/finance.md](docs/finance.md)

### 🔥 TOP 5

| 数据集 | 规模 | 商业价值 | 核心场景 |
|--------|------|---------|---------|
| **Credit Card Fraud** | 28万+交易 | ⭐⭐⭐⭐⭐ | 反欺诈系统 |
| **IEEE-CIS Fraud** | 59万+交易 | ⭐⭐⭐⭐⭐ | 在线支付欺诈 |
| **Lending Club** | 数百万笔贷款 | ⭐⭐⭐⭐ | 信用评估 |
| **Yahoo Finance** | 全球股票 | ⭐⭐⭐⭐ | 量化策略 |
| **SEC EDGAR** | 上市公司文件 | ⭐⭐⭐⭐ | 财务分析/合规 |

---

## 🔊 语音 & 音频

> 📄 **完整指南** → [docs/speech-audio.md](docs/speech-audio.md)

### 🔥 TOP 5

| 数据集 | 规模 | 商业价值 | 核心场景 |
|--------|------|---------|---------|
| **Common Voice** | 2万+h/100+语言 | ⭐⭐⭐⭐⭐ | 多语言语音助手 |
| **LibriSpeech** | 1000h 英语 | ⭐⭐⭐⭐⭐ | ASR 行业基准 |
| **AudioSet** | 200万+/632类 | ⭐⭐⭐⭐⭐ | 音频事件检测 |
| **VoxCeleb** | 数千说话人 | ⭐⭐⭐⭐ | 声纹识别 |
| **People's Speech** | 3万+h | ⭐⭐⭐⭐ | 大规模ASR训练 |

---

## 📝 NLP 任务

> 📄 **完整指南** → [docs/nlp.md](docs/nlp.md)

### 🔥 TOP 5

| 数据集 | 规模 | 商业价值 | 核心场景 |
|--------|------|---------|---------|
| **IMDb Reviews** | 5万条 | ⭐⭐⭐⭐ | 情感分析基准 |
| **Amazon Reviews** | 千万级 | ⭐⭐⭐⭐⭐ | 产品舆情/推荐 |
| **AG News** | 10万+ | ⭐⭐⭐⭐ | 新闻自动分类 |
| **Sentiment140** | 160万推文 | ⭐⭐⭐⭐ | 社交媒体监控 |
| **SQuAD 2.0** | 15万+问答 | ⭐⭐⭐⭐ | 智能问答系统 |

---

## 🛒 推荐系统 & 图网络

> 📄 **完整指南** → [docs/recommendation.md](docs/recommendation.md)

### 🔥 TOP 5

| 数据集 | 规模 | 商业价值 | 核心场景 |
|--------|------|---------|---------|
| **MovieLens 25M** | 2500万评分 | ⭐⭐⭐⭐⭐ | 推荐系统研发 |
| **Amazon Product Data** | 亿级交互 | ⭐⭐⭐⭐⭐ | 电商推荐 |
| **Yelp Open Dataset** | 百万级评论 | ⭐⭐⭐⭐ | POI/本地服务推荐 |
| **MIND (Microsoft)** | 百万级新闻交互 | ⭐⭐⭐⭐ | 新闻/内容推荐 |
| **OGB** | 多种图基准 | ⭐⭐⭐⭐ | 图神经网络 |

---

## ⏱️ 时间序列 & 异常检测

> 📄 **完整指南** → [docs/timeseries.md](docs/timeseries.md)

### 🔥 TOP 5

| 数据集 | 商业价值 | 核心场景 |
|--------|---------|---------|
| **Monash TS Repository** | ⭐⭐⭐⭐⭐ | 多领域时序预测标准 |
| **NAB (Numenta)** | ⭐⭐⭐⭐⭐ | 实时流异常检测 |
| **NASA SMAP & MSL** | ⭐⭐⭐⭐ | 设备故障预警 |
| **SWaT** | ⭐⭐⭐⭐ | 工控安全 |
| **NYC Taxi** | ⭐⭐⭐⭐ | 需求预测/调度 |

---

## 🛍️ 零售 & 电商

> 📄 **完整指南** → [docs/retail.md](docs/retail.md)

### 🔥 TOP 5

| 数据集 | 商业价值 | 核心场景 |
|--------|---------|---------|
| **Instacart Market Basket** | ⭐⭐⭐⭐⭐ | 购物篮分析/推荐 |
| **UCI Online Retail** | ⭐⭐⭐⭐ | RFM/客户分群 |
| **Walmart Sales Forecasting** | ⭐⭐⭐⭐⭐ | 零售需求预测 |
| **Olist Brazilian E-Commerce** | ⭐⭐⭐⭐ | 全链路电商分析 |
| **M5 Forecasting** | ⭐⭐⭐⭐⭐ | 层级时序预测 |

---

## 📄 OCR & 文档理解

> 📄 **完整指南** → [docs/ocr.md](docs/ocr.md)

### 🔥 TOP 5

| 数据集 | 商业价值 | 核心场景 |
|--------|---------|---------|
| **CORD (Receipt)** | ⭐⭐⭐⭐⭐ | 票据/发票识别 |
| **IAM Handwriting** | ⭐⭐⭐⭐ | 手写体识别 |
| **MIST (场景文字)** | ⭐⭐⭐⭐ | 多语言户外文字 |
| **Total-Text** | ⭐⭐⭐⭐ | 弯曲文字检测 |
| **NVIDIA OCR Data** | ⭐⭐⭐⭐⭐ | 通用文档OCR |

---

## 🌍 遥感 & 地理空间

> 📄 **完整指南** → [docs/remote-sensing.md](docs/remote-sensing.md)

### 🔥 TOP 5

| 数据集 | 商业价值 | 核心场景 |
|--------|---------|---------|
| **Sentinel-2** | ⭐⭐⭐⭐⭐ | 农业/城市/环境监测 |
| **SpaceNet** | ⭐⭐⭐⭐⭐ | 建筑/道路提取 |
| **BigEarthNet** | ⭐⭐⭐⭐ | 土地利用分类 |
| **Landsat** | ⭐⭐⭐⭐ | 长时间序列变化检测 |
| **xView** | ⭐⭐⭐⭐ | 高分辨率目标检测 |

---

## ⚡ 能源 & 智慧城市

> 📄 **完整指南** → [docs/energy.md](docs/energy.md)

### 🔥 TOP 5

| 数据集 | 商业价值 | 核心场景 |
|--------|---------|---------|
| **NASA Turbofan (C-MAPSS)** | ⭐⭐⭐⭐⭐ | 预测性维护/RUL |
| **UCI Smart Meter** | ⭐⭐⭐⭐ | 用电负荷预测 |
| **Grid Stability** | ⭐⭐⭐⭐ | 电网故障检测 |
| **ASHRAE Energy** | ⭐⭐⭐⭐ | 建筑能耗优化 |
| **Backblaze Hard Drive** | ⭐⭐⭐⭐⭐ | 硬盘故障预测 |

---

## 📊 经典 ML 基准

> 📄 **完整指南** → [docs/classic-ml.md](docs/classic-ml.md)

| 数据集 | 任务 | 商业价值 | 来源 |
|--------|------|---------|------|
| **Titanic** | 二分类 | ⭐⭐ | Kaggle |
| **House Prices** | 回归 | ⭐⭐⭐ | Kaggle |
| **Credit Card Fraud** | 异常检测 | ⭐⭐⭐⭐⭐ | Kaggle |
| **Adult Income** | 二分类 | ⭐⭐⭐ | UCI |
| **Wine Quality** | 分类/回归 | ⭐⭐ | UCI |

---

## 🔧 工具推荐

| 工具 | 用途 | 安装 |
|------|------|------|
| `datasets` (HF) | 一行加载数据集 | `pip install datasets` |
| `kaggle` CLI | Kaggle 数据下载 | `pip install kaggle` |
| Roboflow | CV 数据集格式转换 | [roboflow.com](https://roboflow.com) |
| DVC | 数据版本管理 | `pip install dvc` |
| Label Studio | 数据标注 | `pip install label-studio` |

---

## 📜 许可证说明

> ⚠️ **重要**：使用任何数据集前，请务必确认其许可证是否允许你的用途（学术/商用）。

| 许可证 | 商用 | 常见数据集 |
|--------|------|-----------|
| CC BY 4.0 | ✅ | COCO, Open Images |
| CC BY-NC | ❌ | CelebA, 部分学术数据集 |
| Apache 2.0 | ✅ | 部分 HF 数据集 |
| 自定义研究协议 | ❌ | ImageNet, Cityscapes, MIMIC |
| 公共领域 | ✅ | LibriSpeech, Landsat |

---

## 🤝 贡献

欢迎提交 PR 补充数据集！请按照以下格式：

```markdown
| **数据集名** | 规模描述 | ⭐⭐⭐⭐ | 许可证 | 核心场景 |
```

## 📄 License

本仓库文档采用 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) 许可。

---

<p align="center">
  <sub>⭐ 觉得有用？给个 Star 支持一下！</sub>
</p>
