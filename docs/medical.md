# 🏥 医疗健康 & 生物信息数据集深度指南

> 医疗AI是全球增长最快的AI应用市场之一

---

## 🩻 医学影像

| 数据集 | 规模 | 商业价值 | 许可证 | 模态 | 下载 |
|--------|------|---------|--------|------|------|
| **NIH Chest X-ray14** | 11万+图/14种病变 | ⭐⭐⭐⭐⭐ | CC0 ✅ | X光 | [NIH Box](https://nihcc.app.box.com/v/ChestXray-NIHCC) |
| **CheXpert** | 22万+图/14标签 | ⭐⭐⭐⭐⭐ | 研究协议 | 胸部X光 | [Stanford](https://stanfordmlgroup.github.io/competitions/chexpert/) |
| **TCIA** | 多癌种/多模态 | ⭐⭐⭐⭐⭐ | CC BY 3.0 ✅ | CT/MRI/PET | [cancerimagingarchive.net](https://www.cancerimagingarchive.net/) |
| **OASIS** | 2000+脑扫描 | ⭐⭐⭐⭐ | 免费注册 | 脑MRI/PET | [oasis-brains.org](https://www.oasis-brains.org/) |
| **DeepLesion** | 3.2万+CT标注 | ⭐⭐⭐⭐ | CC0 ✅ | CT | NIH |
| **OpenNeuro** | 700+数据集 | ⭐⭐⭐⭐ | 多种 | MRI/fMRI/EEG | [openneuro.org](https://openneuro.org/) |
| **ISIC (皮肤镜)** | 7万+图 | ⭐⭐⭐⭐⭐ | CC BY-NC ✅ | 皮肤镜 | [isic-archive.com](https://www.isic-archive.com/) |
| **Retinal OCT** | 10万+图 | ⭐⭐⭐⭐ | CC BY 4.0 ✅ | 眼底OCT | Kaggle |

### 💼 影像AI商业场景
- **胸部X光筛查**（CheXpert/NIH）→ 数十亿美元市场
- **皮肤癌筛查APP**（ISIC）→ 消费级医疗AI
- **眼底病变筛查**（Retinal OCT）→ 糖尿病视网膜病变早筛

---

## 🧬 基因组 & 生物信息

| 数据集 | 规模 | 商业价值 | 说明 |
|--------|------|---------|------|
| **gnomAD** | 76万+外显子/16万+全基因组 | ⭐⭐⭐⭐⭐ | 变异解读/精准医疗 |
| **1000 Genomes** | 2500+个体 | ⭐⭐⭐⭐ | 群体遗传学基础 |
| **NCBI GEO** | 百万+样本 | ⭐⭐⭐⭐⭐ | 基因表达/药物靶点 |
| **NCBI SRA** | PB级测序数据 | ⭐⭐⭐⭐ | 原始NGS数据 |
| **GenBank** | 数亿序列 | ⭐⭐⭐⭐ | DNA序列注释 |
| **UniProt** | 2亿+蛋白质 | ⭐⭐⭐⭐⭐ | 蛋白质结构/药物设计 |
| **PDB** | 20万+结构 | ⭐⭐⭐⭐⭐ | 3D蛋白质结构 |

---

## 🏥 临床 & 电子病历

| 数据集 | 规模 | 商业价值 | 获取条件 |
|--------|------|---------|---------|
| **MIMIC-IV** | 40万+ICU入院 | ⭐⭐⭐⭐⭐ | PhysioNet认证 |
| **eICU** | 20万+ICU患者/多中心 | ⭐⭐⭐⭐ | PhysioNet认证 |
| **MIMIC-CXR** | 37万+影像+报告 | ⭐⭐⭐⭐⭐ | PhysioNet认证 |
| **HealthData.gov** | 多种公卫数据 | ⭐⭐⭐ | 公开 |
| **PhysioNet** | 多种生理信号 | ⭐⭐⭐⭐ | 注册 |

### 💼 商业落地建议
- **药物研发**：UniProt + PDB → AI辅助药物设计（AlphaFold路线）
- **临床决策支持**：MIMIC-IV → 重症预警/用药推荐
- **基因检测服务**：gnomAD → 变异致病性判读

> ⚠️ **合规要求**：MIMIC等临床数据需完成CITI培训并签署DUA协议

---

[← 返回主页](../README.md)
