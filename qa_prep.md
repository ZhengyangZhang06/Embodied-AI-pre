# Q&A 备考指南：可能被问到的问题与应答策略

**对应论文：** *A Closed-Loop Multi-Agent Framework for Robust Multi-Robot Manipulation* (RSS 2026, arXiv:2607.06990)  
**对应材料：** `slides.pdf`（15 页） / `script.md`（5 人英文汇报讲稿）

---

## 一、Q&A 现场分工与应答总原则

### 1. 5 人快速认领表（避免冷场或抢答）

| 汇报人 | 主责板块 | 优先认领的问题类型 |
| :--- | :--- | :--- |
| **P1** | 动机与整体架构（Slides 1–3） | 创新性/是否“工程拼接”、为何拆成 3 个 Agent、整体延迟/实时性、是否真“免训练” |
| **P2** | Planning Agent 与 DAG（Slides 4–5） | 文本工作区观测来源、DAG 合法性/死锁、跨工作区交接防碰、异构速度差异与可扩展性 |
| **P3** | Manipulation Agent 与感知工具（Slides 6–8） | Grid Visual Prompting 与 60.4% 误差瓶颈、6-DoF 抓取位姿、旋转投影歧义、11 个基元边界、双层记忆、相机标定与导航 |
| **P4** | Verification Agent 与闭环恢复（Slides 9–10） | 离散视觉验证的遮挡/细微误差、三类场景路由与防死循环、单步验证开销、过程防碰 vs 步间验证 |
| **P5** | 实验、消融与误差分析（Slides 11–15） | 基线公平性（50 demos / 扰动）、ReKep 0/20 原因、Table IV 指标落差、Fig. 4 热力图 `x/y` 读法、无多机基线原因、后续改进 |

### 2. 万能应答三步法（遇到难题稳住阵脚）
1. **先定性/接住问题**：*"That's a very sharp question..."*（说明你听懂了核心痛点，不回避）。
2. **用论文设计与数据回应**：优先引用 **PPT 里的具体数字与图表**（如 Table II/III/IV、Fig. 4 热力图、Fig. 5 的 60.4%）。
3. **诚实划定边界 + 给延伸思路**：遇到论文未公开的细节（如具体 API 延迟秒数、重试上限阈值），**不要现场编数字**，直接说论文未披露该具体超参，再从系统设计层面给出合理解释与改进方向。

---

## 二、分模块高频问题详解

> 标记说明：🔥 **高频必考** ｜ ⚡ **犀利追问（教授/审稿人视角）** ｜ 💡 **开放拔高**

---

### 模块 A：整体定位、动机与系统架构（主责：P1）

#### Q1.1 🔥⚡ 这篇工作和已有单机器人 VLM 方法（如 ReKep）或多机器人 LLM 规划有什么本质区别？它是不是只是把现有组件（LLM + SAM + 抓放基元）拼在一起？
- **提问意图**：考察论文的 **Novelty（创新性）**，质疑是否偏“系统集成”。
- **回答要点**：
  1. **不是简单拼接，而是针对“高层语义规划与底层物理执行断层”的系统性闭环架构**：
     - 现有单机器人方法（如 ReKep、OpenVLA-OFT、$\pi_0$）可以做细粒度操作，但缺乏**跨工作区、异构多机**的并行调度与协作机制；
     - 现有多机器人 LLM 规划器只做高层符号规划，把底层操作当成理想化、确定性的黑盒（open-loop），真实世界一旦抓滑或受扰动就全盘崩溃。
  2. **核心设计贡献体现在三处协同**：
     - **抽象边界清晰**：Planning Agent 完全几何无关（不碰 6-DoF 坐标），只管 DAG 拓扑与并行分配；
     - **自适应工具接地**：Manipulation Agent 按上下文动态调用视觉感知工具并做**步间重感知（step-wise re-perception）**；
     - **分层闭环恢复**：Verification Agent 区分局部执行错误与全局可行性错误，分别路由到局部重做或全局重规划（将扰动成功率从 $\pi_0$ 的 20% 提升至 63%）。
- **英文快答参考**：
  > "Rather than simple engineering integration, the key contribution is bridging symbolic multi-robot planning and noisy physical execution through a clean hierarchical closed loop. Single-robot methods lack cross-workspace heterogeneous coordination, while prior multi-robot LLM planners assume idealized open-loop primitives. Here, geometry-agnostic DAG scheduling, step-wise tool-augmented grounding, and hierarchical recovery (local retry vs. global re-planning) work together—boosting disturbance success rate from 20% ($\pi_0$) to 63%."

---

#### Q1.2 🔥 为什么要拆成 3 个独立 Agent，而不是用一个统一的多模态大模型（或端到端 VLA）来同时完成规划、感知控制和反思？
- **提问意图**：考察模块化多 Agent 架构的必要性。
- **回答要点**：
  1. **避免上下文爆炸与注意力干扰**：让单个模型同时维护全局多工作区拓扑、像素级关键点选择、机械臂状态历史和动作前后对比，极易产生幻觉和指令遗忘。
  2. **支持分布式并行扩展**：Planning Agent 全局只有一个，而每个机器人都有自己独立的 Manipulation + Verification 对，天然支持不同工作区并发执行。
  3. **低耦合、可替换**：高层语义规划和底层视觉/控制解耦，未来换更强的 3D-VLM 或把某个基元换成学习策略，无需重训整个系统。
