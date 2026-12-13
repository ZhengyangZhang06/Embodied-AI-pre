# Presentation Script (5 Presenters, ~15–20 Minutes Total)

**Paper:** *A Closed-Loop Multi-Agent Framework for Robust Multi-Robot Manipulation* (RSS 2026, arXiv:2607.06990)  
**Companion Slides:** `slides.pdf` (15 slides)

> **Delivery Tips:** Aim for a steady, conversational pace (~130–145 words/min). Pause briefly when transitioning between slides or pointing to figures.

---

## Presenter 1 (P1): Motivation & System Overview — Slides 1–3 (~3 min)

### Slide 1 — Title Slide & Roadmap
"Hello everyone! Today our group is excited to present an RSS 2026 paper titled *A Closed-Loop Multi-Agent Framework for Robust Multi-Robot Manipulation*, by Yi-Xiang He and colleagues.

As shown in our roadmap on the left, we will divide this talk into five parts: I will start with the motivation and system overview; then P2 will explain the Planning Agent; P3 will cover the Manipulation Agent and its perception tools; P4 will walk through the Verification Agent and closed-loop recovery; and finally, P5 will present the real-world experiments, ablation studies, and error analysis."

### Slide 2 — Motivation: Bridging High-Level Reasoning & Physical Execution
"Let's start with why this problem matters. Multi-robot systems are essential for long-horizon tasks across large or separate workspaces, and Large Language Models give us strong semantic reasoning to decompose high-level instructions. However, grounding that reasoning into reliable physical multi-robot execution is still very hard.

Existing LLM-based robotics methods generally fall into two camps, each with a clear gap.  
First, **single-robot LLM methods** can perform fine-grained, contact-rich manipulation, but they lack coordination mechanisms when tasks span multiple workspaces or heterogeneous robots.  
Second, **current multi-robot LLM planners** focus almost exclusively on high-level symbolic planning. They treat low-level manipulation as idealized, deterministic primitives—so in the real world, a slight grasp slip, friction, or an unexpected disturbance immediately breaks the entire plan.

To bridge this gap, the authors propose a **training-free, hierarchical, closed-loop multi-agent framework**. As illustrated on the right, instead of running an open-loop plan, the system continuously monitors physical outcomes and triggers hierarchical recovery whenever something goes wrong. Its three main contributions are: a modular three-agent closed loop, seamless scaling from tabletop dual-arm setups to heterogeneous multi-robot cells, and strong robustness against real-world disturbances."

### Slide 3 — System Overview: Hierarchical Closed-Loop Architecture
"Here is the full architecture from Figure 2. Given a natural language instruction and coarse workspace observations, the framework coordinates three specialized agents in an iterative loop:
- In **blue**, the **Planning Agent** decomposes the global task into a dependency-aware DAG and allocates sub-tasks to heterogeneous robots.
- In **green**, each robot has its own **Manipulation Agent**, which dynamically calls perception and control tools—like VLMs, SAM, and keypoint selection—to ground each sub-task into physical actions.
- And in **orange**, the **Verification Agent** closes the loop by checking pre-action and post-action visual outcomes, triggering either local self-correction or global replanning when failures occur.

Now, I'll hand it over to P2 to dive into the Planning Agent."

---

## Presenter 2 (P2): Planning Agent & DAG Scheduling — Slides 4–5 (~3.5 min)

### Slide 4 — Planning Agent: Semantic Reasoning & Task Allocation
"Thank you, P1. I will now introduce the **Planning Agent**, shown in Figure 2(a) on the left.

The Planning Agent acts as the system's semantic reasoning core. It takes three structured inputs.

1. First, the **natural language instruction** describes the long-horizon goal. In the *Food Preparation* example, the instruction is to use the blue cup to pour water into the instant noodle cup, place the food on the plate, then transfer the plate to Position 1.
2. Second, a **coarse-grained textual workspace observation** lists each workspace type and the items currently inside it.
3. Third, **robot profiles** specify each robot's name, position and physical capabilities, such as whether it is a single-arm, dual-arm or mobile robot.

