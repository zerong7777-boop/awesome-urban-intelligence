# Urban Intelligence: From World Modeling to Agentic Simulation and Embodied Systems

这是一份面向自学的城市智能文献地图。主线是**如何表示城市、如何推演城市、谁在城市中行动，以及怎样验证行动结果**。截至 2026-12-09，两轮收录 51 篇代表作，覆盖四个一级类和九个二级方向。

- [四类九方向](#taxonomy)
- [文献目录与收录标准](papers.md)
- [第二轮新增证据](papers.md#wave-2)
- [相关分类仓库](#related-lists)
- [评测与条目规则](#evaluation)
- [第一轮阅读顺序](#reading)

<a id="taxonomy"></a>
## 四类九方向

| 一级类 | 二级方向 | 核心研究问题 |
| --- | --- | --- |
| **A. 城市环境与空间智能** | [A1 城市空间表示、感知与推理](papers.md#a1) | 如何根据城市数据理解位置、实体和空间关系？ |
| | [A2 城市场景重建与生成](papers.md#a2) | 如何从观测重建场景，或生成可用于渲染与仿真的城市资产？ |
| | [A3 动态世界模型与交互仿真](papers.md#a3) | 环境如何演化和响应动作，能否向智能体提供后续观测？ |
| **B. 城市具身智能** | [B1 单体具身自主](papers.md#b1) | 单个智能体如何感知、导航、规划和执行？ |
| | [B2 多体具身协作](papers.md#b2) | 多个具身智能体如何共享信息、分工、交接并完成任务？ |
| **C. 人类行为与人口仿真** | [C1 个体行为与社会互动仿真](papers.md#c1) | 居民如何形成日程、作出决策，以及个体互动怎样产生群体行为？ |
| | [C2 人群出行与交通仿真](papers.md#c2) | 居民怎样出行，个体行为如何形成可验证的流量或拥堵？ |
| **D. 城市服务与系统决策** | [D1 城市需求与服务供给建模](papers.md#d1) | 服务需求如何生成和观测，供给约束怎样改变选择与需求？ |
| | [D2 城市系统决策与优化](papers.md#d2) | 给定需求、资源和约束，如何规划、配置和调度？ |

主归类以论文主要验证的研究问题为准。例如同样涉及交通，动作条件街景推演归 A3，居民出行流生成归 C2，红绿灯控制归 D2。Lingjing 围绕物理任务协作和归因，主归 B2，并关联 A3 的共享环境。

会议优先 CCF A，以及 ECCV、EMNLP、ICRA。期刊收录 CCF A、B 和直接相关的高水平期刊。两轮合计收录 AAAI 1 篇、ACM MM 0 篇。正式发表、官方录用、会议轨道与背景阅读的来源见 [文献表](papers.md)。CCF 会刊分级采用 [2026 年第七版](https://www.ccf.org.cn/Academic_Evaluation/By_category/2026-03-31/870181.shtml)。

<a id="related-lists"></a>
## 相关分类仓库

本轮检索中，覆盖面最接近的是清华 FIB Lab 的 **World-Model**，其综述专设 Urban Intelligence 一节。港科大（广州）的两个清单分别适合查城市基础模型和城市 LLM 智能体。另有清单从城市科学、群体仿真或通用仿真器能力切入。

| 分类资源 | 原有组织方式 | 适合查什么 |
| --- | --- | --- |
| [World-Model](https://github.com/tsinghua-fib-lab/World-Model#53-urban-intelligence) · [综述 §5.3](https://arxiv.org/html/2411.14499v4#S5.SS3) | 整体按隐式世界表示和未来推演展开。城市章节按自动驾驶、自动物流和城市分析展开 | 把城市感知、导航、世界模型和具身环境放到同一张技术地图上 |
| [Awesome Urban Foundation Models](https://github.com/usail-hkust/Awesome-Urban-Foundation-Models) · [综述 §4](https://arxiv.org/html/2402.01749#S4) | 按语言、视觉、时序、轨迹、地理矢量和多模态分类，再看预训练与适配 | 城市基础模型、数据类型、任务和 benchmark |
| [Awesome Urban LLM Agents](https://github.com/usail-hkust/Awesome-Urban-LLM-Agents) · [综述 §3–4](https://arxiv.org/html/2507.00914#S3) | 一条按感知、记忆、推理、执行和学习组织，另一条按规划、交通、环境、公共安全和城市社会组织 | 城市智能体的工作流，以及规划和交通决策等用途 |
| [Awesome Urban Systems Modeling](https://github.com/Shize-Yang/awesome-urban-systems-modeling) | 土地利用与交通、元胞自动机、ABM 与微观模拟、系统动力学、数字孪生等模型家族 | 城市科学传统，以及理解 LLM 仿真之前的基线 |
| [Awesome LLM-Powered Agent City Simulation](https://github.com/Nicolas99-9/awesome-llm-powered-agent-city-simulation) | 聚焦生成式智能体驱动的城市与社会仿真 | 快速补齐人口活动、出行与社会仿真的专门文献 |
| [Awesome Social World Models](https://github.com/avclabjlu/Awesome-Social-World-Models) | 以心智理论和社会协作组织文献，另收录城市具身环境 | 研究社会智能、协作行为与具身环境的交叉工作 |
| [World Model Simulators](https://github.com/AtongWang/world-model-simulators) · [OpenEnvision World Modeling](https://github.com/OpenEnvision/Awesome-World-Modeling) | 前者用传统仿真器能力组织生成式世界模型，后者提供通用世界模型分类和阅读指南 | 区分场景构建、物理、交互、可控性和评测证据 |

主目录按论文验证的研究问题组织。交通、物流、巡检和规划可以跨章节对照。目录与阅读索引的组织方式沿用同系列的两份文献地图。 [频域医学影像](https://github.com/zerong7777-boop/awesome-frequency-domain-medical-imaging) · [fMRI 编码与解码](https://github.com/zerong7777-boop/awesome-fmri-encoding-decoding)

<a id="evaluation"></a>
## 评测与条目规则

论文的主归类由其主要产出和实验支持的主张决定。每篇保留一个主条目，应用标签可以跨类。优先收录明确连接城市空间、人口或基础设施的工作，以及用于解释城市实验的代表性基础方法。

| 记录字段 | 可比较的问题 |
| --- | --- |
| 场景与尺度 | 真实重建、程序化生成或混合来源？街道、街区、全城或跨城？ |
| 状态与演化 | 地图、文本、轨迹、视频、3D 几何或模拟器状态？提供静态描述、视点改变、动态预测，还是动作驱动的交互闭环？ |
| 主体与接口 | 居民、工具型决策智能体、车辆、无人机或机器人？动作作用于数据工具、模拟世界、还是实机？ |
| 评测证据 | 离线识别、场景质量、群体统计拟合、仿真任务成功、失败回放或实地结果？ |
| 资源 | 原论文、代码、数据、资产和复现说明分别在哪里？ |

环境与空间智能方向比较空间理解、几何质量、时间一致性或动作响应。具身方向比较闭环成功、资源成本和失败归因。人口仿真比较真实数据校准与个体及群体统计。服务和决策方向比较需求估计误差、政策约束与运营效果。 [首轮文献的证据对照](papers.md#第一轮读出的边界)

<a id="reading"></a>
## 第一轮阅读顺序

1. **认识城市计算的来源。** 读城市计算综述，再看 CityGPT 怎样把城市知识变成可验证的模型能力。 [Urban Computing](https://doi.org/10.1145/2629592) · [CityGPT](https://doi.org/10.1145/3711896.3736878)
2. **从场景走到动态推演。** 对读 Street Gaussians 与 Navigation World Models，比较动态重建和动作条件预测的评测。 [Street Gaussians](https://www.ecva.net/papers/eccv_2024/papers_ECCV/html/9243_ECCV_2024_paper.php) · [Navigation World Models](https://openaccess.thecvf.com/content/CVPR2025/papers/Bar_Navigation_World_Models_CVPR_2025_paper.pdf#page=1)
3. **从单体导航走到协作。** 先看 CityWalker 的实机执行，再看 SimWorld-Robotics 的多体任务。以 Lingjing 的表 1、表 2 和失败回放补一个更完整的系统案例。 [CityWalker](https://ieeexplore.ieee.org/abstract/document/11092301/) · [SimWorld-Robotics](https://papers.nips.cc/paper_files/paper/2025/hash/4a81c1aad3064fb8243b8938a49ecca0-Abstract-Conference.html) · [Lingjing](https://arxiv.org/html/2608.08045v1)
4. **从模拟行为走到服务决策。** 比较 CityReal 的行为校准、DTMP 的潜在需求估计和实际订单分配问题。 [CityReal](https://aclanthology.org/2026.emnlp-industry.27/) · [DTMP](https://doi.org/10.1109/TITS.2023.3275081) · [DiDi 订单分配](https://doi.org/10.1145/3219819.3219824)