- **英文快答参考**：
  > "Decoupling into three specialized agents prevents context overload and allows modular scaling. A single global Planning Agent stays geometry-agnostic and manages the DAG, while each robot runs its own Manipulation–Verification pair in parallel. It also keeps the framework plug-and-play—we can upgrade perception or low-level primitives without retraining the whole stack."

---

#### Q1.3 🔥⚡ 每一步都要调多次 VLM（检测、网格选点、旋转、前后验证），整个系统的推理延迟（Latency）会不会很高？能不能做高速动态任务？
- **提问意图**：直击 LLM/VLM 机器人系统的最大软肋——运行速度。
- **回答要点**：
  1. **先坦诚承认**：是的，VLM 推理延迟确实高于端到端高频控制策略（我们在 Slide 14 也把 Latency 列为三大未来方向之一），因此当前不适合毫秒级动态任务（如接抛物体）。
  2. **说明适用场景与减负设计**：
     - 本框架面向的是**准静态、长时序、跨工作区的多机器人协作任务**（摆盘、收纳、倒水、转运），在这类任务中，语义泛化与容错恢复比高频响应更关键；
     - 框架引入了 **Long-Term Experience Pool** 复用高频重复子任务的已验证参数模板，减少冗余 VLM 调用；同时不同工作区的机器人按 DAG **并行执行**，缩短整体任务耗时。
  3. **未来加速方向**：部署本地量化轻量 VLM、减少非关键步骤的验证频次，或将底层动作换成反应式学习策略。
- **英文快答参考**：
  > "That's a fair point and a known trade-off we highlighted on Slide 14. Calling VLMs per sub-operation introduces noticeable latency, so this framework targets quasi-static, long-horizon tasks rather than high-frequency dynamic control. To mitigate overhead, the Long-Term Experience Pool reuses validated templates to cut redundant VLM calls, and DAG parallelism overlaps execution across robots. Future work can further speed it up with smaller local VLMs."

---

#### Q1.4 你们反复强调“Training-Free（免训练）”，但里面用了 Qwen3-VL-Plus 和 SAM，它们难道不是训练出来的吗？
- **提问意图**：澄清概念严谨性。
- **回答要点**：
  - 这里的 **Training-Free** 指的是 **zero task-specific robot policy training / zero real-world demonstrations**（不需要针对这 6 个机器人任务采集真机遥操作数据或微调策略）。
  - 对比基线 OpenVLA-OFT 和 $\pi_0$，它们同样基于预训练大模型，但**每个新任务仍需额外采集 50 条真机示教数据进行微调**；本文完全复用现成通用基础模型（off-the-shelf foundation models），零样本迁移到新物体与异构平台。
- **英文快答参考**：
  > "By 'training-free', we mean zero task-specific policy training or robot demonstration collection—unlike OpenVLA-OFT and $\pi_0$, which require 50 real-world demonstrations per task for fine-tuning. Our framework relies purely on off-the-shelf foundation models like Qwen3-VL-Plus and SAM."

---

### 模块 B：Planning Agent 与 DAG 调度（主责：P2）

#### Q2.1 🔥 Planning Agent 输入的“Coarse-grained textual workspace observation（粗粒度文本工作区观测）”是怎么获取的？是人工写死的吗？
- **提问意图**：质疑系统是否依赖隐蔽的人工预设（hidden human-in-the-loop）。
- **回答要点**：
  1. **初始输入设计目的**：给 Planning Agent 提供结构化的工作区类型、物品列表以及机器人画像（名称、位置、能力），目的是让规划层保持轻量和**几何无关（geometry-agnostic）**，避免把多台机器人的原始高分辨率图像全部塞进全局规划器。
  2. **动态更新不靠人工**：执行过程中，底层 Manipulation/Verification 会实时获取精细视觉观测，一旦出现物品移位或不可达（如 Scenario 1），图 2(a) 中的 **Fine-grained Observation** 通道和语义反馈会自动回传给 Planning Agent 触发动态重规划。
  3. **诚实边界**：初始的粗粒度环境文本列表既可由场景初始化/上游感知模块自动汇总，也容易在固定实验环境中配置，但关键在于执行期间的状态演化和纠错是闭环自动的。
- **英文快答参考**：
  > "Initially, the Planning Agent receives a lightweight structured summary—workspace types, item lists, and robot capability profiles—so it stays geometry-agnostic. Crucially, this is not static: as shown in Figure 2(a), fine-grained observations and semantic failure feedback flow back from the Manipulation and Verification agents whenever the environment changes, enabling autonomous dynamic re-planning."

---

#### Q2.2 ⚡ Planning Agent 用 LLM 输出 DAG，如何保证生成的 DAG 没有环（死锁）、不漏依赖、也不违反机器人的物理能力？
- **提问意图**：考察 LLM 规划的可靠性与形式化保障。
- **回答要点**：
  1. **事前约束**：输入中显式给出 **Robot Profiles**（区分单臂、双臂、移动能力及所在工作区），并用结构化输出格式（显式标注子任务归属、`parallel` 标志与前置依赖）约束拓扑结构。
  2. **事后闭环兜底**：LLM 本身确实不能数学上 100% 保证物理可行性，因此引入了 **Verification Agent 的 Scenario 1（Feasibility Error）**——一旦分配的子任务在物理上不可执行，验证层会立即拦截并把具体原因送回 Planning Agent 重规划（Table IV 显示其有效重规划率达 **100%**）。
  3. **客观承认局限**：论文也提到目前依赖的是静态 DAG 依赖检查，而非带耗时建模的最优动态调度器。