Based on these inputs, the Planning Agent performs **dependency-aware task decomposition**. It breaks the overall goal down into a **directed acyclic graph**, or **DAG**, of logical sub-tasks, showing which operations must run in sequence. The `parallel` flag identifies steps where different robots can run independent operations concurrently.

Task allocation depends on each robot's capabilities. For example, if the plate needs to move between tables, the planner assigns that sub-task to the mobile robot.

Finally, the Planning Agent supports **dynamic replanning**. If the Verification Agent reports a feasibility error, such as an object moving out of reach, the Planning Agent can reassign the sub-task to another robot."

### Slide 5 — Planning Example: Cross-Workspace Parallel Scheduling
"To make this concrete, let's walk through the *Food Preparation* scheduling example across three disjoint workspaces.

- In **Workspace 3**, DualArmBot grasps the blue cup and then pours water into the instant noodle cup.
- At the same time, in **Workspace 1**, SingleArmBot places the first food item on the plate, followed by the second.
- Meanwhile, in **Workspace 2**, MobileBot waits until both food items are on the plate.

As the dashed green box shows, Sub-tasks 3A and 1A run in parallel while MobileBot waits. The orange arrow marks the handoff. Once SingleArmBot finishes loading the plate, MobileBot can pick it up and transport it to Position 1.

This example highlights two key design advantages. First, DAG scheduling allows **parallelism** across workspaces while enforcing **causal synchronization**. In other words, the two arms can start work at the same time, but delivery depends on the plate being ready.

Second, the framework separates **task planning** from **physical grounding**. The Planning Agent assigns sub-tasks and sets their order without computing 6-DoF grasp poses. Each robot's Manipulation Agent handles physical grounding. In this case, that means deciding exactly how to grasp the plate."

---

## Presenter 3 (P3): Manipulation Agent & Tools — Slides 6–8 (~3.5 min)

### Slide 6 — Manipulation Agent: Physical Action Grounding
"Thanks, P2. Once the Planning Agent assigns a sub-task to a specific robot, that robot's **Manipulation Agent**—shown in Figure 2(b)—takes over as the embodied executor.

Rather than relying on a rigid, hard-coded perception pipeline, the Manipulation Agent uses **adaptive tool invocation**. Depending on the physical context of the sub-operation, it dynamically chooses which tools to call from its toolbox: bounding box detection, SAM segmentation, keypoint selection, 6-DoF grasp pose generation, or rotation estimation.

Two design choices here are especially important for real-world reliability:
- First, **step-wise re-perception**: the agent re-observes the scene *between* sub-operations rather than assuming a static world. For instance, after opening a drawer, it looks again to locate the objects newly revealed inside.
- Second, a **dual memory mechanism**: **short-term memory** tracks recent interaction history so sequential commands stay unambiguous—such as knowing whether an object is already grasped before placing it—while **long-term memory**, called the Experience Pool, stores validated action parameters for repetitive sub-tasks, improving stability and reducing redundant VLM calls."

### Slide 7 — Tool-Augmented Perception: Keypoints & Rotation
"Let's look closely at how the Manipulation Agent achieves precise 3D grounding without any policy training.

On the top left, Figure 7 shows their **coarse-to-fine 3D localization** pipeline:
1. First, `Qwen3-VL-Plus` detects the target object and outputs a 2D bounding box in JSON.  
2. That bounding box prompts **SAM** to produce a clean pixel-wise mask.  
3. Next comes **Grid-based Visual Prompting**: the system crops the region of interest, highlights the contour, and overlays a labeled grid. Instead of asking the VLM to regress raw pixel coordinates—which VLMs are notoriously bad at—the VLM simply selects the grid cell corresponding to the semantic keypoint, like *the handle of the bottom drawer* or *the center of the banana*.  
4. Finally, a hybrid geometric heuristic projects the bounding box into the robot's base frame to compute a **6-DoF grasp pose**, aligning the gripper normal and closing direction with the object's geometry.

