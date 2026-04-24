# 🚗 自动驾驶 & 3D 数据集深度指南

> 覆盖多模态感知、3D检测、点云分割、室内3D理解

---

## 🚙 大规模自动驾驶

| 数据集 | 传感器 | 规模 | 商业价值 | 许可证 | 下载 |
|--------|--------|------|---------|--------|------|
| **Waymo Open** | LiDAR+Camera×5 | 1150场景/1200万3D标注 | ⭐⭐⭐⭐⭐ | 自定义(免费研究) | [waymo.com/open](https://waymo.com/open/) |
| **nuScenes** | LiDAR+Radar×5+Cam×6 | 1000场景/140万3D框 | ⭐⭐⭐⭐⭐ | CC BY-NC-SA | [nuscenes.org](https://www.nuscenes.org/) |
| **KITTI** | LiDAR+Stereo Camera | 15000帧/8万+标注 | ⭐⭐⭐⭐ | CC BY-NC-SA | [cvlibs.net](https://www.cvlibs.net/datasets/kitti/) |
| **BDD100K** | Camera | 10万视频/10类 | ⭐⭐⭐⭐ | BSD 3-Clause ✅ | [bdd-data.berkeley.edu](https://bdd-data.berkeley.edu/) |
| **PandaSet** | 2×LiDAR+Camera×6 | 100+场景 | ⭐⭐⭐⭐ | CC BY 4.0 ✅ | [pandaset.org](https://pandaset.org/) |
| **Zenseact Open (ZOD)** | LiDAR+Cam | 10万帧 | ⭐⭐⭐⭐ | CC BY-SA 4.0 ✅ | [zod.zenseact.com](https://zod.zenseact.com/) |
| **Argoverse 2** | LiDAR+Camera×7 | 1000场景/多任务 | ⭐⭐⭐⭐ | CC BY-NC-SA | [argoverse.org](https://www.argoverse.org/) |
| **ONCE** | LiDAR+Camera | 100万帧/半监督 | ⭐⭐⭐ | 研究 | [once-for-auto-driving.github.io](https://once-for-auto-driving.github.io/) |

### 💼 商业落地建议
- **L2+ ADAS 研发**：BDD100K (纯视觉) → nuScenes (多模态) 渐进式开发
- **3D 感知算法**：Waymo 精度最高，适合发论文+产品验证
- **仿真数据补充**：CARLA/NVIDIA Isaac Sim 生成合成数据增强

---

## 🏠 3D 室内 & 点云

| 数据集 | 传感器 | 规模 | 商业价值 | 场景 |
|--------|--------|------|---------|------|
| **ScanNet** | RGB-D | 1513个室内扫描/18类 | ⭐⭐⭐⭐ | 室内导航/AR |
| **S3DIS** | 点云 | 6个大区域/13类 | ⭐⭐⭐⭐ | BIM/建筑数字化 |
| **ScanNet++** | LiDAR+DSLR+iPhone | 460场景/1000+类 | ⭐⭐⭐⭐⭐ | 高精度室内3D |
| **ModelNet40** | 3D CAD | 12311模型/40类 | ⭐⭐⭐ | 3D形状分类 |
| **ShapeNet** | 3D CAD | 5万+模型/55类 | ⭐⭐⭐⭐ | 3D生成/重建 |
| **Toronto-3D** | 移动LiDAR | 城市街景 | ⭐⭐⭐⭐ | 城市3D建图 |
| **Matterport3D** | RGB-D | 90栋建筑/10800全景 | ⭐⭐⭐⭐ | VR看房/室内导航 |

### 💼 商业落地建议
- **AR/VR 导航**：ScanNet/Matterport3D → 室内定位产品
- **BIM/数字孪生**：S3DIS + Toronto-3D → 建筑/城市3D重建
- **3D 电商**：ShapeNet → 商品3D展示与试穿

---

[← 返回主页](../README.md)
