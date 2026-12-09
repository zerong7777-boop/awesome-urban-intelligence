# Urban Intelligence 文献调研

截至 2026-12-09，收录 51 篇正式发表或由会议主办方确认录用的代表作，覆盖四类九个方向。第一轮收录 30 篇，第二轮新增 21 篇，新增项在表中标记为「第二轮」。两轮均为学习选读，取样以能解释各方向的不同任务、方法和证据为准。

## 收录标准

- **会议**优先 CCF A，以及指定的 ECCV、EMNLP、ICRA。两轮合计收录 AAAI 1 篇、ACM MM 0 篇。会议名与分级均按 CCF 2026 年第七版标注，早年发表的论文也采用这版目录。EMNLP Industry Track 和 KDD Applied Data Science 按实际轨道标注。 [CCF 正式发布](https://www.ccf.org.cn/Academic_Evaluation/By_category/2026-03-31/870181.shtml) · [第七版官方目录 PDF](https://www.ccf.org.cn/ccf/contentcore/resource/download?ID=112CF3BF7E1140ACEB271ADAED12A67ADFABB8FF099E40C2759502A85C8A281F)
- **期刊**收录 CCF A、B，以及直接相关的 Nature、Nature Communications、Nature Machine Intelligence、Nature Computational Science 和 PNAS 论文。IEEE 期刊有正式卷期的按卷期年份记录，仅在线发表的按在线年份标注。
- **证据**以会议录、官方录用目录、出版方页面或正式 DOI 为准。每篇记录研究产出与评测证据的范围。条目按最主要的实验问题归入一个方向。

| 一级类 | 二级方向 | 条目 |
| --- | --- | ---: |
| 城市环境与空间智能 | [A1 空间表示、感知与推理](#a1) · [A2 场景重建与生成](#a2) · [A3 动态世界模型与交互仿真](#a3) | 18 |
| 城市具身智能 | [B1 单体具身自主](#b1) · [B2 多体具身协作](#b2) | 10 |
| 人类行为与人口仿真 | [C1 个体行为与社会互动仿真](#c1) · [C2 人群出行与交通仿真](#c2) | 12 |
| 城市服务与系统决策 | [D1 需求与服务供给建模](#d1) · [D2 系统决策与优化](#d2) | 11 |

## A. 城市环境与空间智能

<a id="a1"></a>
### A1. 城市空间表示、感知与推理

| 论文 | 发表 | 主张、证据与归类 |
| --- | --- | --- |
| [CityGPT: Empowering Urban Spatial Cognition of Large Language Models](https://doi.org/10.1145/3711896.3736878) | KDD 2025 · CCF A | 将地理知识转成训练指令，评测 LLM 对城市空间和地理关系的理解。从地图数据到空间推理的入口。 |
| [UrbanLLaVA: A Multi-modal Large Language Model for Urban Intelligence](https://openaccess.thecvf.com/content/ICCV2025/papers/Feng_UrbanLLaVA_A_Multi-modal_Large_Language_Model_for_Urban_Intelligence_ICCV_2025_paper.pdf#page=1) | ICCV 2025 · CCF A | 融合街景、遥感等城市模态，通过多任务基准评估空间推理和城市知识。 |
| [Deep learning-based robust positioning for all-weather autonomous driving](https://www.nature.com/articles/s42256-022-00520-5) | Nature Machine Intelligence 2022 | 重点验证复杂天气条件下的定位稳健性。属于空间定位，关联 B1 的自主驾驶。 |
| [CityEQA: A Hierarchical LLM Agent on Embodied Question Answering Benchmark in City Space](https://aclanthology.org/2025.emnlp-main.630/) | EMNLP 2025 · 主会 | 通过主动探索 3D 城市场景回答问题，主要证据为城市问答与空间理解，同时关联 B1 的探索策略。 |
| [ReFound: Crafting a Foundation Model for Urban Region Understanding upon Language and Visual Foundations](https://doi.org/10.1145/3637528.3671992) | KDD 2024 · CCF A | **第二轮。** 从视觉和语言信息学习城市区域表示，以多项区域理解任务检验通用性。 |
| [UrbanVideo-Bench: Benchmarking Vision-Language Models on Embodied Intelligence with Video Data in Urban Spaces](https://aclanthology.org/2025.acl-long.1558/) | ACL 2025 · CCF A | **第二轮。** 用城市第一视角视频评估记忆、感知、推理和导航判断。观测来自预先采集的视频，证据主要是离线空间理解。 |

<a id="a2"></a>
### A2. 城市场景重建与生成

| 论文 | 发表 | 主张、证据与归类 |
| --- | --- | --- |
| [CityDreamer: Compositional Generative Model of Unbounded 3D Cities](https://openaccess.thecvf.com/content/CVPR2024/papers/Xie_CityDreamer_Compositional_Generative_Model_of_Unbounded_3D_Cities_CVPR_2024_paper.pdf#page=1) | CVPR 2024 · CCF A | 将建筑实例和背景分别生成并组合，关注大范围城市场景的视觉质量及三维一致性。 |
| [CityGaussian: Real-time High-quality Large-Scale Scene Rendering with Gaussians](https://www.ecva.net/papers/eccv_2024/papers_ECCV/papers/02472.pdf#page=1) | ECCV 2024 · 指定会议 | 对大规模场景做分块训练与细节层次调度，以新视角渲染质量和效率评价场景表示。 |
| [Street Gaussians: Modeling Dynamic Urban Scenes with Gaussian Splatting](https://www.ecva.net/papers/eccv_2024/papers_ECCV/html/9243_ECCV_2024_paper.php) | ECCV 2024 · 指定会议 | 从采集序列重建动态前景与静态背景。适合辨析动态重建与根据新动作推演未来之间的评测差异。 |
| [WildCity: A Real-World Dataset for City-Scale Rendering and Beyond](https://eccv.ecva.net/Conferences/2026/AcceptedPapers) | ECCV 2026 · 官方录用目录 | 用城市尺度的真实采集数据连接大场景重建、仿真与空间智能评测。标题采用会议目录，技术内容可参阅[论文版本](https://arxiv.org/abs/2607.06838)。 |
| [Block-NeRF: Scalable Large Scene Neural View Synthesis](https://openaccess.thecvf.com/content/CVPR2022/papers/Tancik_Block-NeRF_Scalable_Large_Scene_Neural_View_Synthesis_CVPR_2022_paper.pdf#page=1) | CVPR 2022 · CCF A | **第二轮。** 将旧金山的大规模街景拆成可独立学习和更新的 NeRF 块，验证城市场景的新视角渲染。可与后续高斯表示对照。 |
| [MatrixCity: A Large-scale City Dataset for City-scale Neural Rendering and Beyond](https://openaccess.thecvf.com/content/ICCV2023/papers/Li_MatrixCity_A_Large-scale_City_Dataset_for_City-scale_Neural_Rendering_and_ICCV_2023_paper.pdf#page=1) | ICCV 2023 · CCF A | **第二轮。** 通过合成城市提供航拍和街景等观测及精确标注，为城市尺度重建和新视角合成建立受控评测。 |

<a id="a3"></a>
### A3. 动态世界模型与交互仿真

| 论文 | 发表 | 主张、证据与归类 |
| --- | --- | --- |
| [OccWorld: Learning a 3D Occupancy World Model for Autonomous Driving](https://www.ecva.net/papers/eccv_2024/papers_ECCV/papers/02024.pdf#page=1) | ECCV 2024 · 指定会议 | 在三维占据空间预测场景演化和自车运动，产出结构化未来状态，便于对照视觉世界模型。 |
| [Vista: A Generalizable Driving World Model with High Fidelity and Versatile Controllability](https://papers.nips.cc/paper_files/paper/2024/hash/a6a066fb44f2fe0d36cf740c873b8890-Abstract-Conference.html) | NeurIPS 2024 · CCF A | 用驾驶条件控制未来视频，重点检验视觉保真、可控性和跨场景泛化。 |
| [Navigation World Models](https://openaccess.thecvf.com/content/CVPR2025/papers/Bar_Navigation_World_Models_CVPR_2025_paper.pdf#page=1) | CVPR 2025 · CCF A | 根据历史视觉观测和导航动作预测未来视觉，并用预测辅助规划。关注动作条件预测与下游导航各自的证据。 |
| [MetaUrban: An Embodied AI Simulation Platform for Urban Micromobility](https://proceedings.iclr.cc/paper_files/paper/2025/hash/ad63cdaffe7c95c5f9c12276cdd893f9-Abstract-Conference.html) | ICLR 2025 · CCF A | 程序化生成城市街区与动态交通参与者，并用环境中的导航任务评估策略。主贡献是可运行仿真环境，关联 B1 的策略验证。 |
| [Driving into the Future: Multiview Visual Forecasting and Planning with World Model for Autonomous Driving](https://openaccess.thecvf.com/content/CVPR2024/papers/Wang_Driving_into_the_Future_Multiview_Visual_Forecasting_and_Planning_with_CVPR_2024_paper.pdf#page=1) | CVPR 2024 · CCF A | **第二轮。** 给定候选驾驶动作预测多视角未来画面，并用预测辅助轨迹规划。可分别比较生成一致性和规划指标。 |
| [SimWorld: An Open-ended Simulator for Agents in Physical and Social Worlds](https://papers.nips.cc/paper_files/paper/2025/hash/f1eff44d59d9c66cc6e359d36d80b0b9-Abstract-Conference.html) | NeurIPS 2025 · CCF A | **第二轮。** 提供程序化街区、物理与社会动态、开放动作和多模态反馈。主要贡献是可交互的环境与接口，关联 B2 的协作任务。 |

## B. 城市具身智能

<a id="b1"></a>
### B1. 单体具身自主

| 论文 | 发表 | 主张、证据与归类 |
| --- | --- | --- |
| [CityWalker: Learning Embodied Urban Navigation from Web-Scale Videos](https://ieeexplore.ieee.org/abstract/document/11092301/) | CVPR 2025 · CCF A | 从城市步行视频学习局部导航策略，包含实地机器人测试，适合对照训练数据覆盖与真实执行证据。 |
| [CityNavAgent: Aerial Vision-and-Language Navigation with Hierarchical Semantic Planning and Global Memory](https://aclanthology.org/2025.acl-long.1511/) | ACL 2025 · CCF A | 将空中语言导航拆成语义子目标，用拓扑记忆保存已访问轨迹。在连续城市仿真场景里验证导航。 |
| [360CityArena: A Realistic Virtual Urban Navigation Benchmark for Embodied Agents](https://360mm-team.github.io/360CityArena/) | ECCV 2026 · [官方录用目录](https://eccv.ecva.net/Conferences/2026/AcceptedPapers) | 用东京秋叶原的全景视频构造可移动的视点图，评估定位、路径和空间推理。行动范围受采集视点约束，适合与实机测试对照。 |
| [Group Surfing: A Pedestrian-Based Approach to Sidewalk Robot Navigation](https://doi.org/10.1109/ICRA.2019.8793608) | ICRA 2019 · 指定会议 | **第二轮。** 根据同向行人的运动组织人行道导航，为街道机器人与行人互动提供规则驱动的历史基线。 |
| [CityNav: A Large-Scale Dataset for Real-World Aerial Navigation](https://openaccess.thecvf.com/content/ICCV2025/papers/Lee_CityNav_A_Large-Scale_Dataset_for_Real-World_Aerial_Navigation_ICCV_2025_paper.pdf#page=1) | ICCV 2025 · CCF A | **第二轮。** 在由真实城市数据构建的环境中采集语言导航指令和轨迹，形成空中视觉语言导航数据与评测。数据的城市来源和无人机实飞是不同层面的证据。 |

<a id="b2"></a>
### B2. 多体具身协作

| 论文 | 发表 | 主张、证据与归类 |
| --- | --- | --- |
| [V2VNet: Vehicle-to-Vehicle Communication for Joint Perception and Prediction](https://www.ecva.net/papers/eccv_2020/papers_ECCV/html/3838_ECCV_2020_paper.php) | ECCV 2020 · 指定会议 | 通过车间通信融合特征，评测联合感知与轨迹预测。它是协作感知基线，指标衡量感知与预测环节。 |
| [Multi-Robot Cooperative Socially-Aware Navigation Using Multi-Agent Reinforcement Learning](https://doi.org/10.1109/ICRA57147.2024.10611322) | ICRA 2024 · 指定会议 | 在有行人的共享空间模拟多机器人受限通信和避碰，用 SAMARL 验证集体导航策略。适合了解具身协作中的运动约束。 |
| [SimWorld-Robotics: Synthesizing Photorealistic and Dynamic Urban Environments for Multimodal Robot Navigation and Collaboration](https://papers.nips.cc/paper_files/paper/2025/hash/4a81c1aad3064fb8243b8938a49ecca0-Abstract-Conference.html) | NeurIPS 2025 · CCF A | 在动态城市环境中研究多机器人导航和会合，评测多模态观察下的任务完成情况，关联 A3 的环境生成。 |
| [ColAG: A Collaborative Air-Ground Framework for Perception-Limited UGVs’ Navigation](https://doi.org/10.1109/ICRA57147.2024.10611264) | ICRA 2024 · 指定会议 | **第二轮。** 一个具备感知能力的无人机帮助多台感知受限的地面机器人导航。以真实机器人验证空地分工和信息交接，适合研究传感与执行角色不同的系统。 |
| [AirCopBench: A Benchmark for Multi-drone Collaborative Embodied Perception and Reasoning](https://doi.org/10.1609/aaai.v40i2.37126) | AAAI 2026 · CCF A | **第二轮。** 评测多无人机利用互补视角完成协同感知与空间推理。选择这篇 AAAI 工作以补空中多机协同评测，证据覆盖感知与推理环节。 |

## C. 人类行为与人口仿真

<a id="c1"></a>
### C1. 个体行为与社会互动仿真

| 论文 | 发表 | 主张、证据与归类 |
| --- | --- | --- |
| [Generative Agents: Interactive Simulacra of Human Behavior](https://doi.org/10.1145/3586183.3606763) | UIST 2023 · CCF A | 从记忆、反思与规划出发，用虚拟社区观察日常活动及社会互动。验证主要围绕模拟行为的可信度。 |
| [CityReal: Human-Aligned Urban Behavior and City Dynamics Simulation with Large-Scale LLM Agents](https://aclanthology.org/2026.emnlp-industry.27/) | EMNLP 2026 · Industry Track | 用意图、习惯和行为模块生成城市居民日程，以真实观测做微观和宏观层面对照。因城市人群实证联系紧密，纳入首轮并标明轨道。 |
| [Cognitive grounding improves LLM simulation of collective human behavior](https://doi.org/10.1038/s43588-026-01080-z) | Nature Computational Science 2026 | 用供应链行为实验检验 LLM 在认知行为规则约束下能否复现群体反馈，以独立人类数据做额外检验。作为 C1 的校准方法参照，应用场景是供应链实验。 |
| [Simulating Human-like Daily Activities with Desire-driven Autonomy](https://proceedings.iclr.cc/paper_files/paper/2025/hash/513cb685f67550dbd133b81a7a24249f-Abstract-Conference.html) | ICLR 2025 · CCF A | **第二轮。** 在文本仿真器中用多维需求驱动智能体自主提出和选择活动，比较日常行为的连贯性、变化和适应性。 |
| [Understanding Reliability in LLM-based Human Behavior Simulation](https://aclanthology.org/2026.emnlp-main.1269/) | EMNLP 2026 · 主会 | **第二轮。** ReliMap 分别检验个体级与人口级模拟可靠性。论文在四类任务中发现，两级指标可朝不同方向变化，可用于设计城市人群仿真的校准和检验。 |

<a id="c2"></a>
### C2. 人群出行与交通仿真

| 论文 | 发表 | 主张、证据与归类 |
| --- | --- | --- |
| [The scales of human mobility](https://www.nature.com/articles/s41586-020-2909-1) | Nature 2020 | 从真实轨迹中抽取个人出行的多层空间尺度。适合为出行仿真选择可检验的经验规律。 |
| [A Deep Gravity model for mobility flows generation](https://www.nature.com/articles/s41467-021-26752-4) | Nature Communications 2021 | 用地理特征和深度模型生成区域间出行流，检验群体流量与跨地区泛化，属于聚合流量生成。 |
| [SeMob: Semantic Synthesis for Dynamic Urban Mobility Prediction](https://aclanthology.org/2025.emnlp-main.775/) | EMNLP 2025 · 主会 | 融合活动事件语义与时空数据预测城市人口流动，评测事件附近的预测误差。作为外生事件影响出行的预测参照。 |
| [The TimeGeo modeling framework for urban mobility without travel surveys](https://doi.org/10.1073/pnas.1524261113) | PNAS 2016 | **第二轮。** 用大波士顿匿名手机记录推断停留和活动，再以行为机制生成个人出行序列。作为生成式智能体之前的出行仿真基线。 |
| [TrajAgent: An LLM-Agent Framework for Trajectory Modeling via Large-and-Small Model Collaboration](https://proceedings.neurips.cc/paper_files/paper/2025/hash/1f170d33c836cbebde939fb49c4e7d6e-Abstract-Conference.html) | NeurIPS 2025 · CCF A | **第二轮。** 用 LLM 编排和优化专用模型，在真实轨迹数据上检验多类轨迹任务。智能体负责建模工作流，主要验证目标是轨迹建模表现。 |
| [GTA: Generative Traffic Agents for Simulating Realistic Mobility Behavior](https://doi.org/10.1145/3772318.3790772) | CHI 2026 · CCF A | **第二轮。** 用人口统计条件和柏林出行情景模拟交通方式选择。对照实证数据时，部分分组方式占比得到复现，出行距离和方式偏好仍有系统偏差。 |
| [Collaborative Small and Large Models for Crowd Simulation With Incomplete Trajectory Data](https://doi.org/10.1109/TVCG.2025.3649986) | IEEE TVCG 2026 · CCF A 期刊 | **第二轮。** 结合大小模型，从不完整轨迹生成行人群体运动。补足共享单车、网约车和道路交通之外的行人流建模。 |

## D. 城市服务与系统决策

<a id="d1"></a>
### D1. 城市需求与服务供给建模

| 论文 | 发表 | 主张、证据与归类 |
| --- | --- | --- |
| [Towards Station-Level Demand Prediction for Effective Rebalancing in Bike-Sharing Systems](https://doi.org/10.1145/3219819.3219873) | KDD 2018 · CCF A | 估计共享单车站点级借还需求，为调度提供输入。主要学习对象是需求本身。 |
| [Dynamic Auto-Structuring Graph Neural Network: A Joint Learning Framework for Origin-Destination Demand Prediction](https://doi.org/10.1109/TKDE.2021.3135898) | IEEE TKDE 2023 · CCF A 期刊 | 学习网约车起讫点的需求依赖，在历史订单上检验 OD 需求预测。联系 C2 的地方是共享 OD 表示，评测对象是服务订单。 |
| [A Demand Truncation and Migration Poisson Model for Real Demand Inference in Free-Floating Bike-Sharing System](https://doi.org/10.1109/TITS.2023.3275081) | IEEE TITS 2023 · CCF B 期刊 | 对无车可用和用户转移引起的需求截尾建模。说明服务供给会改变能被观测到的需求。 |
| [GPT-EV: Generative Pre-Training for Charging Demand Prediction of Electric Vehicle](https://doi.org/10.1109/TITS.2026.3702599) | IEEE TITS 2026 · CCF B 期刊 · 在线发表 | **第二轮。** 用时空编码和生成式预训练预测 EV 充电需求，检验少量目标数据下的迁移。补充充电基础设施的需求侧建模。 |
| [Applying Deep Learning Based Probabilistic Forecasting to Food Preparation Time for On-Demand Delivery Service](https://doi.org/10.1145/3534678.3539035) | KDD 2022 · CCF A · Applied Data Science | **第二轮。** 预测餐饮配送中的备餐用时分布，为履约调度提供供给侧的时间信息。评测对象是备餐时间，关联 D2 的配送派单。 |

<a id="d2"></a>
### D2. 城市系统决策与优化

| 论文 | 发表 | 主张、证据与归类 |
| --- | --- | --- |
| [PressLight: Learning Max Pressure Control to Coordinate Traffic Signals in Arterial Network](https://doi.org/10.1145/3292500.3330949) | KDD 2019 · CCF A | 将最大压力控制思想引入强化学习信号控制，按路网运营指标比较信号策略。 |
| [Large-Scale Order Dispatch in On-Demand Ride-Hailing Platforms: A Learning and Planning Approach](https://doi.org/10.1145/3219819.3219824) | KDD 2018 · CCF A | 从历史状态学习长期价值，再求解实时订单与司机匹配，验证目标是平台调度结果。 |
| [Spatial planning of urban communities via deep reinforcement learning](https://www.nature.com/articles/s43588-023-00503-5) | Nature Computational Science 2023 | 将街区用地和路网规划建模为序列决策，以可达性、生态与交通指标评估空间方案。 |
| [Efficient Adaptive Matching for Real-Time City Express Delivery](https://doi.org/10.1109/TKDE.2022.3162220) | IEEE TKDE 2023 · CCF A 期刊 | **第二轮。** 根据实时包裹任务与快递员的位置，自适应选择批次窗口和人单匹配。补充网约车以外的城市末端配送决策。 |
| [Charging-Aware Task Assignment for Urban Logistics With Electric Vehicles](https://doi.org/10.1109/TKDE.2025.3565858) | IEEE TKDE 2025 · CCF A 期刊 | **第二轮。** 将配送任务分配与车辆补能决策联合建模，用履约和平台收益评价有续航约束的城市物流决策。 |
| [An LLM-Powered Cooperative Framework for Large-Scale Multi-Vehicle Navigation](https://doi.org/10.1145/3774904.3792418) | WWW 2026 · CCF A | **第二轮。** 以全局交通分流协调局部车辆选路，在仿真路网检验拥堵与通行效率。主要问题是系统级交通调度，关联 B2 的分层协作。 |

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