For tasks requiring orientation changes—like pouring water or inserting a pen—Figure 8 on the bottom left shows their **VLM-Guided Rotation Tool**. It projects the end-effector's local X, Y, and Z axes directly onto the RGB image, allowing the VLM to visually choose the right rotation axis and angle."

### Slide 8 — Action Primitive Library: Bridging Semantics & Control
"All of these perceived parameters feed into a compact library of **11 Action Primitives**, summarized in Table I.

They are grouped into three categories:
- **Basic Manipulation**, such as `Grasp`, `Place`, `Lift Up`, `Put Down`, and `Reset Home`—all supporting both single-arm (`S`) and synchronized dual-arm (`D`) execution.
- **Spatial Adjustment**, including `Move XY`, `Move Pose`, `Rotate`, and `Align`.
- And **Constraint Interaction**, namely `Open` and `Close` for articulated objects like drawers.

Because these 11 primitives are parameterized at runtime by the VLM perception tools, the framework requires **zero task-specific training** and generalizes readily to new objects. The main trade-off, as noted on the right, is reliance on an inverse kinematics solver—if the VLM produces an invalid spatial relationship, IK can fail.

Now I'll pass the floor to P4 to explain how the Verification Agent detects and recovers from failures."

---

## Presenter 4 (P4): Verification Agent & Closed-Loop Recovery — Slides 9–10 (~3.5 min)

### Slide 9 — Verification Agent: Closing the Loop via Hierarchical Recovery
"Thank you, P3. Even with strong planning and perception, physical execution inevitably encounters errors. That is where the **Verification Agent**—shown in Figure 2(c)—turns this system from a fragile open-loop pipeline into a robust closed-loop framework.

Every Manipulation Agent is paired with a Verification Agent. After each sub-operation, it inspects the physical outcome and classifies failures into **three distinct scenarios**:
- **Scenario 1 is a recoverable feasibility error**—for example, an object gets pushed outside the current robot's reachable workspace. Here, local retries cannot help, so the Verification Agent escalates to the **Planning Agent** for **Global Correction**, such as dispatching a helper robot to fetch the object.
- **Scenario 2 is a recoverable execution error**—such as a human disturbing the object mid-grasp or a gripper slip. Here, the Verification Agent sends semantic feedback directly back to the **Manipulation Agent** for **Local Correction**, triggering re-perception and a targeted retry.
- **Scenario 3 is an unrecoverable error**—such as a physical collision or an impossible state—where the agent safely calls `exit()` to prevent hardware damage."

### Slide 10 — Verification Workflow & 3-Level Disturbance Protocol
"On the left, we summarize the Verification Agent's internal workflow. Importantly, verification is triggered at the granularity of each individual **sub-operation**—meaning every single action primitive executed by the Manipulation Agent, such as a grasp or place—rather than waiting until an entire complex DAG node finishes. After each sub-operation executes, the system captures both the **pre-action** and **post-action RGB images**. A VLM then performs **discrete visual outcome validation**, semantically comparing the before-and-after states against the current goal. If a step passes, the robot proceeds to the next operation—and once all steps of the current sub-task are satisfied, execution advances to the next DAG node; if it fails, it routes directly to either local self-correction or global re-planning.

Why use discrete visual verification instead of continuous reward functions? Because it avoids brittle hand-crafted reward engineering while achieving **90 to 100% failure identification accuracy** across real-world tasks.

To stress-test this closed loop, the authors designed a **three-level external disturbance protocol** during live hardware execution:
- **Action-level disturbances**, where an object's pose is perturbed right during grasping or placing, testing local re-grasping.
- **Sub-task-level disturbances**, where a completed step is undone—like knocking over a stacked block or closing a drawer—testing sub-task rollback.
- And **Global-level disturbances**, where the target object is moved completely outside the robot's workspace, testing cross-robot re-allocation.

With the full framework in place, P5 will now walk us through the hardware experiments, results, and limitations."

---

## Presenter 5 (P5): Real-World Experiments, Ablation & Discussion — Slides 11–15 (~4.5 min)

