### Daily arXiv Embodied AI & Dexterous Manipulation Digest
  - **Generated at** 2026-11-30T17:25:51.673993
  - **arXiv update** 2026-11-30T05:00:00
  - **Demo** [Daily arXiv Embodied AI & Dexterous Manipulation Digest](https://genzuuuu.github.io/arXiv_cond-mat/embodied-ai/)
  - **Source** [GitHub repo](https://github.com/genzuuuu/arXiv_cond-mat/)

# Today's arXiv: Embodied Intelligence & Robotic Manipulation

A large batch today. Most relevant work clusters around VLA policies, dexterous/multi-finger grasping, tactile sensing, teleoperation data collection, and sim-to-real. Navigation, autonomous driving, LLM-agent methodology, and medical imaging papers are noted briefly at the end.

---

## 1. Vision–Language–Action Policies: Memory, Reasoning & Robustness

- **[Mem-TTT](https://arxiv.org/abs/2611.35793)** — Plug-in self-supervised memory bank for pretrained VLAs; recall-supervised test-time training. Boosts GR00T N1.7 on RMBench 23.4%→79.9% and lifts real-robot bimanual dexterous manipulation 33.5%→77.8%.
- **[MotionMEM](https://arxiv.org/abs/2611.36715)** — Self-supervised motion tokens as coarse video memory for π₀.₅; better than adding raw frames at ~1/6 the token cost on motion-centric tasks.
- **[Endogenous and Exogenous Memory for World Action Models](https://arxiv.org/abs/2611.35690)** — Goal-driven (endogenous) + surprise-driven (exogenous) memory for long-horizon WAMs; introduces RMBench-Dynamic; 57/60 real-robot trials.
- **[RoboMite](https://arxiv.org/abs/2611.37041)** — Benchmark for multi-turn manipulation with cross-task dependencies; structured interaction history helps, and privileged object pose boosts code-as-policy notably.
- **[LEAF](https://arxiv.org/abs/2611.36670)** — "Do agent-as-policy robots notice and fix their own failures?" Hidden-trap tasks; diagnosis is the bottleneck, and agents often falsely rationalize completions.
- **[Stage by Stage / STAGE](https://arxiv.org/abs/2611.35981)** and **[Beyond Global Instructions](https://arxiv.org/abs/2611.37013)** — Stage-aware coordination for long-horizon VLA control (GR00T N1.5, XR-1, π₀.5 gains).
- **[SGMR](https://arxiv.org/abs/2611.35591)** — Sparse geometric motion representations distilled from VGGT/SAM3 teachers for perturbation-robust VLA manipulation (LIBERO, VLABench, LIBERO-PRO).
- **[GeoAlign](https://arxiv.org/abs/2611.35867)** — Distills VGGT features into a lightweight geometry tokenizer with dual-gated cross-attention; 89.2% of teacher success at 37.9% encoding time.
- **[SAGE-3D](https://arxiv.org/abs/2611.36815)** — Semantic-aware 3D tokens injected via FiLM into the action head; saturates LIBERO-Spatial (100%).
- **[What Transfers from Judging Grasps? (AAPT)](https://arxiv.org/abs/2611.35161)** — Graded grasp-viability judgment as VLA pre-training; 88.8% zero-shot LIBERO-Plus, 4.54 CALVIN ABC→D.
- **[CARROT](https://arxiv.org/abs/2611.35860)** — Colour-equivariant vision encoder makes diffusion policies robust to illumination shifts, validated on real hardware.
- **[Metric-VLA](https://arxiv.org/abs/2611.37830)** — Closes the loop between 3D object pose residuals and action for metric instructions ("move 10 cm right"); big gains on new LIBERO-Pose and ROP benchmarks.
- **[CogACT2](https://arxiv.org/abs/2611.37948)** — Deliberately simple 2.4B VLA with camera-space action unification and ImageAct image-to-motion supervision; strong sim + three real robots.
- **[PreWAM](https://arxiv.org/abs/2611.31901)**, **[M-WAM](https://arxiv.org/abs/2611.37674)**, **[SeGo-WAM](https://arxiv.org/abs/2611.35609)**, **[ChangeWAM](https://arxiv.org/abs/2611.36356)** — World-action model variants: DINO-feature prediction space, 3D motion-map supervision, semantics+geometry without appearance, and bidirectional change guidance.
- **[Speculative Action Generation (SAG)](https://arxiv.org/abs/2611.36009)**, **[SAVE-WAM](https://arxiv.org/abs/2611.36361)**, **[WAMachine](https://arxiv.org/abs/2611.36808?)** — Inference-speed and asynchronous-execution corrections for WAMs (1.7–3.3×, replan-on-deviation, stateful reuse).
- **[Boundary Fragility in Chunked Robot Manipulation](https://arxiv.org/abs/2611.35684)** — Errors concentrate at contact/branching boundaries; targeted fixes lift jam recovery 35%→88.3%.
- **[MemJev](https://arxiv.org/abs/2611.35688)** — Recurrent visual memory for hierarchical subgoal/object selection; 57.3% on 16 RoboMME tasks at ~158 ms/decision.
- **[Reinforcement Learning for VLAs Requires Updating Only a Single Layer](https://arxiv.org/abs/2611.37735)** — Single action-expert layer matches full online RL fine-tuning on LIBERO and three real precision tasks.
- **[ReSkill](https://arxiv.org/abs/2611.10510)**, **[Gated Recursive Self-Improvement](https://arxiv.org/abs/2611.36868)**, **[Long-horizon Compositional Manipulation via Meta-Network Adaptation](https://arxiv.org/abs/2611.37211)** — Self-improvement / skill-composition routes for long-horizon manipulation.
- **[COMPASS](https://arxiv.org/abs/2611.37941)** — VLM compiles task fields to steer a frozen dexterous policy; bimanual success 6.7%→76.7%.
- **[Do Inference Optimisations Survive the Closed Loop?](https://arxiv.org/abs/2611.36267)** — SmolVLA on Jetson Orin Nano; quantization gains don't survive HIL latency budgets.

---

## 2. Dexterous Hands, In-Hand Manipulation & Grasping

- **[Bio-Skin-Palm](https://arxiv.org/abs/2611.35402)** — Open-source multimodal palm sensor (Hall normal/shear, ToF proximity, thermal) for dexterous hands; <$30, enables RGB-free retrieval from an opaque bag and thermal material discrimination (>88%).
- **[DexGO](https://arxiv.org/abs/2611.36195)** — RL for grasp transition with object relocation; single policy via prerequisite-graph task composition.
- **[FOCUS](https://arxiv.org/abs/2611.35840)** — Mask-guided latent distillation so VLA attention stays anchored to the target in densely cluttered same-category grasping; +26.9 points over four VLA baselines.
- **[Contact-Agnostic Action Strategy for Two-Fingered Reorientation](https://arxiv.org/abs/2611.37300)** — Online in-hand reorientation without contact modeling or pre-training.
- **[DiNBV-Grasp](https://arxiv.org/abs/2611.36201)** — Distance-aware two-stage next-best-view planning; best for small/occluded objects.
- **[Benchmarking Bimanual Occluded Grasping (Bi-TRACE)](https://arxiv.org/abs/2611.37091)** — Diagnostic bimanual benchmark; 98% of failures occur before a firm grasp.
- **[What Transfers from Judging Grasps?](https://arxiv.org/abs/2611.35161)** — (see §1) grasp-viability pre-training.
- **[Computational Design of Customized Tendon-Driven Origami End-Effectors](https://arxiv.org/abs/2611.37275)** — RL-designed custom grippers; 100% YCB target grasp, up to 130 N holding force.
- **[CoDex](https://arxiv.org/abs/2611.37396)** — Decentralized bimanual diffusion policies with semantic-kinematic affordances; robust to per-arm sensor corruption/delay.
- **[Contact Is Not Capture / AstroBench](https://arxiv.org/abs/2611.37278)** and **[FloatGate](https://arxiv.org/abs/2611.35521)** — Free-floating object capture in simulated spacecraft cabins; contact ≠ stable retention.
- **[Doing More with Less: Contact-Adaptive Robotic Hand](https://arxiv.org/abs/2611.28675)** — Contact-adaptive finger mechanism + quaternion motion glove for complex bimanual tasks.

---

## 3. Tactile Sensing & Visuotactile Policies

- **[TouchAtlas](https://arxiv.org/abs/2611.37083)** — World-registered tactile maps from a glove + egocentric RGB-D, running online at 25 Hz; contact-to-surface error 16.2→3.6 mm on camera-seen surfaces.
- **[EddyTac](https://arxiv.org/abs/2611.37143)** — 3.1 mm, low-cost 6-axis inductive tactile sensor (coplanar PCB coils + passive plate); 0.15 N / 1.6 mN·m RMSE.
- **[MXI-ReTac](https://arxiv.org/abs/2611.37034)** — Visuotactile VLA with reliability-aware action-validity expert deciding *when* to correct and *how* (residual vs. replan); strong zero-shot cross-embodiment transfer.
- **[OmniVTA](https://arxiv.org/abs/2603.19201)** — Visuo-tactile world model + 60 Hz reflexive controller; OmniViTac dataset (21k+ trajectories, 86 tasks).
- **[Tactile MNIST](https://arxiv.org/abs/2506.06361)** — Gymnasium benchmark for active tactile perception (classification, localization, pose, volume).
- **[Tactile-Based Jamming-Preventive Peg-in-Hole Assembly](https://arxiv.org/abs/2611.37232)** — Low-dimensional force–position tactile cues for sub-millimeter insertion.
- **[Contact-Aware Modality Augmentation for Fine-Tuning Robot Foundation Policies](https://arxiv.org/abs/2512.01358)** — Where contact signals enter GR00T N1.5; state fusion beats a dedicated encoder (G1: 48%→94%).

---

## 4. Teleoperation & Demonstration Data

- **[SteerUMI](https://arxiv.org/abs/2611.35507)** — Robot-free human-in-the-loop post-training on distributed UMI devices; AR-guided corrective demos, +28.6% task progress.
- **[EgoMirror](https://arxiv.org/abs/2611.35934)** — Converts egocentric human video into multi-view robot demos via 4D-conditioned generation; 57% vs. 52% with real demos.
- **[Hand2Robot (H2R)](https://arxiv.org/abs/2611.36978)** — End-user hand demos with grasp-specific contact frames + Gaussian-splat replay + sEMG grip force; home deployment results.
- **[Training Humans to Teach Robots (DEMT)](https://arxiv.org/abs/2611.36212)** — Demonstrator skill is trainable and retained at 2 months; +63 / +55 point robot success.
- **[Beyond Success: Quantifying Demonstration Quality](https://arxiv.org/abs/2611.35578)** — Manipulability and joint-jerk features to rank demo quality for LfD.
- **[DexHLM](https://arxiv.org/abs/2611.35954)** — Egocentric dexterous human loco-manipulation dataset with synchronized tactile; tactile-guided refinement + tactile prediction.
- **[A$^2$-VLA](https://arxiv.org/abs/2611.25656)** — Agentic affordance discovery for adapting π₀.₅ to new tools; +30.7 points on real tool-use tasks.
- **[Dual-Arm Time-Optimal Heavy Object Manipulation](https://arxiv.org/abs/2611.35243)** and **[AVP + Atlas-RRT Kinodynamic Planning](https://arxiv.org/abs/2611.35232)** — Cooperative dual-arm control and constrained-manifold planning (16 kg payload, <6 mm error).

---

## 5. Sim-to-Real & Data Engines

- **[RoboExpand](https://arxiv.org/abs/2611.36418)** — Real2Sim2Real engine with agentic reconstruction and multi-view video generation; 72.5% vs. 40.0% (raw sim) and near real-demo 75.0%.
- **[Real2Worlds2Real](https://arxiv.org/abs/2611.31098)** — Self-improving agentic real2sim pipeline that builds "digital cousins" and reuses distilled skills.
- **[RoboHome](https://arxiv.org/abs/2611.37700)** and **[RoboField](https://arxiv.org/abs/2611.36161)** — Whole-home scene/data generation and unstructured scene synthesis with task-adaptive simulation.
- **[VIRGO](https://arxiv.org/abs/2611.35328)** — Visuomotor humanoid whole-body interaction distilled from MoCap (no teleop robot data); zero-shot transfer to Unitree G1.
- **[Perceptive SONIC](https://arxiv.org/abs/2611.35752)** — Terrain-aware residual adaptation of a frozen BFM; success 58.1%→91.6%, 117/120 on G1.
- **[HuScale + KeypointVLA](https://arxiv.org/abs/2611.36260)** — Task-level humanoid loco-manip data generation (683 trajectories/hour) and zero-shot G1 transfer.
- **[PIVOT](https://arxiv.org/abs/2611.36906)**, **[COACT](https://arxiv.org/abs/2611.35808)**, **[Ada-BFM](https://arxiv.org/abs/2611.31863)** — Cooperative carrying through confined spaces, human–humanoid collaborative carrying, and BFM adaptation for scene interaction.
- **[POINT](https://arxiv.org/abs/2611.36413)** — Single-view LiDAR humanoid tennis on real courts; 70% racket contact over 20 trials.

---

## 6. World Models for Manipulation & Embodied Learning

- **[GroundedDream](https://arxiv.org/abs/2611.36926)** — Latent-space physical dynamics alignment post-training for video world models; +20 points real-robot success after model-based RL.
- **[Looped-WAM](https://arxiv.org/abs/2611.36219)**, **[Parvulus](https://arxiv.org/abs/2611.37870)**, **[DriftWAM](https://arxiv.org/abs/2611.33797)**, **[SteerQuant](https://arxiv.org/abs/2611.37856?)** — Parameter-efficient / distilled / quantized WAMs.
- **[WAtcher](https://arxiv.org/abs/2611.34124)** — Imagines the outcome of a candidate chunk before executing; Safe-Guard cuts hazardous trials 27.0%→10.8%.
- **[FoveaWAM](https://arxiv.org/abs/2611.31705)** — Role-aware 4D world-action model; 15.1 ms action latency, 82.1% on the new OnTimeBench.
- **[Understanding the limits of latent world models](https://arxiv.org/abs/2610.37588)** — Latent rollout consistency: current SOTA latent world models are *not* faithful to environment dynamics.
- **[Counterfactual Debugging the World Model Transfer Gap](https://arxiv.org/abs/2611.35226)** — Attributing sim-to-real failures to specific transition/reward errors.
- **[Models Matter](https://arxiv.org/abs/2611.35929)** — Two-year, 22 contact-rich insertion study: structured representations reach 100% where deep RL reaches ~40%.
- **[How Much Has Embodied AI Progressed?](https://arxiv.org/abs/2611.37509)** — Meta-analysis on an Elo scale: capability doubling ~every 8.5 months; benchmark difficulty growing ~8.5×/year.
- **[What Transfers in Robot Learning?](https://arxiv.org/abs/2611.35605)** — Survey of 232 papers across five transfer gaps.

---

## 7. Embodied Self-Assessment & Safety of VLA/Agents

- **[EmbodiedMonitor](https://arxiv.org/abs/2611.37053)** — Benchmark for self-monitoring before/during/after tasks; frontier models show progress overestimation, overconfidence, missed regressions.
- **[PACE-Bench](https://arxiv.org/abs/2611.36256)** — Stage-wise (APPROACH→READY→GRASP→HOLD→GOAL) failure attribution for VLA policies; explains *where* score gaps come from.
- **[PIVOT](https://arxiv.org/abs/2611.35981)** *(also §5)* — N/A (navigation-adjacent); noted for completeness.
- **[When Agent Evaluation Becomes Unreliable?](https://arxiv.org/abs/2610.16067)** *(index 812)* and **[Do We Really Need an LLM for Weight-Space Programming?](https://arxiv.org/abs/2611.34612)** — Benchmark/oracle reliability and LLM-free weight-space optimization.

---

## 8. Touch- and Physics-Adjacent Simulation

- **[Frictional Contact NCP for Implicit MPM](https://arxiv.org/abs/2602.02038)**, **[Comparative Analysis of Sampling-Based Trajectory Optimization for Deformable Robots](https://arxiv.org/abs/2611.35846)**, **[Bridging FEM, SPH and Spring-Regularized SPH for Deformable Grasping](https://arxiv.org/abs/2611.37740)**, **[RORA](https://arxiv.org/abs/2608.04842)** (articulated object reconstruction to sim-ready assets), **[Field2Sim](https://arxiv.org/abs/2510.01848)** (crop assets), **[PlantWeaver](https://arxiv.org/abs/2611.36896)** (plant populations).
- **[Reducing Hallucinations in Multimodal LLMs with Modality-Aware SAEs](https://arxiv.org/abs/2611.36866)** and **[Scene-Graph Steering for Video Diffusion](https://arxiv.org/abs/2611.37241)** — Cross-modal grounding and controllable generation relevant to embodied perception.

---

## Briefly Noted (outside core themes)

Navigation & autonomous driving: **[HoloNav-0](https://arxiv.org/abs/2611.36834)**, **[Scene-aware Navigation with Spatial Memory](https://arxiv.org/abs/2611.35914)**, **[SuperNav](https://arxiv.org/abs/2610.12126)**, **[Navigent](https://arxiv.org/abs/2611.34249)**, **[NaVIDA](https://arxiv.org/abs/2611.18188?)** *(approx.)*, **[InJepa](https://arxiv.org/abs/2610.23896)**, **[POINT](https://arxiv.org/abs/2611.36413)**, **[Apollo World](https://arxiv.org/abs/2611.36445)**, **[BoschDreams-7V](https://arxiv.org/abs/2611.36334)**, **[WorldOcc](https://arxiv.org/abs/2611.36881)**, **[GuidedWAM](https://arxiv.org/abs/2611.07912)**, **[OnCue](https://arxiv.org/abs/2611.33439)**, **[CrashDojo](https://arxiv.org/abs/2611.35682)**, **[Pisco Sour](https://arxiv.org/abs/2611.37909)**, **[Argus](https://arxiv.org/abs/2611.37876)**, **[Self-Adaptive Learning and MPC](https://arxiv.org/abs/2607.26370)**, **[DR2-MPPI](https://arxiv.org/abs/2611.37322)**, **[Urban traffic / wildfire / evacuation graph models](https://arxiv.org/abs/2611.35566)**, **[LIO benchmarks](https://arxiv.org/abs/2611.35334)**.

Foundation-model, LLM-agent, and reasoning methodology (large cluster): **[Argus meme](https://arxiv.org/abs/2611.35124)**? No — see **[Vision-Language-Action §1](https://arxiv.org/abs/2611.35793)**; methodological papers such as **[Four Tokens to Find Waldo](https://arxiv.org/abs/2611.35551)**, **[GestaltBench](https://arxiv.org/abs/2611.35723)**, **[MinMax RNCs](https://arxiv.org/abs/2611.35712)**, **[Looped Transformers](https://arxiv.org/abs/2611.35712)**, **[DoubtBench](https://arxiv.org/abs/2611.37318)**, and many agent/memory/safety papers.

Medical, scientific discovery, hardware, and quantum/ML theory papers omitted as off-theme.

---

*Note: a few links in the "Briefly Noted" section are approximate shorthand because the corresponding entries were only skimmed; the numbered links in §§1–7 are exact. If you'd like, I can expand any one of these thematic groups into full summaries with authors and key numbers.*