- **英文快答参考**：
  > "We constrain the Planning Agent via structured robot profiles and explicit dependency/parallel annotations. More importantly, because LLM planning isn't formally guaranteed to be physically feasible, the Verification Agent acts as a closed-loop safety net—catching feasibility errors and triggering global re-planning, which achieved 100% valid re-planning in Table IV."

---

#### Q2.3 🔥 在 Slide 5 的 Food Preparation 例子中，SingleArmBot 和 MobileBot 都在 Workspace 1 交互，如何避免两台机器人碰撞？不同机器人速度差异导致等待时间长怎么办？
- **提问意图**：考察多机器人时空同步、避碰和调度效率。
- **回答要点**：
  1. **如何防碰撞（时空隔离）**：依靠 DAG 的 **Dependency Barrier（依赖屏障 / 橙色 `trigger` 边）**。在 Workspace 1 中，MobileBot 先等待；直到 SingleArmBot 完成放菜并退回安全位姿（`Reset Home`）且通过验证后，才触发 MobileBot 进入该区域取走盘子。这种“串行独占共享区 + 并行执行独立区（WS1 与 WS3）”的方式规避了近距离双机碰撞。
  2. **速度差异与空闲瓶颈**：这是论文明确指出的局限之一（异构机器人运动速度不同，缺乏实时全局动态排程以最小化等待空闲时间）。当前设计优先保证因果正确性与安全，未来可引入各子任务耗时预估做动态负载均衡。
- **英文快答参考**：
  > "Collision avoidance in shared transfer zones is enforced through temporal decoupling via DAG dependency barriers: the MobileBot waits outside until the SingleArmBot finishes placing the food, resets safely, and passes verification. As for speed mismatches causing idle wait time, the authors explicitly note that optimizing real-time global scheduling to minimize idle time is an open limitation for future work."

---

#### Q2.4 💡 如果机器人扩展到 10 台、20 台，或者用户指令存在歧义（比如桌上两个杯子），Planning Agent 还能处理吗？
- **提问意图**：考察可扩展性（Scalability）与人机交互鲁棒性。
- **回答要点**：
  - **数量扩展**：由于 Planning Agent 只处理轻量文本状态与机器人画像，而底层感知和验证按机器人分布式运行，在**工作区相对独立**的场景下比端到端集中式策略更容易扩展；但如果几十台机器人在高度拥挤的同一空间密集耦合运动，单一中心 LLM 规划器的上下文长度和避碰协调会成为瓶颈，需要分层调度或结合传统多机路径规划器（MAPF）。
  - **指令歧义**：论文架构在规划层支持交互式查询澄清（interactive query refinement），当自然语言目标或约束不明确时可向用户追问澄清，再生成确定 DAG。

---

### 模块 C：Manipulation Agent、感知工具与动作基元（主责：P3）

#### Q3.1 🔥⚡ 既然 Slide 14 显示 60.4% 的失败都来自 Keypoint Selection，为什么还坚持用“SAM + 网格视觉提示（Grid Visual Prompting）”？它到底弱在哪里？
- **提问意图**：把 Slide 7（方法亮点）和 Slide 14（最大瓶颈）连起来追问，**几乎必被问到**！
- **回答要点**：
  1. **为什么选 Grid Visual Prompting（优势）**：
     - 通用 2D VLM 直接输出精确像素坐标 `(u, v)` 极易漂移；
     - 通过“VLM 粗框 → SAM 精确掩码 → 裁剪 ROI + 轮廓增强 + 编号网格”，把困难的**连续坐标回归**转化为 VLM 最擅长的**离散视觉选择题**（如香蕉选 `#26`），零训练就能泛化到抽屉把手、盘子双边等不同语义部位。
     - 消融实验（Fig. 4）也证明去掉它后 6 个任务里有 5 个直接跌到 **0/10**，说明它虽不完美但不可或缺。
  2. **为什么仍是最大瓶颈（60.4% 根因）**：
     - **2D→3D 投影脆弱性**：在杂乱堆叠或部分遮挡（clutter / occlusion）下，单一固定视角容易遮挡最佳抓点；
     - **深度噪声与薄边缘误差**：选中的 2D 网格点需结合深度图反投影到 3D，像抽屉细把手、盘子薄边缘极易出现深度空洞或边缘跳变；
     - **离散网格分辨率限制**：网格过粗精度不够，过细则编号密集导致 VLM 看错数字。
  3. **怎么改**：引入 3D-aware VLM（直接理解点云/3D 空间）、多视角相机融合、迭代式由粗到细放大选点，或叠加触觉/力反馈做接触微调。
- **英文快答参考**：
  > "Grid Visual Prompting is a pragmatic zero-shot solution: VLMs struggle to regress exact pixel coordinates, so converting localization into a discrete multiple-choice selection on a masked ROI works remarkably well without training—in fact, removing it causes 0/10 collapse on 5 of 6 tasks. However, it remains the 60.4% bottleneck due to 2D-to-3D projection limits under clutter/occlusion, depth noise on thin edges like drawer handles, and grid discretization. Replacing it with 3D-aware VLMs or tactile refinement is the top priority for future work."

---