### Slide 11 — Experimental Setup: Heterogeneous Platforms & 6 Real Tasks
"Thanks, P4. Let's look at how the framework performs on real hardware.

On the left, Figure 6 shows their **heterogeneous multi-robot suite** consisting of three distinct platforms: a mobile dual-arm **Agilex Cobot Magic**, a desktop dual-arm **ABB YuMi**, and a desktop single-arm **Agilex Piper**.

On the right, Figure 3 illustrates the **six real-world evaluation tasks**:
- Tasks 1 to 3 are **dual-arm tabletop tasks**: *Block Stacking*, *Table Organization*, and *Object Stowing*.
- Tasks 4 to 6 are **multi-robot collaborative tasks** spanning multiple workspaces: *Collaborative Pouring*, *Basket Shelving*, and *Food Preparation*."

### Slide 12 — Main Results: Superior Accuracy & Disturbance Robustness
"Slide 12 summarizes the quantitative results.

First, look at **Table II** on the top left, comparing dual-arm tabletop performance over 20 trials per task. Remember that `OpenVLA-OFT` and `π0` are end-to-end learning baselines fine-tuned with 50 demonstrations per task, and `ReKep` was even given manual ground-truth keypoints. Despite using **zero task-specific training**, **Ours** outperforms all baselines across every task—achieving 14/20 on Block Stacking with 85% completion, 11/20 on Table Organization, and 14/20 on Object Stowing.

The gap becomes even more dramatic under **external disturbances**, shown in the bar chart for **Table III** on the bottom left: `OpenVLA-OFT` drops to **7%** average success and `π0` drops to **20%**, whereas **Ours reaches 63%**—a 43-percentage-point advantage.

Why? **Table IV** on the top right explains it: the Verification Agent achieves **90 to 100% failure identification** and **100% valid re-planning** across both dual-arm and multi-robot scenarios, successfully recovering from most physical disturbances."

### Slide 13 — Ablation Study: Contribution of Each Component
"Next, the authors conducted an ablation study across all six tasks, visualized by the failure-contribution heatmap in Figure 4 on the left. Each cell shows how many failures were directly caused by removing that specific component:
1. Removing the **Keypoint Perception Tool** causes a **catastrophic collapse**—0 out of 10 success on five of the six tasks—confirming that accurate physical grounding is the foundation of the system.
2. Removing the **Verification Agent** causes sharp drops on long-horizon tasks like *Food Preparation* and *Table Organization*, because minor errors accumulate and cascade.
3. Removing **Short-Term Memory** leads to ambiguous sub-operations—like trying to place an object without grasping it first—dropping *Food Preparation* to just 1 out of 10.
4. Finally, removing the **Long-Term Experience Pool** only slightly lowers success rate; its primary benefit is reducing VLM calls and improving consistency."

### Slide 14 — System Error Breakdown & Open Limitations
"To understand where the full system still fails, Figure 5 analyzes all **48 failure cases** recorded during deployment.

One bottleneck clearly dominates: **Keypoint Selection accounts for 60.4%** of all failures, because VLMs still struggle with precise 3D semantic localization under clutter or occlusion. The remaining errors come from hardware/sensor issues (`Others`, 16.7%), occasional Verification misjudgments (10.4%), IK/primitive generation failures (8.3%), and grasp slips (4.2%).

This naturally points to three promising future directions we can discuss in Q&A: integrating 3D-aware VLMs or tactile feedback to fix the 60% perception bottleneck, combining this closed-loop planner with learned dexterous low-level skills, and reducing VLM latency for faster dynamic tasks."

### Slide 15 — Summary & Take-Home Messages
"To wrap up, this paper demonstrates a practical, training-free recipe for robust multi-robot manipulation built on three pillars:
1. **Plan with DAGs** for parallel, heterogeneous multi-robot scheduling;
2. **Ground with Adaptive Tools** to connect VLM reasoning to 6-DoF physical actions; and
3. **Close the Loop** with visual verification and hierarchical recovery, boosting disturbance success rate from 20% to 63%.

Thank you all for listening! We'd be happy to take any questions."
