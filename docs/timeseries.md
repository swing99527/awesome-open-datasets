# ⏱️ 时间序列 & 异常检测数据集深度指南

---

## 📈 时序预测

| 数据集 | 领域 | 商业价值 | 下载 |
|--------|------|---------|------|
| **Monash TS Repository** | 30+领域综合 | ⭐⭐⭐⭐⭐ | [forecastingdata.org](https://forecastingdata.org/) |
| **M4 Competition** | 10万条/多频率 | ⭐⭐⭐⭐⭐ | [GitHub](https://github.com/Mcompetitions/M4-methods) |
| **M5 Forecasting** | 零售层级预测 | ⭐⭐⭐⭐⭐ | [Kaggle](https://www.kaggle.com/c/m5-forecasting-accuracy) |
| **Traffic (SF)** | 交通流量/862传感器 | ⭐⭐⭐⭐ | UCI/HF |
| **Electricity** | 370客户用电 | ⭐⭐⭐⭐ | UCI |
| **ETT (电力变压器)** | 温度+负载 | ⭐⭐⭐⭐ | [GitHub](https://github.com/zhouhaoyi/ETDataset) |
| **Weather** | 21特征/10分钟 | ⭐⭐⭐ | HF |
| **NYC Taxi** | 百万级出行 | ⭐⭐⭐⭐ | [NYC Open Data](https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page) |

---

## 🚨 异常检测

| 数据集 | 类型 | 商业价值 | 场景 |
|--------|------|---------|------|
| **NAB (Numenta)** | 单变量/标注 | ⭐⭐⭐⭐⭐ | 实时流异常检测基准 |
| **Yahoo Anomaly** | 真实+合成 | ⭐⭐⭐⭐ | 生产环境流量 |
| **NASA SMAP & MSL** | 多变量/航天遥测 | ⭐⭐⭐⭐ | 设备故障预警 |
| **SMD** | 多变量/服务器 | ⭐⭐⭐⭐ | IT运维 |
| **SWaT** | 多变量/工控 | ⭐⭐⭐⭐⭐ | 工业控制安全 |
| **WADI** | 多变量/水处理 | ⭐⭐⭐⭐ | 水务系统 |
| **mTSBench** | 344条/19数据集 | ⭐⭐⭐⭐ | 综合基准 |
| **PSM (eBay)** | 多变量/服务器 | ⭐⭐⭐⭐ | 电商运维 |

---

## 🔧 预测性维护 (RUL)

| 数据集 | 商业价值 | 说明 |
|--------|---------|------|
| **NASA C-MAPSS** | ⭐⭐⭐⭐⭐ | 涡扇发动机剩余寿命预测 |
| **FEMTO Bearing** | ⭐⭐⭐⭐ | 轴承加速退化实验 |
| **Backblaze Hard Drive** | ⭐⭐⭐⭐⭐ | 硬盘SMART数据(真实生产) |
| **Azure Predictive Maintenance** | ⭐⭐⭐⭐ | 微软模拟数据集 |

### 💼 商业落地建议
- **零售需求预测**：M5 → 库存优化(直接收益)
- **IT运维AIOps**：SMD/PSM → 服务器故障预测
- **工控安全**：SWaT → SCADA系统入侵检测
- **设备维护**：C-MAPSS/Backblaze → 预测性维护(减少停机)

---

[← 返回主页](../README.md)