#### Q3.2 ⚡ 6-DoF 抓取位姿是怎么生成的？“混合几何启发式（对齐法向和最短边）”遇到复杂异形物体或需要特定功能抓取（如抓杯柄、倒水）时怎么办？
- **提问意图**：检验对底层抓取几何的理解。
- **回答要点**：
  1. **语义点 + 几何姿态的协同**：不是盲目抓物体质心，而是先由 VLM 通过 Grid Visual Prompting 定位**语义功能关键点**（如抽屉把手、盘子左右边缘、香蕉中段），锁定局部区域后，再将区域投影到机器人基坐标系，结合几何法向与最短/功能边闭合方向（或结合如 AnyGrasp 等 6-DoF 抓取候选并与 3D 语义关键点做空间距离与置信度匹配）生成可执行 6-DoF 位姿。
  2. **坦诚边界**：对于极度复杂的非对称几何、多指灵巧操作或需要手内调整姿态的任务，平行夹爪 + 局部启发式/通用抓点确实有上限；这也对应了 Slide 14 提出的“结合学习的灵巧底层技能”的改进方向。
- **英文快答参考**：
  > "First, the VLM localizes the task-relevant functional keypoint—like a drawer handle or plate edges—rather than blindly grasping the object's center. Then, local 3D geometry (surface normal and shortest/functional edge alignment, or filtering 6-DoF grasp candidates around that 3D keypoint) determines the final gripper pose. For highly dexterous or non-rigid objects, integrating learned low-level skills would be needed."

---

#### Q3.3 ⚡ Fig. 8 的 VLM-Guided Rotation Tool 把末端局部 `(X, Y, Z)` 轴投影到 2D 图像上让 VLM 选旋转轴和角度，不会有 2D 透视歧义和正负旋转方向搞混的问题吗？
- **提问意图**：非常专业的机器人运动学 + 视觉问题。
- **回答要点**：
  1. **作者专门做了去歧义可视化设计**（可直接指着 Slide 7 的 Fig. 8 解释）：
     - 把 `+X`（红）、`+Y`（绿）、`+Z`（蓝）**分别渲染在三张独立图像上**，并画出对应轴垂直的彩色旋转参考面与源点/目标点标记（红点与蓝点），极大减轻了单图重叠导致的视觉混乱。
  2. **闭环兜底**：单靠 2D 投影判断连续精确角度（如倒水倾角）确实有误差风险，因此配合了 Verification Agent——若旋转不足或偏离目标，验证层可触发局部调整重试。
  3. **局限**：对于需要多轴同时耦合的大角度 3D 精细旋转（如复杂装配），仍不如显式 3D 姿态估计精准。
- **英文快答参考**：
  > "Perspective ambiguity is a real challenge, which is why Figure 8 renders the local +X, +Y, and +Z axes in three separate annotated views with shaded rotation planes and target markers, making it much easier for the VLM to choose the right axis and direction. Any minor angle inaccuracy is then caught by the Verification Agent for local correction."

---

#### Q3.4 🔥 动作基元库（Table I）只有 11 个固定基元，遇到拧瓶盖、擦桌子、系鞋带或柔性物体操作怎么办？双臂基元（Mode D）如何保证两臂同步？
- **提问意图**：质疑预定义基元库（Predefined Primitives）的表达能力天花板。
- **回答要点**：
  1. **承认表达能力边界**：11 个基元覆盖了刚体抓放、平移、旋转、对齐和抽屉类直动约束（prismatic articulation），但确实难以表达需要**连续力控/柔顺交互**（拧盖、插拔、擦拭）或**柔性体形变控制**的技能——这也是原论文在 Limitations 章节明确承认的第一条局限。
  2. **为什么仍采用紧凑基元库**：这是“零训练泛化”与“极限灵巧度”之间的工程权衡；最理想的演进路线是 **Hybrid Skills**（高层用本框架做 DAG 规划与闭环纠错，底层把复杂基元替换成 Diffusion Policy / VLA / 阻抗控制技能）。
  3. **双臂基元（Mode D）同步机制**：通过统一标定的双臂基坐标系，由感知工具同时提取成对对称抓点（如 Fig. 7 中段：盘子左右两条边），再下发同步的 `Grasp / Lift Up / Move XY / Place` 运动指令并保持双末端相对位姿约束。
- **英文快答参考**：
  > "Yes, relying on 11 predefined primitives is an explicit limitation noted in the paper—it covers rigid pick-and-place, pouring, and prismatic articulation, but cannot handle force-sensitive or deformable tasks like twisting a cap or wiping. The clean fix is a hybrid design: keep this closed-loop planner and verifier at the high level, and plug in learned dexterous policies as new low-level primitives. For dual-arm mode, both arms share a calibrated base frame and execute synchronized trajectories using paired semantic keypoints, such as the left and right edges of a plate."

---

#### Q3.5 🔥 Short-Term Memory 和 Long-Term Memory（Experience Pool）分别存什么？环境物体位置变了以后，用 Long-Term Memory 会不会“刻舟求剑”抓错地方？
- **提问意图**：考察对双层记忆机制的理解是否到位。
- **回答要点**：
  1. **Short-Term Memory（短期历史上下文）**：保存当前子任务的近期交互轨迹和逻辑状态（如“物体已经抓在手里了，下一步应执行 `Place` 而不是再次 `Grasp`”）。消融实验（Slide 13）证明去掉它后，长程任务如 *Food Prep* 直接暴跌至 **1/10**。
  2. **Long-Term Memory（Experience Pool）**：保存的**不是写死的 3D 绝对坐标**，而是经过验证的**动作调用模板与工具参数模式**（哪类子任务调用什么基元顺序和语义提示）。每次执行的实际 3D 位置仍由 **Step-wise Re-Perception** 实时重新感知，因此不会因为物体移动而抓错位置！它的主要作用是**减少 VLM 推理次数、降低输出方差并提升一致性**。
