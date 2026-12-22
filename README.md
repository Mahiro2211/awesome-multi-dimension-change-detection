# Awesome Multi-Dimension Change Detection

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> 从 2D 影像、2.5D 高程、3D 点云到 4D 时序的变化检测：论文、数据、工具，以及一套从入门到投稿的研究方法。
>
> A curated list and a research playbook for change detection across 2D, 2.5D, 3D and 4D, centred on one question: **was it a change, or did we just not see it?**

已有的清单大多按模态或场景收录论文。这个仓库多做两件事：把不同维度放在同一个问题下比较，并且给出一条从入门到投稿的研究路线。

## 目录

- [从哪里开始](#从哪里开始)
- [核心观点](#核心观点)
- [维度地图](#维度地图)
- [数据集](#数据集)
- [论文](#论文)
  - [综述](#综述) · [几何与免训练](#几何与免训练) · [观测、遮挡与不确定性](#观测遮挡与不确定性) · [监督学习](#监督学习) · [无监督与自监督](#无监督与自监督) · [JEPA 与三维预训练](#jepa-与三维预训练) · [2D 与零样本](#2d-与零样本) · [2.5D 与跨模态](#25d-与跨模态) · [重建式三维场景变化](#重建式三维场景变化) · [4D 时序](#4d-时序)
- [工具](#工具)
- [相关清单](#相关清单)
- [收录与贡献规则](#收录与贡献规则)

## 从哪里开始

| 你想要 | 去看 |
|---|---|
| 从零学起，知道每一阶段交什么 | [学习路径](docs/learning-path.md) |
| 设计一个经得起审稿的实验 | [研究方法论](docs/methodology.md) |
| 开始一个新实验 | [实验卡模板](templates/experiment-card.md) |

## 核心观点

1. **差异不等于变化。** 两期数据的差异里混着真实变化、采样密度、遮挡、配准残差和表示误差。一个方法应当说明它在排除哪一种。
2. **“没看见”应当是一种输出。** 除了“变”和“未变”，还需要“证据不足”，并同时报告覆盖率。
3. **表示能力高，不代表检测效果好。** 更细的分组能提高理论上限，也会改变最近邻匹配的候选，实际效果要单独测。
4. **先赢过最简单的解释。** 地面分离、调高阈值、同格高差，这三件事能解释掉很多“新方法”的收益。

## 维度地图

| 维度 | 输入 | 擅长 | 典型误报来源 | 起步基线 |
|---|---|---|---|---|
| 2D | 双时相影像 | 地表覆盖、大范围 | 光照、季节、视角、屋顶偏移 | FC-Siam、BIT |
| 2.5D | 双时相 DSM，或 DSM 加影像 | 建筑增高与拆除 | 空洞填零、立面丢失、插值 | 同格高差 dDSM |
| 3D | 双时相点云 | 立面、悬挑、局部改造 | 密度、遮挡、配准、邻近表面误配 | C2C、M3C2 |
| 3D 重建 | 多视角影像，经 3DGS 或前馈重建 | 低成本采集、物体级变化 | 尺度漂移、重建不唯一 | 渲染比较、最近邻 |
| 4D | 多期或连续点云 | 过程、速率、起止时间 | 时间相关噪声、天气 | M3C2 时序、4D-OBC |

## 数据集

| 数据集 | 类型 | 内容 | 入口 | 使用提醒 |
|---|---|---|---|---|
| **MultiChange3D** (2026) | 真实，多传感器 | 10 个场景，每个 2–4 期；增、减、未变 | [论文](https://doi.org/10.5194/isprs-annals-xi-2-2026-639-2026) · [代码](https://github.com/3DOM-FBK/multichange3d) | 适合跨传感器泛化；Vineyard 场景没有真值 |
| **3DBiCD** (2026) | 真实，建筑 | 香港子集含逐点变化、类别与实例号；CC BY 4.0 | [数据](https://doi.org/10.6084/m9.figshare.31745017) · [MSENet](https://github.com/zhanwenxiao/MSENet) | 两期 PLY 字段顺序不同，按名读取 |
| **HKCD** (2024) | 真实，摄影测量 | 香港约 8.1 km²，近 1.28 亿点，二值标注 | [论文](https://doi.org/10.1109/tgrs.2024.3436854) · [代码](https://github.com/zhanwenxiao/PGN3DCD) | 与 3DBiCD 同城，**不能**互作跨城验证；先查地理重叠 |
| **Urb3DCD** (2021) | 模拟机载 LiDAR | 多种密度与噪声配置，多类变化 | [论文](https://doi.org/10.3390/rs13132629) · [代码](https://github.com/IdeGelis/torch-points3d-SiamKPConvVariants) | 适合受控实验；已有工作报告的变化 mIoU 接近 90%，不宜单独支撑结论 |
| **NYC-SCD** (2025) | 真实机载 LiDAR | 22.5 km²，三维语义变化 | [ME-CPT](https://arxiv.org/abs/2501.14004) | 使用前确认是否已公开下载 |
| **LoDA** (2026) | 真实车载 LiDAR | Subiaco 城区，对象级标注 | [预印本](https://arxiv.org/abs/2608.05356) | 单城双期 |
| **SHREC 2023** | 真实加合成街景 | 城市场景点云变化 | [论文](https://doi.org/10.1016/j.cag.2023.06.025) | 街景物体级 |
| **SLPCCD** (2023) | 真实街景 | 由 SHREC 2021 数据发展而来 | [论文](https://doi.org/10.1109/tgrs.2023.3295386) · [代码](https://github.com/wangle53/3DCDNet) | 见下方撤稿提醒 |
| **3DCD** (2023) | 影像到高差 | 双时相影像配高程变化真值 | [论文](https://doi.org/10.1016/j.isprsjprs.2022.12.009) · [代码](https://github.com/VMarsocci/3DCD) | 适合从 2D 过渡到 2.5D |
| **BANDON** (2023) | 斜视航拍影像 | 屋顶、立面与偏移标注 | [论文](https://arxiv.org/abs/2301.10922) · [代码](https://github.com/fitzpchao/BANDON) | 不提供两期绝对高度 |

> **撤稿提醒**　[SHREC 2021 街景点云变化检测论文](https://doi.org/10.1016/j.cag.2021.07.004)已被期刊撤回（[撤稿声明](https://doi.org/10.1016/j.cag.2024.104127)）。我们只核对了撤稿记录，没有读到具体原因。SLPCCD 由该数据发展而来，使用前请自行阅读声明，不建议把它作为唯一基准。

## 论文

标记说明：**〔摘要〕** 收录时只读了摘要或作者仓库说明；**〔题录〕** 只核对了标题、作者与 DOI。没有标记的读过方法与结果。引用任何数字前请回到原文。

### 综述

- [Stilla & Xu 2023](https://doi.org/10.1016/j.isprsjprs.2023.01.010)，城市对象的点云变化检测。〔摘要〕
- [Xiao et al. 2023](https://doi.org/10.1016/j.jag.2023.103258)，按建筑、街景、树木、工地四类对象梳理。〔摘要〕
- [Kharroubi et al. 2022](https://doi.org/10.3390/geomatics2040025)，三维变化检测方法、数据集与指标。〔摘要〕
- [Gomroki et al. 2026](https://doi.org/10.3390/rs18101606)，2D 与 3D 城市变化检测对照。〔摘要〕

### 几何与免训练

- **M3C2**，[Lague et al. 2013](https://doi.org/10.1016/j.isprsjprs.2013.04.009)。沿局部法向比较，并给出检测限。必读。〔题录〕
- **M3C2-EP**，[Winiwarter et al. 2021](https://doi.org/10.1016/j.isprsjprs.2021.06.011)。用误差传播分离信号与噪声。〔题录〕
- **最优传输**，[Fiorucci et al. 2023](https://doi.org/10.1109/IGARSS52108.2023.10283101)。非平衡最优传输处理两期支撑不一致。〔摘要〕
- **隐式表示**，[Naylor et al. 2023](https://arxiv.org/abs/2307.15428)。逐场景拟合连续表面后比较，再用高斯混合分类。需要逐场景优化。〔摘要〕
- **VGGT-CD**，[Zhang et al. 2026](https://arxiv.org/abs/2605.16859) · [代码](https://github.com/WZ-CS/VGGT-CD)。免训练的跨期配准加最近邻变化图。定量评估只覆盖配准，变化图为定性展示。
- **ROI 相似度**，[Wang et al. 2026](https://doi.org/10.3390/electronics15204629)。用区域结构约束逐点扰动。〔摘要〕

### 观测、遮挡与不确定性

> 做“伪变化”之前先读这一节。区分空闲、占据、未知三种状态至少从 2013 年就有人做了，不能当作新贡献。

- **占据一致性**，[Hebel et al. 2013](https://doi.org/10.1016/j.isprsjprs.2013.09.005)。多视角机载激光的变化检测，用证据理论融合射线。〔摘要〕
- **移动测量占据一致性**，[Xiao et al. 2013](https://doi.org/10.5194/isprsannals-ii-5-w2-331-2013)。空、占、未知三态与加权 Dempster–Shafer。〔摘要〕
- **体素射线元数据**，[Gehrung et al. 2018](https://doi.org/10.5194/isprs-annals-IV-2-97-2018)。大范围城市点云的可扩展占据结构。〔摘要〕
- **确定度指数**，[van Arnhem 2025，硕士论文](https://repository.tudelft.nl/record/uuid:b1526eae-f17d-497c-a741-f4528479b03b)。把模型概率与两期遮挡可见性合成置信度。与“允许拒判”最接近。〔摘要〕
- **城市尺度检测限**，[Albaqami et al. 2025](https://arxiv.org/abs/2510.21112)。由配准协方差与粗糙度推出局部检测限；没有单独的遮挡模型。
- **LoDA**，[Wang et al. 2026](https://arxiv.org/abs/2608.05356)。检测限感知的对象级流程与基准。〔摘要〕

### 监督学习

- **Siamese KPConv**，[de Gélis et al. 2023](https://doi.org/10.1016/j.isprsjprs.2023.02.001)。直接在原始点云上做多类变化分割。〔题录〕
- **Change needs change information**，[de Gélis et al. 2023](https://arxiv.org/abs/2304.12639) · [代码](https://github.com/IdeGelis/torch-points3d-SiamKPConvVariants)。加入手工变化特征，变化类 mIoU 提升 4.70 个百分点，说明几何先验仍有价值。〔摘要〕
- **3DCDNet**，[Wang et al. 2023](https://doi.org/10.1109/tgrs.2023.3295386) · [代码](https://github.com/wangle53/3DCDNet)。〔题录〕
- **PGN3DCD**，[Zhan et al. 2024](https://doi.org/10.1109/tgrs.2024.3436854) · [代码](https://github.com/zhanwenxiao/PGN3DCD)。〔摘要〕
- **ME-CPT**，[Zhang et al. 2025](https://arxiv.org/abs/2501.14004)。跨时相点 Transformer 与多任务训练。〔摘要〕
- **语义几何融合**，[Kharroubi et al. 2025](https://doi.org/10.3390/rs17071311)。对象级特征加随机森林。〔摘要〕
- **MSENet**，[Zhan & Chen 2026](https://doi.org/10.1016/j.isprsjprs.2026.03.016) · [代码](https://github.com/zhanwenxiao/MSENet)。端到端建筑实例变化检测。〔摘要〕
- **SRGCD**，[Wu et al., CVPR 2026](https://openaccess.thecvf.com/content/CVPR2026/html/Wu_SRGCD_Stability-Driven_Region_Growth_Framework_for_3D_Change_Detection_CVPR_2026_paper.html) · [仓库](https://github.com/pengmoubuaixuexi/SRGCD)。从可靠的未变种子向外生长。名称里也有“稳定性”，写作时要讲清区别。截至 2026 年 10 月代码未公开。〔摘要〕

### 无监督与自监督

- **深度聚类 + 对比学习**，[de Gélis et al. 2023](https://doi.org/10.1016/j.ophoto.2023.100044)。把变化向量分析搬到点云。〔摘要〕
- **DC3DCD**，[de Gélis et al. 2023](https://doi.org/10.1016/j.isprsjprs.2023.10.022)。无监督多类变化，最后由人给簇命名。〔摘要〕
- **MUCD**，[Wu et al., AAAI 2025](https://doi.org/10.1609/aaai.v39i8.32918)。掩码一致性的无监督点云变化检测，JEPA 路线必须比较的对象。〔题录〕
- **GMM + EMD**，[Santos et al. 2024](https://doi.org/10.2514/6.2024-1960) · [代码](https://github.com/nasa/isaac/tree/master/anomaly/gmm-change-detection)。空间站场景的轻量无监督方法。〔摘要〕

### JEPA 与三维预训练

- **I-JEPA**，[Assran et al. 2023](https://arxiv.org/abs/2301.08243)。由上下文块预测目标块的表征。〔摘要〕
- **Point-JEPA**，[Saito et al. 2024](https://arxiv.org/abs/2404.16432) · [代码](https://github.com/Ayumu-J-S/Point-JEPA)；**3D-JEPA**，[Hu et al. 2024](https://arxiv.org/abs/2409.15803)。〔摘要〕
- **AD-L-JEPA**，[Zhu et al. 2025](https://arxiv.org/abs/2501.04969) · [代码](https://github.com/HaoranZhuExplorer/adljepa)。预测鸟瞰图表征的车载 LiDAR 预训练。〔摘要〕
- **J3PA**，[Nässlander et al. 2026](https://arxiv.org/abs/2611.35165)。专门处理点云 JEPA 的**位置信息泄漏**，动手前必读。〔摘要〕
- **SR-JEPA**，[Zhou et al. 2026](https://arxiv.org/abs/2608.05774)。直接查询预测通路：整个物体缺失时能推断出什么。〔摘要〕
- **ChangeJEPA**，[Wijenayake et al. 2026](https://arxiv.org/abs/2611.05570)。先预测后时相表征再比较。训练用到变化标签，只做了 2D 影像。
- **Sonata**，[Wu et al. 2025](https://arxiv.org/abs/2503.16429) · [代码](https://github.com/facebookresearch/sonata)；**Concerto**，[Zhang et al. 2025](https://arxiv.org/abs/2510.23607) · [代码](https://github.com/Pointcept/Concerto)。可作冻结编码器。Sonata 讨论的“几何捷径”与变化检测直接相关。〔摘要〕

### 2D 与零样本

- **FC-Siam**，[Daudt et al. 2018](https://arxiv.org/abs/1810.08462)；**STANet / LEVIR-CD**，[Chen & Shi 2020](https://doi.org/10.3390/rs12101662)；**BIT**，[Chen et al. 2021](https://arxiv.org/abs/2103.00208)；**ChangeFormer**，[Bandara & Patel 2022](https://arxiv.org/abs/2201.01293)。经典起点。〔题录〕
- **AnyChange**，[Zheng et al., NeurIPS 2024](https://arxiv.org/abs/2402.01188) · [代码](https://github.com/Z-Zheng/pytorch-change-models)。在 SAM 隐空间做双时相匹配，免训练。〔摘要〕
- **SpotDiff**，[Upadhyaya et al. 2026](https://arxiv.org/abs/2611.17172)。组合 DINOv3、AnyUp 与 SAM 3 的免训练流程。〔摘要〕
- **DiffRegCD**，[Madani et al. 2025](https://arxiv.org/abs/2511.07935)。配准与变化检测合一。〔摘要〕

### 2.5D 与跨模态

- **MTBIT / 3DCD**，[Marsocci et al. 2023](https://doi.org/10.1016/j.isprsjprs.2022.12.009) · [代码](https://github.com/VMarsocci/3DCD)。由双时相影像推断高程变化。〔摘要〕
- **DPG-CD**，[Zhang et al. 2026](https://arxiv.org/abs/2605.07151)。前时相 DSM 加后时相影像，联合二维语义与三维高差。〔摘要〕
- **机载 LiDAR 降维**，[Yadav et al. 2022](https://arxiv.org/abs/2204.12535)。压缩点云后检测建筑新建、拆除、增高、降低。〔摘要〕
- **SynRS3D**，[Song et al., NeurIPS 2024](https://arxiv.org/abs/2406.18151) · [代码](https://github.com/JTRNEO/SynRS3D)。单目遥感高度估计的合成数据。〔摘要〕

### 重建式三维场景变化

- **3DGS-CD**，[Lu et al. 2024](https://arxiv.org/abs/2411.03706)。多视角影像的物体重排检测。〔摘要〕
- **GS-DIFF**，[Galappaththige et al. 2026](https://arxiv.org/abs/2605.07203)。直接比较高斯基元，并建模未变区域的重建漂移。与“没变也会不同”是同一问题的另一种形式。〔摘要〕
- **O-SCD**，[Galappaththige et al., CVPR 2026](https://arxiv.org/abs/2511.12370)；[O-SCD++](https://arxiv.org/abs/2610.24462)。在线、无标签的场景变化检测。〔摘要〕
- **PlenoCI**，[Lai et al. 2026](https://arxiv.org/abs/2609.28930)。针对独立重建之间的误报。〔摘要〕
- **VGGT-Δ**，[Masquil et al. 2026](https://arxiv.org/abs/2612.12912)。冻结几何基础模型加轻量适配器，两张无位姿图像即可。〔摘要〕

### 4D 时序

- **4D objects-by-change**，[Anders et al. 2020](https://doi.org/10.1016/j.isprsjprs.2019.11.025)；[自动化版本 2021](https://doi.org/10.1016/j.isprsjprs.2021.01.015)。从激光时序中分割地表活动。〔题录〕
- **Cross4D-JEPA**，[Nguyen et al. 2026](https://arxiv.org/abs/2607.00514)。由二维基础模型蒸馏 4D 点云表征。〔摘要〕

## 工具

- [CloudCompare](https://github.com/CloudCompare/CloudCompare)：先用眼睛看误差，再写代码。
- [py4dgeo](https://github.com/3dgeo-heidelberg/py4dgeo)：M3C2、M3C2-EP、4D-OBC、ICP 的 Python 接口。
- [Open3D](https://github.com/isl-org/Open3D)、[PDAL](https://github.com/PDAL/PDAL)：点云处理与批量流程。
- [CSF](https://github.com/jianboqi/CSF)：布料模拟地面滤波，“地面对照”实验会用到。
- [Pointcept](https://github.com/Pointcept/Pointcept)：三维骨干网络与预训练。
- [Open-CD](https://github.com/likyoo/open-cd)：二维变化检测工具箱。

## 相关清单

- [awesome-remote-sensing-change-detection](https://github.com/wenhwu/awesome-remote-sensing-change-detection)：遥感影像变化检测，更新频繁。
- [Awesome-Scene-Change-Detection](https://github.com/DoongLi/Awesome-Scene-Change-Detection)：机器人视角的场景变化检测。

## 收录与贡献规则

欢迎提 Issue 或 PR。一条记录请包含：可打开的 DOI 或 arXiv 链接、一句话说明**它解决了哪种差异来源**、代码链接（若有）、阅读深度标记。

- 预印本写明年份，正式发表后更新链接。
- 收录前查一次撤稿状态。
- 不收录只有新闻稿、没有论文或代码的工作。
- 负结果与复现失败同样欢迎，请附 [实验卡](templates/experiment-card.md)。

*文献核对日期：2026-12-22。*
