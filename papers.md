# Urban Intelligence 文献调研

截至 2026-12-09，收录 51 篇正式发表或由会议主办方确认录用的代表作，覆盖四类九个方向。每篇短评概述论文提出的方法、数据或系统，以及实验报告的关键结果。

## 收录标准

- **会议**优先 CCF A，以及指定的 ECCV、EMNLP、ICRA。本目录收录 AAAI 1 篇。会议名与分级均按 CCF 2026 年第七版标注，早年发表的论文也采用这版目录。EMNLP Industry Track 和 KDD Applied Data Science 按实际轨道标注。 [CCF 正式发布](https://www.ccf.org.cn/Academic_Evaluation/By_category/2026-03-31/870181.shtml) · [第七版官方目录 PDF](https://www.ccf.org.cn/ccf/contentcore/resource/download?ID=112CF3BF7E1140ACEB271ADAED12A67ADFABB8FF099E40C2759502A85C8A281F)
- **期刊**收录 CCF A、B，以及直接相关的 Nature、Nature Communications、Nature Machine Intelligence、Nature Computational Science 和 PNAS 论文。IEEE 期刊有正式卷期的按卷期年份记录，仅在线发表的按在线年份标注。
- **证据**以会议录、官方录用目录、出版方页面或正式 DOI 为准。条目按论文的主要研究问题组织。

| 一级类 | 二级方向 | 条目 |
| --- | --- | ---: |
| 城市环境与空间智能 | [A1 空间表示、感知与推理](#a1) · [A2 场景重建与生成](#a2) · [A3 动态世界模型与交互仿真](#a3) | 18 |
| 城市具身智能 | [B1 单体具身自主](#b1) · [B2 多体具身协作](#b2) | 10 |
| 人类行为与人口仿真 | [C1 个体行为与社会互动仿真](#c1) · [C2 人群出行与交通仿真](#c2) | 12 |
| 城市服务与系统决策 | [D1 需求与服务供给建模](#d1) · [D2 系统决策与优化](#d2) | 11 |

## A. 城市环境与空间智能

<a id="a1"></a>
### A1. 城市空间表示、感知与推理

| 论文 | 发表 | 主要贡献与发现 |
| --- | --- | --- |
| [CityGPT: Empowering Urban Spatial Cognition of Large Language Models](https://doi.org/10.1145/3711896.3736878) | KDD 2025 · CCF A | 把地图知识整理成城市空间指令，并建立 CityEval 基准。小模型经微调后在部分地理推理任务上超过闭源模型。 |
| [UrbanLLaVA: A Multi-modal Large Language Model for Urban Intelligence](https://openaccess.thecvf.com/content/ICCV2025/papers/Feng_UrbanLLaVA_A_Multi-modal_Large_Language_Model_for_Urban_Intelligence_ICCV_2025_paper.pdf#page=1) | ICCV 2025 · CCF A | 联合建模遥感、街景、地理数据和出行轨迹。在三座城市的评测中，单模态和跨模态任务均优于所比较的通用模型。 |
| [Deep learning-based robust positioning for all-weather autonomous driving](https://www.nature.com/articles/s42256-022-00520-5) | Nature Machine Intelligence 2022 | GRAMME 用多传感器自监督学习车辆运动与场景深度。道路实验表明，加入雷达能提高雨雪条件下的估计稳健性。 |
| [CityEQA: A Hierarchical LLM Agent on Embodied Question Answering Benchmark in City Space](https://aclanthology.org/2025.emnlp-main.630/) | EMNLP 2025 · 主会 | 构建 1,412 个城市具身问答案例，并用分层智能体主动探索取证。答题准确率达到人类水平的 60.7%。 |
| [ReFound: Crafting a Foundation Model for Urban Region Understanding upon Language and Visual Foundations](https://doi.org/10.1145/3637528.3671992) | KDD 2024 · CCF A | 通过地理数据掩码训练和跨模态空间对齐学习区域表示。在六个真实数据集上的三类城市理解任务中优于基线。 |
| [UrbanVideo-Bench: Benchmarking Vision-Language Models on Embodied Intelligence with Video Data in Urban Spaces](https://aclanthology.org/2025.acl-long.1558/) | ACL 2025 · CCF A | 用 1,500 段城市航拍第一视角视频构建 5,200 道题。17 个视频语言模型的评测揭示了它们在运动中理解城市空间的局限。 |

<a id="a2"></a>
### A2. 城市场景重建与生成

| 论文 | 发表 | 主要贡献与发现 |
| --- | --- | --- |
| [CityDreamer: Compositional Generative Model of Unbounded 3D Cities](https://openaccess.thecvf.com/content/CVPR2024/papers/Xie_CityDreamer_Compositional_Generative_Model_of_Unbounded_3D_Cities_CVPR_2024_paper.pdf#page=1) | CVPR 2024 · CCF A | 分别生成建筑实例与背景，再合成可扩展的三维城市。实验表明，这种分解兼顾了整体生成质量和局部编辑能力。 |
| [CityGaussian: Real-time High-quality Large-Scale Scene Rendering with Gaussians](https://www.ecva.net/papers/eccv_2024/papers_ECCV/papers/02472.pdf#page=1) | ECCV 2024 · 指定会议 | 将大场景分块训练，并按视距选择高斯细节层级。在多个尺度的大场景中实现高质量实时渲染。 |
| [Street Gaussians: Modeling Dynamic Urban Scenes with Gaussian Splatting](https://www.ecva.net/papers/eccv_2024/papers_ECCV/html/9243_ECCV_2024_paper.php) | ECCV 2024 · 指定会议 | 用独立的高斯表示重建车辆与背景，支持编辑动态街景。在 KITTI 和 Waymo 上提高重建质量，报告渲染速度达 135 FPS。 |
| [WildCity: A Real-World Dataset for City-Scale Rendering and Beyond](https://eccv.ecva.net/Conferences/2026/AcceptedPapers) | ECCV 2026 · 官方录用目录 | 发布 18 条实采城市轨迹，平均长度约 84 公里，并将重建场景接入闭环仿真。分析了大范围外推与重建不确定性带来的困难。 [论文](https://arxiv.org/abs/2607.06838) |
| [Block-NeRF: Scalable Large Scene Neural View Synthesis](https://openaccess.thecvf.com/content/CVPR2022/papers/Tancik_Block-NeRF_Scalable_Large_Scene_Neural_View_Synthesis_CVPR_2022_paper.pdf#page=1) | CVPR 2022 · CCF A | 把城市划分成可独立训练和更新的 NeRF 块，使渲染耗时与场景总规模解耦。用 280 万张图像重建了旧金山一片街区。 |
| [MatrixCity: A Large-scale City Dataset for City-scale Neural Rendering and Beyond](https://openaccess.thecvf.com/content/ICCV2023/papers/Li_MatrixCity_A_Large-scale_City_Dataset_for_City-scale_Neural_Rendering_and_ICCV_2023_paper.pdf#page=1) | ICCV 2023 · CCF A | 发布两座合成城市约 52 万张航拍和街景图像及精确标注。统一评测揭示了从街区扩展到城市尺度时的渲染难点。 |

<a id="a3"></a>
### A3. 动态世界模型与交互仿真

| 论文 | 发表 | 主要贡献与发现 |
| --- | --- | --- |
| [OccWorld: Learning a 3D Occupancy World Model for Autonomous Driving](https://www.ecva.net/papers/eccv_2024/papers_ECCV/papers/02024.pdf#page=1) | ECCV 2024 · 指定会议 | 将三维占据编码为离散标记，联合预测环境变化和自车轨迹。在 nuScenes 上无需实例与地图监督也能取得有竞争力的规划结果。 |
| [Vista: A Generalizable Driving World Model with High Fidelity and Versatile Controllability](https://papers.nips.cc/paper_files/paper/2024/hash/a6a066fb44f2fe0d36cf740c873b8890-Abstract-Conference.html) | NeurIPS 2024 · CCF A | 通过动态物体和结构约束改善可控驾驶视频生成。较最佳驾驶世界模型基线，FID 降低 55%，FVD 降低 27%。 |
| [Navigation World Models](https://openaccess.thecvf.com/content/CVPR2025/papers/Bar_Navigation_World_Models_CVPR_2025_paper.pdf#page=1) | CVPR 2025 · CCF A | 根据观测和动作预测未来画面。在熟悉环境中，模型既能通过模拟构造路径，也能对外部策略生成的候选路径排序。 |
| [MetaUrban: An Embodied AI Simulation Platform for Urban Micromobility](https://proceedings.iclr.cc/paper_files/paper/2025/hash/ad63cdaffe7c95c5f9c12276cdd893f9-Abstract-Conference.html) | ICLR 2025 · CCF A | 程序化组装街道场景、行人和车辆。消融实验表明，场景的组合多样性提高了导航策略的泛化能力和安全性。 |
| [Driving into the Future: Multiview Visual Forecasting and Planning with World Model for Autonomous Driving](https://openaccess.thecvf.com/content/CVPR2024/papers/Wang_Driving_into_the_Future_Multiview_Visual_Forecasting_and_Planning_with_CVPR_2024_paper.pdf#page=1) | CVPR 2024 · CCF A | 联合生成动作条件下的多视角驾驶视频，并在预测场景中选择轨迹。在 nuScenes 上降低了规划碰撞率。 |
| [SimWorld: An Open-ended Simulator for Agents in Physical and Social Worlds](https://papers.nips.cc/paper_files/paper/2025/hash/f1eff44d59d9c66cc6e359d36d80b0b9-Abstract-Conference.html) | NeurIPS 2025 · CCF A | 在可程序化生成的街区中统一模拟物理与社会交互。导航和多人配送实验揭示了模型在环境中重新规划及协调行动时的局限。 |

## B. 城市具身智能

<a id="b1"></a>
### B1. 单体具身自主

| 论文 | 发表 | 主要贡献与发现 |
| --- | --- | --- |
| [CityWalker: Learning Embodied Urban Navigation from Web-Scale Videos](https://ieeexplore.ieee.org/abstract/document/11092301/) | CVPR 2025 · CCF A | 从公开视频中学习街头局部导航策略，并在真实机器人上测试。增加训练视频的规模和多样性提高了导航表现。 |
| [CityNavAgent: Aerial Vision-and-Language Navigation with Hierarchical Semantic Planning and Global Memory](https://aclanthology.org/2025.acl-long.1511/) | ACL 2025 · CCF A | 把空中语言导航拆成多级语义目标，并用拓扑记忆保存航迹。在连续城市环境的基准中提高了导航成功率。 |
| [360CityArena: A Realistic Virtual Urban Navigation Benchmark for Embodied Agents](https://360mm-team.github.io/360CityArena/) | ECCV 2026 · [官方录用目录](https://eccv.ecva.net/Conferences/2026/AcceptedPapers) | 将秋叶原的 360° 视频组成可探索的视点图，设置 175 道任务。项目评测中最佳模型得分 43.8%，熟悉该地的人类为 77.3%。 |
| [Group Surfing: A Pedestrian-Based Approach to Sidewalk Robot Navigation](https://doi.org/10.1109/ICRA.2019.8793608) | ICRA 2019 · 指定会议 | 在人多时跟随合适的行人群，在人少时沿人行道边缘导航。仿真与硬件演示验证了这两种策略可结合避碰运行。 |
| [CityNav: A Large-Scale Dataset for Real-World Aerial Navigation](https://openaccess.thecvf.com/content/ICCV2025/papers/Lee_CityNav_A_Large-Scale_Dataset_for_Real-World_Aerial_Navigation_ICCV_2025_paper.pdf#page=1) | ICCV 2025 · CCF A | 发布 32,637 条基于剑桥和伯明翰地理数据的人类示范航迹。用人类示范训练的导航策略优于用最短路径训练的策略。 |

<a id="b2"></a>
### B2. 多体具身协作

| 论文 | 发表 | 主要贡献与发现 |
| --- | --- | --- |
| [V2VNet: Vehicle-to-Vehicle Communication for Joint Perception and Prediction](https://www.ecva.net/papers/eccv_2020/papers_ECCV/html/3838_ECCV_2020_paper.php) | ECCV 2020 · 指定会议 | 压缩并共享车间感知特征，联合检测目标和预测运动。多车视角帮助识别单车视野中被遮挡或距离较远的目标。 |
| [Multi-Robot Cooperative Socially-Aware Navigation Using Multi-Agent Reinforcement Learning](https://doi.org/10.1109/ICRA57147.2024.10611322) | ICRA 2024 · 指定会议 | 用时空 Transformer 与多智能体强化学习建模机器人和行人的交互。SAMARL 在仿真协同导航中优于所比较的基线。 |
| [SimWorld-Robotics: Synthesizing Photorealistic and Dynamic Urban Environments for Multimodal Robot Navigation and Collaboration](https://papers.nips.cc/paper_files/paper/2025/hash/4a81c1aad3064fb8243b8938a49ecca0-Abstract-Conference.html) | NeurIPS 2025 · CCF A | 构建动态街景中的语言导航和双机器人搜寻会合任务。领先模型在交通干扰下的感知、推理和协作规划仍不稳定。 |
| [ColAG: A Collaborative Air-Ground Framework for Perception-Limited UGVs’ Navigation](https://doi.org/10.1109/ICRA57147.2024.10611264) | ICRA 2024 · 指定会议 | 让一架无人机给感知受限的地面机器人提供环境信息和导航指引。实机实验验证了单架无人机协助三台地面机器人的协同导航。 |
| [AirCopBench: A Benchmark for Multi-drone Collaborative Embodied Perception and Reasoning](https://doi.org/10.1609/aaai.v40i2.37126) | AAAI 2026 · CCF A | 构建多无人机协同感知与空间推理评测，考查互补视角下的目标关联与遮挡。受测的 40 个模型中，最佳模型仍落后于人类。 |

## C. 人类行为与人口仿真

<a id="c1"></a>
### C1. 个体行为与社会互动仿真

| 论文 | 发表 | 主要贡献与发现 |
| --- | --- | --- |
| [Generative Agents: Interactive Simulacra of Human Behavior](https://doi.org/10.1145/3586183.3606763) | UIST 2023 · CCF A | 给 25 个小镇智能体配置记忆、反思和规划。仅设定一名角色办聚会的意图，智能体便自主传播邀请并协调赴约。 |
| [CityReal: Human-Aligned Urban Behavior and City Dynamics Simulation with Large-Scale LLM Agents](https://aclanthology.org/2026.emnlp-industry.27/) | EMNLP 2026 · Industry Track | 用意图、习惯和行为模块生成居民日程，并以真实数据校准。在数万智能体规模下，个体行为和总体出行统计都更接近观测。 |
| [Cognitive grounding improves LLM simulation of collective human behavior](https://doi.org/10.1038/s43588-026-01080-z) | Nature Computational Science 2026 | 用人类决策规则约束 LLM 智能体。在啤酒分销实验中，约束后的模型更接近人类订单波动的幅度和时序。 |
| [Simulating Human-like Daily Activities with Desire-driven Autonomy](https://proceedings.iclr.cc/paper_files/paper/2025/hash/513cb685f67550dbd133b81a7a24249f-Abstract-Conference.html) | ICLR 2025 · CCF A | 让多维需求驱动智能体自主选择日常活动。人工评估显示，生成的活动比基线更自然、连贯和合理。 |
| [Understanding Reliability in LLM-based Human Behavior Simulation](https://aclanthology.org/2026.emnlp-main.1269/) | EMNLP 2026 · 主会 | 用 ReliMap 分别测量个人反应和人口分布的可靠性。个人预测改善时，群体分布仍可能变差，扩大样本主要降低波动。 |

<a id="c2"></a>
### C2. 人群出行与交通仿真

| 论文 | 发表 | 主要贡献与发现 |
| --- | --- | --- |
| [The scales of human mobility](https://www.nature.com/articles/s41586-020-2909-1) | Nature 2020 | 用层级模型从轨迹中识别个人活动范围。数据呈现由局部到更大区域的多层空间尺度，且尺度因人而异。 |
| [A Deep Gravity model for mobility flows generation](https://www.nature.com/articles/s41467-021-26752-4) | Nature Communications 2021 | 用道路、人口和土地利用等地理特征生成区域间出行流。在多个地区超过传统重力模型，人口稠密地区的改善尤其明显。 |
| [SeMob: Semantic Synthesis for Dynamic Urban Mobility Prediction](https://aclanthology.org/2025.emnlp-main.775/) | EMNLP 2025 · 主会 | 融合活动事件语义和时空数据预测人流。在论文构建的数据集上，较时空基线的 MAE 最多降低 13.92%，事件附近改善更明显。 |
| [The TimeGeo modeling framework for urban mobility without travel surveys](https://doi.org/10.1073/pnas.1524261113) | PNAS 2016 | 从大波士顿匿名手机记录估计活动时空规律，生成个人出行序列。模拟复现了真实数据中的多项出行时空统计。 |
| [TrajAgent: An LLM-Agent Framework for Trajectory Modeling via Large-and-Small Model Collaboration](https://proceedings.neurips.cc/paper_files/paper/2025/hash/1f170d33c836cbebde939fb49c4e7d6e-Abstract-Conference.html) | NeurIPS 2025 · CCF A | 用 LLM 自动配置专用轨迹模型。四项任务的真实数据实验中，论文报告相对各任务基线的提升为 2.38%–69.91%。 |
| [GTA: Generative Traffic Agents for Simulating Realistic Mobility Behavior](https://doi.org/10.1145/3772318.3790772) | CHI 2026 · CCF A | 用人口统计数据生成居民角色并模拟柏林交通方式选择。部分群体的方式占比接近实证数据，出行距离和方式偏好仍有系统偏差。 |
| [Collaborative Small and Large Models for Crowd Simulation With Incomplete Trajectory Data](https://doi.org/10.1109/TVCG.2025.3649986) | IEEE TVCG 2026 · CCF A 期刊 | 小模型生成行人运动，大模型纠正失败行为。实验中提高了轨迹缺失时的仿真精度，以及模型在新场景中的表现。 |

## D. 城市服务与系统决策

<a id="d1"></a>
### D1. 城市需求与服务供给建模

| 论文 | 发表 | 主要贡献与发现 |
| --- | --- | --- |
| [Towards Station-Level Demand Prediction for Effective Rebalancing in Bike-Sharing Systems](https://doi.org/10.1145/3219819.3219873) | KDD 2018 · CCF A | 联合预测各站点每小时的借还车，并估算空站和满站造成的未满足需求。预测结果可用于按服务水平设定调度阈值。 |
| [Dynamic Auto-Structuring Graph Neural Network: A Joint Learning Framework for Origin-Destination Demand Prediction](https://doi.org/10.1109/TKDE.2021.3135898) | IEEE TKDE 2023 · CCF A 期刊 | 动态学习网约车起讫点之间的需求关系，而后联合预测各区域对的订单量。在两个真实订单数据集上优于 10 个基线。 |
| [A Demand Truncation and Migration Poisson Model for Real Demand Inference in Free-Floating Bike-Sharing System](https://doi.org/10.1109/TITS.2023.3275081) | IEEE TITS 2023 · CCF B 期刊 | 将缺车时放弃借车和转往邻区的行为纳入需求模型。在现场测试数据上的拟合和预测精度均优于基本泊松模型。 |
| [GPT-EV: Generative Pre-Training for Charging Demand Prediction of Electric Vehicle](https://doi.org/10.1109/TITS.2026.3702599) | IEEE TITS 2026 · CCF B 期刊 · 在线发表 | 对充电需求做时空生成式预训练。实验显示，使用少量目标区域数据微调仍能维持较高预测准确性。 |
| [Applying Deep Learning Based Probabilistic Forecasting to Food Preparation Time for On-Demand Delivery Service](https://doi.org/10.1145/3534678.3539035) | KDD 2022 · CCF A · Applied Data Science | 利用只有时间上下界的订单学习备餐时长分布。美团离线数据和线上 A/B 实验验证了这种分布预测的实用性。 |

<a id="d2"></a>
### D2. 城市系统决策与优化

| 论文 | 发表 | 主要贡献与发现 |
| --- | --- | --- |
| [PressLight: Learning Max Pressure Control to Coordinate Traffic Signals in Arterial Network](https://doi.org/10.1145/3292500.3330949) | KDD 2019 · CCF A | 把路口上下游车流的压力差转成强化学习奖励。在干道仿真中，相比所比较的交通控制和强化学习基线缩短了行程时间。 |
| [Large-Scale Order Dispatch in On-Demand Ride-Hailing Platforms: A Learning and Planning Approach](https://doi.org/10.1145/3219819.3219824) | KDD 2018 · CCF A | 从历史订单学习司机未来所在时空位置的价值，再用实时匹配做指派。滴滴的在线部署提高了平台成交额。 |
| [Spatial planning of urban communities via deep reinforcement learning](https://www.nature.com/articles/s43588-023-00503-5) | Nature Computational Science 2023 | 用强化学习联合生成街区用地与路网。在真实街区案例中，生成方案在论文设定的服务可达性、生态和交通指标上优于人工方案。 |
| [Efficient Adaptive Matching for Real-Time City Express Delivery](https://doi.org/10.1109/TKDE.2022.3162220) | IEEE TKDE 2023 · CCF A 期刊 | 根据订单与快递员的分布自适应调整派单批次，再求解匹配。实验表明，该方法能在实时计算约束下提高配送匹配收益。 |
| [Charging-Aware Task Assignment for Urban Logistics With Electric Vehicles](https://doi.org/10.1109/TKDE.2025.3565858) | IEEE TKDE 2025 · CCF A 期刊 | 联合决定电动配送车辆的订单分配和补能时机。实验显示，显式考虑充电惩罚有助于减少续航约束造成的履约损失。 |
| [An LLM-Powered Cooperative Framework for Large-Scale Multi-Vehicle Navigation](https://doi.org/10.1145/3774904.3792418) | WWW 2026 · CCF A | 用全局交通分流协调局部车辆选路。在纽约路网仿真中，完成行程数超过最佳对照方法的四倍。 |

## 第一轮读出的边界

1. **A2 到 A3 到 B1 有三种独立证据。** Street Gaussians 在既有序列上重建动态场景，Navigation World Models 根据候选动作生成未来观测，CityWalker 在真实环境执行导航。对照这三篇可区分重建质量、动态预测和任务成功。 [Street Gaussians](https://www.ecva.net/papers/eccv_2024/papers_ECCV/html/9243_ECCV_2024_paper.php) · [Navigation World Models](https://openaccess.thecvf.com/content/CVPR2025/papers/Bar_Navigation_World_Models_CVPR_2025_paper.pdf#page=1) · [CityWalker](https://ieeexplore.ieee.org/abstract/document/11092301/)
2. **B2 可以从协作感知读到持续协作。** V2VNet 验证车间信息融合，SAMARL 与 SimWorld-Robotics 推进到行人环境的联合导航和多机器人会合。后续扩展应重点寻找异构角色、跨主体交接和长任务依赖的实证论文。 [V2VNet](https://www.ecva.net/papers/eccv_2020/papers_ECCV/html/3838_ECCV_2020_paper.php) · [SAMARL](https://doi.org/10.1109/ICRA57147.2024.10611322) · [SimWorld-Robotics](https://papers.nips.cc/paper_files/paper/2025/hash/4a81c1aad3064fb8243b8938a49ecca0-Abstract-Conference.html)
3. **C 到 D 的分界在研究目标与观测对象。** Deep Gravity 生成出行流，DTMP 从运营记录推断服务约束下的潜在需求，订单调度论文优化给定需求下的分配。后续优先补带真实数据校准的居民仿真，以及有行为机制或供给约束的 D1 论文。 [Deep Gravity](https://www.nature.com/articles/s41467-021-26752-4) · [DTMP](https://doi.org/10.1109/TITS.2023.3275081) · [DiDi 订单分配](https://doi.org/10.1145/3219819.3219824)

<a id="wave-2"></a>
## 第二轮补上的证据

1. **B2 可区分信息交接与任务接续。** AirCopBench 检验融合视角后的理解，ColAG 验证空中感知确实能帮助地面机器人行动。完整的跨主体任务接续还需要用共同的任务状态和过程记录逐步验证。 [AirCopBench](https://doi.org/10.1609/aaai.v40i2.37126) · [ColAG](https://doi.org/10.1109/ICRA57147.2024.10611264) · [Lingjing](https://arxiv.org/html/2608.08045v1#S4)
2. **C 类可以把拟人行为、个体准确与总体分布分开检查。** D2A 研究活动生成机制，ReliMap 检验个体指标与群体指标的关系，TimeGeo 和 GTA 提供基于真实出行观测的机制模型与生成式模型参照。 [D2A](https://proceedings.iclr.cc/paper_files/paper/2025/hash/513cb685f67550dbd133b81a7a24249f-Abstract-Conference.html) · [ReliMap](https://aclanthology.org/2026.emnlp-main.1269/) · [TimeGeo](https://doi.org/10.1073/pnas.1524261113) · [GTA](https://doi.org/10.1145/3772318.3790772)
3. **D 类扩到餐饮、公共充电与末端快递。** 备餐时间和充电需求是服务侧输入，快递匹配与电动物流车辆分配的产出是运营动作。可沿着预测输入和决策输出比较两类评测。 [备餐时间预测](https://doi.org/10.1145/3534678.3539035) · [GPT-EV](https://doi.org/10.1109/TITS.2026.3702599) · [城市快递匹配](https://doi.org/10.1109/TKDE.2022.3162220) · [充电约束下的车辆分配](https://doi.org/10.1109/TKDE.2025.3565858)

## 背景参照

Lingjing 是 B2 的分类与失败归因参照，其公开预印本放在背景阅读。CitySim 适合与 CityReal 对读，MATSim 可作传统活动和交通仿真的软件入口。 [Lingjing](https://arxiv.org/abs/2608.08045) · [CitySim · EMNLP 2025 Industry Track](https://aclanthology.org/2025.emnlp-industry.15/) · [MATSim](https://matsim.org/)