- **英文快答参考**：
  > "Short-term memory tracks recent interaction history within the current episode to prevent logical mistakes like placing before grasping—removing it drops Food Prep to 1/10. Long-term memory (the Experience Pool) caches validated action-primitive templates and parameter structures rather than hard-coded 3D coordinates; actual poses are always re-perceived online via step-wise perception, so it cuts VLM calls and variance without going stale when objects move."

---

#### Q3.6 相机标定和移动底座（Cobot Magic）的导航精度是怎么保证的？移动底盘停偏了几厘米会不会导致抓空？
- **提问意图**：考察真实硬件部署细节（Slide 11 的 `devices_cropped.png` 里藏着答案！）。
- **回答要点**：
  1. **传感配置**（可指向 Slide 11 左图 Fig. 6）：
     - Cobot Magic（移动双臂）与 Agilex Piper（桌面单臂）均配置了手眼标定好的俯视 **RealSense D435** RGB-D 相机；
     - ABB YuMi 配置了 **RealSense L515** 激光雷达深度相机；
     - Cobot Magic 底座装有 **Livox Mid-360** 激光雷达负责跨工作区定位与导航。
  2. **抗导航漂移机制**：移动底盘停靠确实会有厘米级误差（在 Slide 14 的 `Others 16.7%` 中也有体现），但由于到达目标桌边后 Manipulation Agent 会触发 **Step-wise Re-Perception**，用机载相机在当前机器人局部坐标系下重新检测物体并计算抓取位姿，因此对小幅底盘停靠偏差具有很强的鲁棒性。
- **英文快答参考**：
  > "Each station uses calibrated RGB-D cameras—RealSense D435 on Cobot Magic and Piper, and L515 on ABB YuMi—while Cobot Magic uses a Livox Mid-360 LiDAR for navigation. Even if mobile navigation has small centimeter-level drift, step-wise re-perception re-localizes target objects directly in the robot's current frame before grasping."

---

### 模块 D：Verification Agent 与闭环恢复（主责：P4）

#### Q4.1 🔥 Verification Agent 只对比动作前后的 RGB 图像，遇到机械臂遮挡、透明物体（如倒水）或抓得不牢/微滑怎么办？
- **提问意图**：直击纯视觉验证（Visual Verification）的局限。
- **回答要点**：
  1. **为什么选离散 Pre/Post RGB 视觉验证**：避免了为每个任务手工写脆弱的连续奖励函数，语义泛化极强，在 4 个真实扰动任务中取得了 **90%–100% 的失败识别率**（Table IV）。
  2. **正视局限**：在全系统错误分析（Slide 14）中，Verification 误判确实占了 **10.4%**，核心诱因正是视觉遮挡、反光/透明液体难以分辨、或抓持力不足但外观上看不出来。
  3. **当前缓解与未来解法**：操作后可通过 `Lift Up` 或 `Reset Home` 让机械臂让开相机视野再做检查；长远来看（Slide 14），把视觉验证与**夹爪编码器开合度、腕部力/力矩传感或触觉反馈**做多模态融合，可以根本解决遮挡和虚抓盲区。
- **英文快答参考**：
  > "Comparing pre- and post-action RGB frames avoids brittle reward engineering and already hits 90–100% failure identification. That said, occlusion and subtle contact errors do account for the 10.4% verification errors in Figure 5. Retracting or lifting slightly helps clear the camera view, and fusing proprioceptive signals like gripper width or force/tactile feedback is a natural next step."

---

#### Q4.2 🔥⚡ Verification Agent 如何区分 Scenario 1（全局可行性错误）、Scenario 2（局部执行错误）和 Scenario 3（不可恢复错误）？如果判错了会不会陷入无限重试死循环？
- **提问意图**：考察闭环控制的状态机逻辑与系统安全性。
- **回答要点**：
  1. **三类场景的判别依据**：
     - **Scenario 1（Feasibility Error → 全局重规划）**：目标物体不在当前机器人的可达工作区或视野内（例如被人为移到另一张桌子/机械臂够不到的角落），局部重试不可能成功，必须升级给 Planning Agent 调度其他机器人协助（Global Correction）。
     - **Scenario 2（Execution Error → 局部自纠正）**：目标物体仍在当前可达范围内，只是抓空、滑落、位置微偏或被轻推，反馈语义错误原因给 Manipulation Agent 重新感知并重试。
     - **Scenario 3（Unrecoverable Error → 安全退出）**：检测到物理硬件碰撞、严重异常或任务物理上已不可逆失败，调用 `exit()` 停机保护硬件。
  2. **防死循环说明（注意边界诚实）**：在实际闭环部署中会配合最大重试上限与错误升级逻辑（连续局部重试失败则升级为可行性异常或安全退出）。*注：若被追问论文具体设定的重试次数上限 $K$，如实说明 PPT/主文未特别强调具体数值，以代码实现为准，切勿现编。*
