# 🏭 工业检测 & 制造数据集深度指南

> 工业AI最具商业变现潜力的领域之一

---

## 🔍 表面缺陷 & 异常检测

| 数据集 | 规模 | 商业价值 | 许可证 | 行业 | 下载 |
|--------|------|---------|--------|------|------|
| **MVTec AD** | 5000+图/15类 | ⭐⭐⭐⭐⭐ | CC BY-NC-SA | 通用工业 | [mvtec.com](https://www.mvtec.com/company/research/datasets/mvtec-ad) |
| **MVTec LOCO-AD** | 3644图/5类 | ⭐⭐⭐⭐ | CC BY-NC-SA | 逻辑约束缺陷 | [mvtec.com](https://www.mvtec.com/company/research/datasets/mvtec-loco) |
| **VisA** | 10000+图/12类 | ⭐⭐⭐⭐⭐ | CC BY 4.0 ✅ | 电子元件(PCB等) | [GitHub](https://github.com/amazon-science/spot-diff) |
| **Kaputt (Amazon)** | 23.8万图 | ⭐⭐⭐⭐⭐ | Apache 2.0 ✅ | 零售物流损伤 | Amazon Science |
| **BTAD** | 2830图/3类 | ⭐⭐⭐ | CC BY-SA ✅ | 真实工厂 | GitHub |

---

## 🏗️ 金属 & 材料

| 数据集 | 规模 | 商业价值 | 行业 |
|--------|------|---------|------|
| **MSDD** | 13.8万图 | ⭐⭐⭐⭐ | 铸造金属光学检测 |
| **MPDD** | 多类金属零件 | ⭐⭐⭐⭐ | 汽车/机加工表面 |
| **NEU Surface Defect** | 1800图/6类 | ⭐⭐⭐⭐ | 热轧钢板 |
| **GC10-DET** | 3570图/10类 | ⭐⭐⭐ | 钢带表面 |
| **Casting Product** | 7348图/2类 | ⭐⭐⭐ | 铸件气孔/缩松 |

---

## 💾 半导体 & 电子

| 数据集 | 规模 | 商业价值 | 场景 |
|--------|------|---------|------|
| **Wafer Map** | 3.8万图 | ⭐⭐⭐⭐⭐ | 晶圆缺陷模式识别 |
| **PCB Defect** | 多种 | ⭐⭐⭐⭐ | PCB板AOI检测 |
| **DAGM** | 合成纹理/10类 | ⭐⭐⭐ | 纹理缺陷基准 |

---

## 🏗️ 基础设施 & 安全

| 数据集 | 商业价值 | 场景 |
|--------|---------|------|
| **PPE Detection (SH17)** | ⭐⭐⭐⭐⭐ | 安全帽/防护装备佩戴检测 |
| **Concrete Crack** | ⭐⭐⭐⭐ | 混凝土裂缝检测 |
| **Bridge Structural Health** | ⭐⭐⭐⭐ | 桥梁结构健康监测 |

### 💼 商业落地建议
- **估值最高场景**：半导体良率(Wafer Map) → 单个晶圆价值极高
- **最快落地**：MVTec AD/VisA 预训练 → 工厂专用缺陷微调
- **替代人工**：PPE检测 → 建筑工地安全合规自动化
- **技术路线**：2025年主流是 **无监督/少样本异常检测**（因为缺陷样本天然稀少）

---

## 📚 综合资源

- [awesome-industrial-anomaly-detection](https://github.com/M-3LAB/awesome-industrial-anomaly-detection) - 工业异常检测论文+数据集大全
- [awesome-industrial-datasets](https://github.com/makinarocks/awesome-industrial-datasets) - 170+工业数据集索引

---

[← 返回主页](../README.md)
