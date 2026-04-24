# 👁️ 计算机视觉数据集深度指南

> 覆盖目标检测、图像分类、语义分割、人脸识别、动作识别、姿态估计

---

## 🎯 目标检测 & 实例分割

| 数据集 | 规模 | 商业价值 | 许可证 | 下载 | 场景 |
|--------|------|---------|--------|------|------|
| **MS COCO** | 33万图/80类/150万标注 | ⭐⭐⭐⭐⭐ | CC BY 4.0 ✅ | [官网](https://cocodataset.org/) | 检测/分割/关键点行业标准 |
| **Open Images v7** | 900万图/600+类 | ⭐⭐⭐⭐⭐ | CC BY 4.0 ✅ | [Google](https://storage.googleapis.com/openimages/web/index.html) | 大规模长尾识别 |
| **LVIS** | COCO图/1000+类 | ⭐⭐⭐⭐ | BSD ✅ | [官网](https://www.lvisdataset.org/) | 开放词汇/长尾检测 |
| **Pascal VOC 2012** | 2万图/20类 | ⭐⭐⭐ | 研究 | [Oxford](http://host.robots.ox.ac.uk/pascal/VOC/) | 入门基准 |
| **Objects365** | 200万图/365类 | ⭐⭐⭐⭐ | CC BY-NC | [官网](https://www.objects365.org/) | 中国发起的大规模检测 |

### 💼 商业落地建议
- **安防监控**：COCO + Open Images 预训练 → 行业数据微调
- **零售货架分析**：Open Images 含大量消费品类别，直接可用
- **内容审核**：COCO 的 80 类覆盖常见违规物品

---

## 🖼️ 图像分类

| 数据集 | 规模 | 商业价值 | 许可证 | 下载 | 场景 |
|--------|------|---------|--------|------|------|
| **ImageNet (ILSVRC)** | 1400万图/2万+类 | ⭐⭐⭐⭐⭐ | 研究协议 | [官网](https://www.image-net.org/) | 骨干网络预训练 |
| **CIFAR-10/100** | 6万图/10or100类 | ⭐⭐ | MIT ✅ | [Toronto](https://www.cs.toronto.edu/~kriz/cifar.html) | 快速实验 |
| **Food-101** | 10万图/101类 | ⭐⭐⭐ | 研究 | [ETH](https://data.vision.ee.ethz.ch/cvl/food-101.htm) | 餐饮/健康APP |
| **Stanford Cars** | 1.6万图/196类 | ⭐⭐⭐ | 研究 | [Stanford](https://ai.stanford.edu/~jkrause/cars/car_dataset.html) | 车辆识别 |
| **iNaturalist** | 100万+图/10000+种 | ⭐⭐⭐⭐ | CC BY ✅ | [官网](https://www.inaturalist.org/) | 生态/农业/细粒度 |

---

## 🏙️ 语义分割 & 场景理解

| 数据集 | 规模 | 商业价值 | 许可证 | 下载 | 场景 |
|--------|------|---------|--------|------|------|
| **Cityscapes** | 5000精标/20000粗标/30类 | ⭐⭐⭐⭐⭐ | 自定义(需申请) | [官网](https://www.cityscapes-dataset.com/) | 自动驾驶/城市理解 |
| **ADE20K** | 2.5万图/150类 | ⭐⭐⭐⭐ | BSD ✅ | [MIT](https://groups.csail.mit.edu/vision/datasets/ADE20K/) | 通用场景解析 |
| **Visual Genome** | 10万图/密集标注 | ⭐⭐⭐⭐ | CC BY 4.0 ✅ | [官网](https://visualgenome.org/) | 视觉关系理解 |
| **Mapillary Vistas** | 2.5万图/66类/多样化 | ⭐⭐⭐⭐⭐ | CC BY-NC-SA | [官网](https://www.mapillary.com/dataset/vistas) | 全球街景分割 |

---

## 👤 人脸识别 & 分析

| 数据集 | 规模 | 商业价值 | 许可证 | 场景 |
|--------|------|---------|--------|------|
| **VGGFace2** | 330万图/9131人 | ⭐⭐⭐⭐ | CC BY-SA ✅ | 身份验证 |
| **CelebA** | 20万+图/40属性 | ⭐⭐⭐⭐ | 非商用 ❌ | 人脸属性/生成 |
| **LFW** | 1.3万图/5749人 | ⭐⭐⭐ | 研究 | 人脸验证基准 |
| **WebFace42M** | 4200万图/200万人 | ⭐⭐⭐⭐⭐ | 研究 | 大规模人脸识别 |
| **WIDER FACE** | 3.2万图/39万人脸 | ⭐⭐⭐⭐ | 研究 | 人脸检测 |

> ⚠️ **注意**：人脸数据集的商用需特别注意隐私法规（GDPR等）

---

## 🏃 动作识别 & 视频理解

| 数据集 | 规模 | 商业价值 | 场景 |
|--------|------|---------|------|
| **Kinetics-700** | 65万+视频/700类 | ⭐⭐⭐⭐⭐ | 视频内容理解 |
| **Something-Something v2** | 22万视频 | ⭐⭐⭐⭐ | 细粒度动作 |
| **Ego-Exo4D** | 1400+h | ⭐⭐⭐⭐⭐ | 第一/第三人称理解 |
| **ActivityNet** | 2万视频/200类 | ⭐⭐⭐⭐ | 时序动作定位 |
| **AVA (Atomic Visual Actions)** | 43万标注 | ⭐⭐⭐⭐ | 时空动作检测 |

---

## 🦴 姿态估计

| 数据集 | 规模 | 商业价值 | 场景 |
|--------|------|---------|------|
| **MPII Human Pose** | 2.5万图/410动作 | ⭐⭐⭐⭐ | 人体关键点 |
| **COCO Keypoints** | 33万图/17关键点 | ⭐⭐⭐⭐⭐ | 通用姿态估计 |
| **Human3.6M** | 360万帧/3D | ⭐⭐⭐⭐⭐ | 3D姿态/动捕 |
| **AthletePose3D** | 运动员专用 | ⭐⭐⭐⭐ | 体育分析 |

---

[← 返回主页](../README.md)