- **英文快答参考**：
  > "The Verification Agent routes failures semantically based on reachability and safety: if the target leaves the current robot's reachable workspace, it's a feasibility error escalated to the Planning Agent for cross-robot re-allocation; if it's still reachable after a slip or push, it triggers local re-perception and retry; and if a physical collision or impossible state occurs, it safely calls `exit()`. Retry limits prevent infinite loops by escalating persistent local failures or terminating safely."

---

#### Q4.3 为什么要在每一个“Sub-Operation（单个动作基元）”后都验证，而不是等一整个 DAG 子任务做完再验证？开销值不值？
- **提问意图**：考察验证粒度（Granularity）的设计权衡。
- **回答要点**：
  - **价值在于防止误差级联（Error Cascading）**：例如一个子任务包含 `Grasp → Lift → Move → Place`，如果 `Grasp` 抓空了却等到最后才检查，机器人就会拿着空气做完后面三步，不仅浪费更多物理执行时间，还可能撞倒其他物体；步级验证能第一时间就地修正，也支持在“Sub-task Level 扰动”（如积木被推倒）时及时回滚。
  - **开销权衡**：确实增加了 VLM 调用次数，但相比真实硬件重做整条长程任务的时间成本和失败风险，步级验证是性价比极高的投入（消融显示去掉它后 Food Prep 从 50% 掉到 30%，Table Org 从 55% 掉到 30%）。
- **英文快答参考**：
  > "Verifying after every action primitive stops error cascading immediately—if a grasp fails, the robot retries right away instead of moving empty-handed through subsequent steps. While it adds VLM calls, the ablation study shows it is essential on long-horizon tasks like Food Prep and Table Organization, where skipping verification causes sharp success-rate drops."

---

#### Q4.4 ⚡ 既然验证只在每个动作“执行完之后”触发，那如果机械臂在运动“过程中”撞到突然伸进来的手或障碍物怎么办？
- **提问意图**：区分任务级闭环与底层安全伺服。
- **回答要点**：
  - 坦诚说明：**Verification Agent 是任务级/基元级的离散闭环（discrete post-action loop）**，用于语义结果校验与任务级恢复，不负责毫秒级在线动态避碰。
  - 运动过程中的人身与硬件安全，仍由底层机器人控制器（如 ABB YuMi 等协作臂的碰撞力矩检测、速度限幅、运动规划器避障）以及检测到异常后的 Scenario 3 `exit()` 机制共同保障。
- **英文快答参考**：
  > "Good distinction: the Verification Agent operates as a discrete, primitive-level semantic loop rather than a millisecond-level safety controller. Mid-motion collision protection relies on the robot hardware's low-level torque/collision sensing and motion limits, combined with our Scenario 3 safe `exit()`."

---

### 模块 E：实验设置、结果对比、消融与误差分析（主责：P5）

#### Q5.1 🔥⚡ Table II 和 Table III 的对比公平吗？OpenVLA-OFT 和 $\pi_0$ 只给了 50 条示教，而且它们训练时可能没见过外部扰动，这样比是不是对端到端 VLA 不公平？
- **提问意图**：**最经典、最犀利的审稿人级提问！P5 务必滚瓜烂熟。**
- **回答要点**：
  1. **50 demos 在真机学习中是公平且标准的**：真实双臂场景下每个任务采集 50 条遥操作示教（3 个任务共 150 条）已是机器人模仿学习的标准体量；而本文方法需要 **0 条示教（zero-shot）**，依然在全部三个任务上高于 $\pi_0$ 和 OpenVLA-OFT。
  2. **扰动对比（Table III：7% / 20% vs 63%）恰恰揭示了范式本质差异**：
     - 端到端 VLA 策略高度依赖训练数据分布（in-distribution），就算在示教里人工加入部分小扰动，也很难泛化到**子任务级回退**（推倒已堆好的积木、关上刚开的抽屉）和**全局级跨机重分配**（物体移出工作区叫另一个机器人来帮忙）；
     - 而本文通过显式语义验证 + 分层规划，天然具备 **Out-of-Distribution (OOD) 的逻辑级恢复能力**。
  3. **保持客观中立**：我们也承认在**高频灵巧、强接触力、难以用离散基元表达**的任务上，经过充分训练的端到端 VLA 更有优势，两者未来应该是**互补融合**（Slide 14）。
- **英文快答参考**：
  > "50 real-world demonstrations per task is a standard few-shot benchmark for fine-tuning VLAs like $\pi_0$ and OpenVLA-OFT, whereas our framework uses zero demonstrations and still outperforms them on all three tasks. For disturbances in Table III, the huge gap (63% vs. 20%) highlights a structural difference: end-to-end policies struggle with out-of-distribution logical rollbacks and cross-robot reallocation, while explicit verification and re-planning handle them naturally. Conversely, learned VLAs still excel at high-frequency dexterous skills, which is why we see the two paradigms as complementary."

---

#### Q5.2 🔥 Table II 里，ReKep 甚至给了人工标注的 Ground-Truth Keypoints，为什么在 Object Stowing 任务上还是 0/20（0% 成功率）？
- **提问意图**：检验是否真读懂了实验细节，而不是照表念数。
- **回答要点**：
  - 看 Slide 11 的 Fig. 3 (2) *Object Stowing*：任务流程是**拉开抽屉 → 把茄子放进抽屉里 → 关上抽屉**。
  - ReKep 需要在任务初始画面就定义并持续追踪关键点；但初始时刻**抽屉是关闭的**，抽屉内部的目标放置点被遮挡、且铰接（articulated）拉开后的状态变化难以用其原始固定关键点框架定义和追踪，导致全部失败（0/20）。
  - 本文依靠 **Step-wise Re-Perception**（先用 `Open` 拉开抽屉，再重新拍图定位新露出的抽屉内部空间与物体）以及专门的 `Open / Close` 基元，因此达到 14/20（70%）。
- **英文快答参考**：
  > "Object Stowing requires opening a closed drawer, placing an eggplant inside, and closing it. ReKep defines and tracks fixed keypoints from the initial scene, which breaks down when interacting with articulated drawers and newly revealed interior regions. Our framework succeeds (14/20) because of step-wise re-perception—it re-observes the scene after opening the drawer—combined with dedicated `Open`/`Close` primitives."

---

#### Q5.3 🔥⚡ 看 Table IV，Verification 的识别率（ID）是 90–100%，重规划（Re-Plan）是 100%，物理恢复（Phy-Rec）也有 78–100%，那为什么最终端到端成功率（Final SR）只有 40%–80%（比如 Basket Shelving 只有 40%）？
- **提问意图**：极敏锐的数据拆解问题！答得好会直接赢得全场好感。
- **回答要点**：
  - 区分 **“单次扰动恢复率”** 和 **“全程端到端任务成功率”** 的口径差异：
    - `ID`（90–100%）：有没有成功发现这次扰动；
    - `Re-Plan`（100%）：发现后有没有生成逻辑正确的恢复计划；
    - `Phy-Rec`（78–100%）：**这一次扰动对应的局部/全局补救步骤**有没有在物理上成功救回来；
    - `Final SR`（40–80%）：整条长程任务**从头到尾所有步骤全部成功**才算成功！
  - 以 *Basket Shelving*（40%）为例，它是跨工作区多机器人长程协作任务（单臂装物入篮 → 移动双臂搬篮上架），即使 89% 的情况下成功救回了人为施加的 Global-level 扰动，后续普通操作步骤里依然会受到 **Keypoint 定位误差（占总失败 60.4%）**、导航停靠偏差或上架放置偏差的累积影响。长程多步骤的成功率连乘效应自然会使 Final SR 低于单步 Phy-Rec。
- **英文快答参考**：
  > "Notice that `ID`, `Re-Plan`, and `Phy-Rec` measure recovery for the specific disturbed step, whereas `Final SR` requires the entire long-horizon episode to succeed from start to finish. In a multi-robot task like Basket Shelving, even after recovering from the global disturbance (89% Phy-Rec), the remaining normal steps can still fail due to the 60.4% keypoint localization bottleneck or mobile navigation drift, causing compounding errors over the full horizon."

---

#### Q5.4 🔥 Slide 13 消融热力图（Fig. 4）里的分数 `x/y` 怎么理解？为什么每个格子分母 `y` 都不一样？最下面一行 Long-Term History 全是 `0/y`，是不是说明这个模块没用？
- **提问意图**：图表解读必考题（几乎每次展示这类图都会有人问）。
- **回答要点**：
  1. **`x/y` 的确切含义**：每个消融变体在每个任务上测 10 次 trial：
     - **分母 `y`**：去掉该模块后，10 次测试中**总共失败的次数**（例如 Keypoints Tool 在 Stowing 上是 `7/8`，代表失败 8 次、成功 2 次即 SR = 20%；其他 5 个任务分母都是 `10`，即 10 次全失败 SR = 0%）；
     - **分子 `x`**：这 `y` 次失败中，**直接由“删掉该模块”引起**的失败次数（剩下的 `y - x` 次是完整系统本来就可能出现的常规错误）。热力图颜色深浅反映占比 `x/y`。
  2. **为什么 Long-Term History 全是 `0/y`**：
     - 这说明去掉长期经验池后，没有任何一次失败是“因为缺了长期记忆”直接造成的（总失败数只比完整模型略有上升）；
     - 它的核心贡献不是直接决定成败，而是**复用历史已验证的动作模板来减少 VLM 调用次数、提升推理效率并降低生成波动（variance）**。
  3. **顺带解释 Verification Agent 在 Stacking 上的 `0/4`**：在无外部扰动且步骤较短的 Stacking 中，验证模块影响较小；但到了长程任务（Table Org `3/7`、Food Prep `2/7`）以及有外部扰动时（Table III/IV），Verification Agent 是稳住成功率的关键。
- **英文快答参考**：
  > "In each cell `x/y`, the denominator `y` is the total number of failed trials out of 10 when that module is removed, and the numerator `x` is how many of those failures were directly caused by removing that specific module. For Long-Term History, `0/y` across all tasks confirms it isn't a direct cause of task failure—its primary role is efficiency and stability, cutting redundant VLM calls and reducing generation variance."

---

#### Q5.5 🔥 为什么 Table II 只在双臂桌面任务（任务 1–3）上对比了 OpenVLA-OFT、$\pi_0$、ReKep，而多机器人协作任务（任务 4–6）没有放基线对比？
- **提问意图**：质疑实验完整性。
- **回答要点**：
  - OpenVLA-OFT、$\pi_0$ 和 ReKep 都是**单机器人（或单台双臂）范式**，本身不包含跨工作区任务分解、DAG 并行同步及异构机器人（移动双臂 + 桌面双臂 + 桌面单臂）协同调度能力，无法直接部署到任务 4–6（Collaborative Pouring / Basket Shelving / Food Preparation）。
  - 这也正好呼应了 Slide 2 提出的 **Gap 1**。因此论文在任务 1–3 上与单机强基线做横向对比，在任务 4–6 上通过完整真机多机部署、全套消融（Fig. 4）和全局扰动恢复实验（Table IV Basket Shelving）验证多机协作与闭环容错能力。
- **英文快答参考**：
  > "OpenVLA-OFT, $\pi_0$, and ReKep are single-robot (or single dual-arm) frameworks—they lack cross-workspace DAG scheduling and heterogeneous multi-robot coordination, so they cannot be directly applied to Tasks 4–6. That's why we compare head-to-head on the dual-arm tabletop tasks (1–3) and validate multi-robot scalability through ablations (Fig. 4) and global disturbance recovery (Table IV)."

---

#### Q5.6 💡 完整系统在常规任务下成功率在 55%–70% 左右，离真实工业/家庭落地（99%+）还有很大距离，你们怎么看这篇论文的实际意义？
- **提问意图**：考察批判性思维与学术价值判断。
- **回答要点**：
  - **放在当前领域坐标下看**：在**零样本、免训练、真机长程多步骤 + 异构三机协作**设定下做到 70% 成功率（完成度 76%–85%），并且击败了 50 条真机示教微调的 $\pi_0$，已是非常扎实的突破。
  - **更大的价值在于“清晰定位瓶颈 + 面向未来的架构红利”**：Fig. 5 的误差剖析清楚表明，架构本身（规划与验证）并不是瓶颈，**60.4% 的失败集中在 2D VLM 关键点定位**。由于框架模块化、免训练，未来只要底层 3D-VLM 和视觉感知变强，系统整体成功率就会直接跟着跃升，而不需要重采海量机器人示教数据。

---

### 模块 F：开放延伸题（全员可答，P1/P5 优先）

#### Q6.1 💡 如果让你们基于这篇论文做 Follow-up 研究，最先改哪里？怎么改？
可直接给出三个具体且有技术深度的方案（呼应 Slide 14）：
1. **解决 60.4% 的 Keypoint 瓶颈**：用 **3D-aware VLM**（直接融合点云或深度几何特征）或**多视角 + 迭代放大重选（iterative zoom-in）**替代单视角 2D 网格选点，并加入深度补全解决薄边缘深度空洞。
2. **构建 Hybrid 技能层**：保留本框架的 DAG Planning + Verification 闭环，把底层固定的 11 个基元扩展为“几何基元 + 学习型灵巧技能（如 Diffusion Policy / $\pi_0$ 专攻柔性体或接触密集型子任务）”，兼顾高层长程泛化与底层灵巧操作。
3. **多模态验证 + 动态时间调度**：在 Verification Agent 中引入**本体感知（夹爪开合度、力/力矩、触觉）**消除视觉遮挡导致的 10.4% 误判；在 Planning Agent 中引入各机器人执行耗时预估，实现动态全局排程，减少异构机器人等待空闲时间。

---

## 三、PPT 与讲稿“自查避坑清单”（汇报前 5 分钟必看）

以下几处细微之处容易被眼尖的老师或同学盯上，提前统一口径就能化解：

1. **Slide 5 示意图 vs Fig. 1 (`teaser.png`) 的小差异（P2 注意）**：
   - Slide 5 文字写着 WS1 SingleArmBot `Pick up plate & place food` → `Hand off / place plate to transfer zone`；而 `teaser.png` 实际视频帧里，盘子原本就放在 WS1 桌面上，SingleArmBot 是把食物（胡萝卜、茄子）放到盘子里，完成后 MobileBot 移动过来用双臂端走盘子。
   - **口径建议**：P2 讲解或答疑时自然说明“盘子位于 WS1 的交接区域，SingleArmBot 完成摆盘后发出 `trigger` 信号，MobileBot 再前来取走”，不要说成两台机器人在空中直接递接。
2. **任务编号顺序差异（P5 注意）**：
   - Slide 11 右图 Fig. 3 的标号顺序是：(1) Block Stacking, (2) **Object Stowing**, (3) **Table Organization**, (4) **Basket Shelving**, (5) **Collaborative Pouring**, (6) Food Preparation；
   - 而 Slide 11 讲稿与 Table II / Fig. 4 里的列顺序把 Table Org. 放在 Stowing 前面、把 Pouring 放在 Shelving 前面。
   - **口径建议**：指图讲解或回答时看清图上英文标题，避免嘴上说的编号和图上编号错位。
3. **不要现场编造 PPT 未给出的具体数字（全员注意）**：
   - PPT 中明确给出的数据：Table II（双臂 3 任务 20 trials 完整数据）、Table III（扰动平均 SR：7% / 20% / 63%）、Table IV（4 任务 ID / Re-Plan / Phy-Rec / Final SR）、Fig. 4（6 任务消融 `x/y`）、Fig. 5（48 个失败案例的 5 类百分比）、Slide 13 文字提到的 *Food Prep*（50% → 30% / 10%）和 *Table Org*（55% → 30%）。
   - **未在 PPT 展开的细节**：具体单步 VLM API 耗时秒数、最大局部重试次数阈值、除 `Qwen3-VL-Plus` 外各 Agent 的具体模型版本/Prompt 细则、任务 4–6 在无扰动下的全部完整主表数字。如果被问到，**直接坦诚说明这些具体超参/完整附表需以论文原文附录为准**，切忌猜测编造。
