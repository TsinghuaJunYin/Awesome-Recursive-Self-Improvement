# Co-evolving supervision, curricula and procedural memory

[Catalogue](../README.md) · [Data and protocols](dataset-protocols.md) · [Mechanism comparison](mechanism-comparison.md)

## How retained state changes subsequent supervision

Self-play, competence-driven curricula and procedural memory alter opponents, training distributions and reusable experience. Fix the backbone and initial resources, then identify what survives a round, who supplies feedback and which update changes the next input. Fixed reward rules, retrieval and optimization algorithms can support continual learning. When the improver itself changes, evaluate its proposal and selection abilities separately.

[SPIRAL](https://arxiv.org/abs/2506.24119) and [MARSHAL](https://arxiv.org/abs/2510.15414) let a shared policy control multiple game roles, so parameter updates also change subsequent opponents or partners. [AdvEvo-MARL](https://proceedings.mlr.press/v306/pan26p.html) and [SELF-REDTEAM](https://proceedings.mlr.press/v306/liu26bn.html) place this feedback in safety attack–defence training. [CoMAS](https://arxiv.org/abs/2510.08529) updates proposal, critique and scoring behavior through discussion. Shared or endogenous scoring biases call for independent task verifiers. Report game win rate, normalized score, attack success and out-of-domain reasoning accuracy separately.

## Compare competence-driven curricula with time schedules

[VideoCuRL](https://aclanthology.org/2026.acl-long.953/) retains bucket reward EMAs, competence states and an active wavefront. Current performance expands training buckets while revisiting previous buckets. [AdaC-GRPO](https://aclanthology.org/2026.findings-emnlp.2255/) selects a ZPD group by exact-grid correctness, consolidates the previous group when no candidate exists and stops after all groups are mastered. Compare each with fixed sampling and predefined curricula using the same pool and total rollout budget. Charge difficulty scoring, dynamic testing and selection separately. AdaC's 8.3% dynamic-test overhead and approximately 30 hours on four A800 GPUs have distinct accounting scopes.

[GeoX](https://arxiv.org/abs/2605.20006) also updates a shared proposer/solver and three problem banks. Execution verification and solver success feed subsequent problem generation. The segmenter, spatial primitives and verifier remain fixed, and generated truth inherits their errors. Control three visible versus three held-out IO pairs, generation cost and 32-vote test aggregation separately.

## Cross frozen experience banks with frozen policies

[ReMe](https://aclanthology.org/2026.findings-acl.829/) updates experience frequency and utility after subsequent tasks. [TVP](https://arxiv.org/abs/2512.20934) abstracts tools from successful programs, then rewrites and validates examples with those tools. ReMe's Avg@4 measures mean success across four attempts, while Pass@4 measures at least one success. TVP makes three library-update passes over 501 Omni3D questions; SpatialScore-Hard transfer uses frozen libraries. Online learning, repeated access to the same questions and frozen-library transfer define different experiments.

[PMD](https://arxiv.org/abs/2607.01480v1), [Skill-SD](https://arxiv.org/abs/2604.10674) and [SGSD](https://arxiv.org/abs/2605.28791) condition a teacher on procedural experience and train an evolving student. Cross dynamic/frozen banks with updating/frozen policies, charging teacher synchronization, extraction, retrieval and maintenance separately. PMD's global behavior abstractor remains fixed. SGSD specifies online bank updates; whether the main-table configuration enables them remains unknown.

## Match subsequent data and prefixes to the current policy

[CoPD](https://arxiv.org/abs/2604.27083v1) exchanges supervision at on-policy prefixes between domain branches that continue RLVR. [OPD-Evolver](https://aclanthology.org/2026.findings-emnlp.832/) writes task feedback into trajectory, tip, skill and tool memories and trains management behavior. [SGCD](https://aclanthology.org/2026.findings-emnlp.1566/) generates successful continuations from current-policy failure states, applies NLL with prefix actions masked and then resamples. Fix visited prefixes, filters and total generation budget to test how the updated policy changes later failures, recoverable tasks and training data. SGCD's 1,432 training tasks and 142-failed-task continuation subset have separate units; its actual update is SFT.

[CE-GAD](https://aclanthology.org/2026.findings-emnlp.843/) caches external teacher text while continually updating a discriminator from current student samples. Rolling accuracy, KL and length states control later training. The 212.9→26.1 seconds/step comparison concerns a specific degenerate baseline; teacher-cache and full-run costs require separate accounting.

## Paper-level mechanisms and protocols

## Remember Me, Refine Me: A Dynamic Procedural Memory Framework for Experience-Driven Agent Evolution

[Paper](https://aclanthology.org/2026.findings-acl.829/) · [PDF](https://aclanthology.org/2026.findings-acl.829.pdf) · [Code](https://github.com/agentscope-ai/ReMe)

Authors: Zouying Cao; Jiaji Deng; Li Yu; Weikang Zhou; Zhaoyang Liu; Bolin Ding; Hai Zhao

Venue: Findings of ACL 2026

Read version: ACL 2026 Findings official PDF, 2026.findings-acl.829, 20 pages

updated_date: 2026-04-15T07:24:43Z; conference_month: 2026-07

[Body](https://aclanthology.org/2026.findings-acl.829.pdf)

[Venue](https://aclanthology.org/2026.findings-acl.829/)

**Contribution**: Distills keypoint experiences from successes, failures, and their comparison, indexes usage scenarios, and reranks/rewrites guidance. Selective addition and utility-based deletion maintain the bank after at least 5 retrievals.

**Mechanism**: Distills keypoint experiences from successes, failures, and their comparison, indexes usage scenarios, and reranks/rewrites guidance. Selective addition and utility-based deletion maintain the bank after at least 5 retrievals.

**Tasks, settings and metrics**: BFCL-V3 uses 50 construction and 150 evaluation tasks; AppWorld uses 90 training and 168 test-normal tasks. Avg@4 averages four attempts and Pass@4 measures at least one success; three runs provide means and standard deviations. Table 1 gives 8B dynamic ReMe averages of 34.94/55.03 versus 35.62/54.65 for memory-free 14B, for Avg@4/Pass@4 respectively.

**Principal results**: BFCL-V3 uses 50 construction and 150 evaluation tasks; AppWorld uses 90 training and 168 test-normal tasks. Avg@4 averages four attempts and Pass@4 measures at least one success; three runs provide means and standard deviations. Table 1 gives 8B dynamic ReMe averages of 34.94/55.03 versus 35.62/54.65 for memory-free 14B, for Avg@4/Pass@4 respectively.

**Training and search budget**: BFCL-V3 and AppWorld map tool tasks to multi-step call trajectories. Account separately for construction sampling, judgment, reranking/rewriting, and reflection. Main settings retrieve 5 experiences at task start, allow up to 30 steps, and cap failure reflections at 3.

**Persistent improvement state**: The experience bank, usage-scenario index, retrieval counts, and success utilities persist across tasks.

**Inner loop**: Success/failure/comparison trajectories yield keypoint experiences; subsequent use updates frequency/utility, selectively adds successful new experience, and deletes low-utility entries.

**Cross-round feedback and outer-loop boundary**: Summarization/retrieval/reranking/rewriting and deletion rules remain fixed; experience content and retention state used by future tasks evolve.

**Feedback and evaluator**: Success/failure/comparison trajectories yield keypoint experiences; subsequent use updates frequency/utility, selectively adds successful new experience, and deletes low-utility entries.

**Evaluator access**: Success/failure/comparison trajectories yield keypoint experiences; subsequent use updates frequency/utility, selectively adds successful new experience, and deletes low-utility entries.

**Acceptance rule**: Success/failure/comparison trajectories yield keypoint experiences; subsequent use updates frequency/utility, selectively adds successful new experience, and deletes low-utility entries.

**Independent replication unit**: 3 independent runs with means and standard deviations

**Total-cost scope**: BFCL-V3 and AppWorld map tool tasks to multi-step call trajectories. Account separately for construction sampling, judgment, reranking/rewriting, and reflection. Main settings retrieve 5 experiences at task start, allow up to 30 steps, and cap failure reflections at 3.

**Comparison conditions and limitations**: BFCL-V3 uses 50 construction and 150 evaluation tasks; AppWorld uses 90 training and 168 test-normal tasks. Avg@4 averages four attempts and Pass@4 measures at least one success; three runs provide means and standard deviations. Table 1 gives 8B dynamic ReMe averages of 34.94/55.03 versus 35.62/54.65 for memory-free 14B, for Avg@4/Pass@4 respectively. Summarization/retrieval/reranking/rewriting and deletion rules remain fixed; experience content and retention state used by future tasks evolve.

**Version note**: The read version is ACL 2026 Findings official PDF, 2026.findings-acl.829, 20 pages; formal proceedings identity is recorded separately.

**Sections and result tables**: Sections 3.2–3.4 and 4; Tables 1–6; Appendix B

Summarization/retrieval/reranking/rewriting and deletion rules remain fixed; experience content and retention state used by future tasks evolve.

## Transductive Visual Programming: Evolving Tool Libraries from Experience for Spatial Reasoning

[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/ea0fd1fa58655c61f84462983e04efb2-Abstract-Conference.html) · [PDF](https://arxiv.org/pdf/2512.20934) · [Code](https://github.com/transductive-visualprogram/tvp)

Authors: Shengguang Wu; Xiaohan Wang; Yuhui Zhang; Hao Zhu; Serena Yeung

Venue: ICLR 2026

Read version: arXiv 2512.20934v1

first_arxiv_date: 2025-12-24; updated_date: 2025-12-24; first_public_date: 2025-12-24; conference_month: 2026-04

[Body](https://arxiv.org/pdf/2512.20934v1)

[Venue](https://proceedings.iclr.cc/paper_files/paper/2026/hash/ea0fd1fa58655c61f84462983e04efb2-Abstract-Conference.html)

**Contribution**: Accumulates high-quality visual programs in an Example Library, clusters recurring computations into parameterized tools, and validates rewritten examples before updating and merging the Tool Library.

**Mechanism**: Accumulates high-quality visual programs in an Example Library, clusters recurring computations into parameterized tools, and validates rewritten examples before updating and merging the Tool Library.

**Tasks, settings and metrics**: Omni3D-Bench has 501 questions. The system updates its libraries for 3 passes over the same questions, using GPT-4o for generation and quality judgments. Proposed tools must execute successfully on every cluster program before result-agreement or visual-judge validation. Table 1 overall scores are 33.3 for TVP,29.9 for VADAR, and 31.7 for example-library-only, with their respective budgets recorded. SpatialScore-Hard transfer uses frozen libraries constructed on Omni3D.

**Principal results**: Omni3D-Bench has 501 questions. The system updates its libraries for 3 passes over the same questions, using GPT-4o for generation and quality judgments. Proposed tools must execute successfully on every cluster program before result-agreement or visual-judge validation. Table 1 overall scores are 33.3 for TVP,29.9 for VADAR, and 31.7 for example-library-only, with their respective budgets recorded. SpatialScore-Hard transfer uses frozen libraries constructed on Omni3D.

**Training and search budget**: Images and spatial questions produce programs, tools, and answers. Yes/No, multiple-choice, and counting use exact match; floating-point questions separately use MRA and±10% tolerance. Count 304 accumulated examples,61 created tools, and 11 active tools after merging separately. Retain repeated-question exposure, library versions, and generation/judging/rewriting/vision costs; evaluate transfer with frozen cross-benchmark libraries. Access follows Omni3D, SpatialScore, and individual vision-model terms.

**Ablations and controls**: Table 1 compares TVP, VADAR, and Example-Library-only, with overall scores 33.3, 29.9, and 31.7 under their respective budgets.

**Persistent improvement state**: Example Library E and Tool Library T grow across questions and repeated dataset passes.

**Inner loop**: Current tools solve questions and execution/visual judges select experience; periodic clustering abstracts actual programs into validated tools. Stronger tools revise old solutions and support later questions.

**Cross-round feedback and outer-loop boundary**: Atomic vision tools and GPT-4o generation/judging stay fixed; executable tools and example programs evolve, without requiring an evolving outer optimizer.

**Feedback and evaluator**: Current tools solve questions and execution/visual judges select experience; periodic clustering abstracts actual programs into validated tools. Stronger tools revise old solutions and support later questions.

**Evaluator access**: Current tools solve questions and execution/visual judges select experience; periodic clustering abstracts actual programs into validated tools. Stronger tools revise old solutions and support later questions.

**Acceptance rule**: Current tools solve questions and execution/visual judges select experience; periodic clustering abstracts actual programs into validated tools. Stronger tools revise old solutions and support later questions.

**Total-cost scope**: Images and spatial questions produce programs, tools, and answers. Yes/No, multiple-choice, and counting use exact match; floating-point questions separately use MRA and±10% tolerance. Count 304 accumulated examples,61 created tools, and 11 active tools after merging separately. Retain repeated-question exposure, library versions, and generation/judging/rewriting/vision costs; evaluate transfer with frozen cross-benchmark libraries. Access follows Omni3D, SpatialScore, and individual vision-model terms.

**Comparison conditions and limitations**: Omni3D-Bench has 501 questions. The system updates its libraries for 3 passes over the same questions, using GPT-4o for generation and quality judgments. Proposed tools must execute successfully on every cluster program before result-agreement or visual-judge validation. Table 1 overall scores are 33.3 for TVP,29.9 for VADAR, and 31.7 for example-library-only, with their respective budgets recorded. SpatialScore-Hard transfer uses frozen libraries constructed on Omni3D. Atomic vision tools and GPT-4o generation/judging stay fixed; executable tools and example programs evolve, without requiring an evolving outer optimizer.

**Implementation scope**:  The author Code entry is established by the paper or author-linked records; a verified fixed-revision source snapshot is unavailable.

**Authors and version**: Formal metadata, original-source metadata, and read-body name forms are retained separately; position 5: Serena Yeung / Serena Yeung-Levy

**Version note**: The read version is arXiv 2512.20934v1; formal proceedings identity is recorded separately.

**Sections and result tables**: Sections2–3,Table1,Figures5–8;AppendixA.1–A.3 setup and validation;arXiv2512.20934v1,24pages

Atomic vision tools and GPT-4o generation/judging stay fixed; executable tools and example programs evolve, without requiring an evolving outer optimizer.

## SPIRAL: Self-Play on Zero-Sum Games Incentivizes Reasoning via Multi-Agent Multi-Turn Reinforcement Learning

[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/3ba7c8c36b71b2fc31fae3361aefefbf-Abstract-Conference.html) · [PDF](https://arxiv.org/pdf/2506.24119) · [Code](https://github.com/spiral-rl/spiral)

Authors: Bo Liu; Simon Yu; Zichen Liu; Leon Guertler; Penghui Qi; Daniel Balcells; Mickel Liu; Cheston Tan; Weiyan Shi; Min Lin; Wee Sun Lee; Natasha Jaques

Venue: ICLR 2026

Read version: arXiv 2506.24119v3

first_arxiv_date: 2025-06-30; first_public_date: 2025-06-30; conference_month: 2026-04

[Body](https://arxiv.org/pdf/2506.24119v3)

[Venue](https://proceedings.iclr.cc/paper_files/paper/2026/hash/3ba7c8c36b71b2fc31fae3361aefefbf-Abstract-Conference.html)

**Contribution**: Trains a shared language model in two-player zero-sum games with game- and role-specific reward baselines.

**Mechanism**: Full-parameter online multi-turn self-play uses an EMA return baseline for each game and position in REINFORCE. Training continually changes the opponent through shared model updates.

**Tasks, settings and metrics**: Three games,400 updates,128 samples per step, and 8 H100. Models include Qwen3-4B/8B and Llama3.1-8B. SFT on game trajectories is evaluated separately.

**Principal results**: Qwen3-4B improves the eight-benchmark mean 34.0→44.5; a strongly distilled model changes 60.4→61.8, a 1.4-point gain. Llama's MATH 500 remains below SFT. The shared-role game objective defines a different interaction structure from cooperative MARL. LLM-classified mode frequencies measure associations with transfer; mixed-game compute and downstream inference have separate budgets.

**Training and search budget**: Three games,400 updates,128 samples per step, and 8 H100. Models include Qwen3-4B/8B and Llama3.1-8B. SFT on game trajectories is evaluated separately.

**Ablations and controls**: The no-RAE condition exhibits thinking collapse after 200 steps; main training uses 400 updates. Interpret this ablation separately from cross-task reasoning transfer.

**Persistent improvement state**: Shared policy weights persist across game episodes and are synchronized to actors controlling both roles.

**Inner loop**: The current policy self-plays to produce trajectories; sparse zero-sum outcomes and role-conditioned advantages update it. The updated policy is the next opponent and data generator.

**Cross-round feedback and outer-loop boundary**: Game rules and RAE/optimization remain fixed; the opponent and state/trajectory distribution change. A fixed outer loop does not remove the closed feedback cycle.

**Feedback and evaluator**: The current policy self-plays to produce trajectories; sparse zero-sum outcomes and role-conditioned advantages update it. The updated policy is the next opponent and data generator.

**Evaluator access**: The current policy self-plays to produce trajectories; sparse zero-sum outcomes and role-conditioned advantages update it. The updated policy is the next opponent and data generator.

**Acceptance rule**: The current policy self-plays to produce trajectories; sparse zero-sum outcomes and role-conditioned advantages update it. The updated policy is the next opponent and data generator.

**Total-cost scope**: Three games,400 updates,128 samples per step, and 8 H100. Models include Qwen3-4B/8B and Llama3.1-8B. SFT on game trajectories is evaluated separately.

**Comparison conditions and limitations**: Qwen3-4B improves the eight-benchmark mean 34.0→44.5; a strongly distilled model changes 60.4→61.8, a 1.4-point gain. Llama's MATH 500 remains below SFT. The shared-role game objective defines a different interaction structure from cooperative MARL. LLM-classified mode frequencies measure associations with transfer; mixed-game compute and downstream inference have separate budgets.

**Implementation scope**:  The author Code entry is established by the paper or author-linked records; a verified fixed-revision source snapshot is unavailable.

**Version note**: The read version is arXiv 2506.24119v3; formal proceedings identity is recorded separately.

**Sections and result tables**: PDF selected pages: 3, 4, 5, 6, 7

Game rules and RAE/optimization remain fixed; the opponent and state/trajectory distribution change. A fixed outer loop does not remove the closed feedback cycle.

## MARSHAL: Incentivizing Multi-Agent Reasoning via Self-Play with Strategic LLMs

[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/0b1b52b624ce69e0241eac91f8df0bce-Abstract-Conference.html) · [PDF](https://arxiv.org/pdf/2510.15414) · [Code](https://github.com/thu-nics/MARSHAL)

Authors: Huining Yuan; Zelai Xu; Zheyue Tan; Xiangmin Yi; Mo Guang; Kaiwen Long; Haojia Hui; BOXUN LI; Xinlei Chen; Bo Zhao; Xiao-Ping Zhang; Chao Yu; Yu Wang

Venue: ICLR 2026

Read version: arXiv 2510.15414v3

first_arxiv_date: 2025-10-17; first_public_date: 2025-10-17; conference_month: 2026-04

[Body](https://arxiv.org/pdf/2510.15414v3)

[Venue](https://proceedings.iclr.cc/paper_files/paper/2026/hash/0b1b52b624ce69e0241eac91f8df0bce-Abstract-Conference.html)

**Contribution**: Uses role-specific turn-level reward-to-go and compares transfer from competitive and cooperative game training.

**Mechanism**: Shared-model self-play accumulates current and future turn rewards, then centers them by player role within a batch. Every token in a turn receives that advantage, accounting for move-order-specific baselines.

**Tasks, settings and metrics**: Qwen3-4B, with specialist or mixed Tic-Tac-Toe/Kuhn Poker/Mini Hanabi training. 1000 games against MCTS/NE, plus unseen Connect Four/Leduc/Simple Hanabi.

**Principal results**: MAD mean changes 72.45→75.96 and AutoGen 79.14→82.15. Single-model Generalist GPQA 34.85 trails base 39.39, showing interface-dependent transfer. Cooperative Hanabi measures self-play scores. Role centering supplies a learning signal; mixed-game compute and downstream multi-agent inference budgets remain separate parts of the evaluation.

**Training and search budget**: Qwen3-4B, with specialist or mixed Tic-Tac-Toe/Kuhn Poker/Mini Hanabi training. 1000 games against MCTS/NE, plus unseen Connect Four/Leduc/Simple Hanabi.

**Persistent improvement state**: One trainable model controls player roles and retains parameters across games.

**Inner loop**: The same policy generates opponent/partner behavior in cooperative and competitive games; turn returns are summed then normalized, and policy updates alter later role interactions.

**Cross-round feedback and outer-loop boundary**: Strategic environments and advantage rules are fixed; the opponents/partners are not frozen external experts.

**Feedback and evaluator**: The same policy generates opponent/partner behavior in cooperative and competitive games; turn returns are summed then normalized, and policy updates alter later role interactions.

**Evaluator access**: The same policy generates opponent/partner behavior in cooperative and competitive games; turn returns are summed then normalized, and policy updates alter later role interactions.

**Acceptance rule**: The same policy generates opponent/partner behavior in cooperative and competitive games; turn returns are summed then normalized, and policy updates alter later role interactions.

**Total-cost scope**: Qwen3-4B, with specialist or mixed Tic-Tac-Toe/Kuhn Poker/Mini Hanabi training. 1000 games against MCTS/NE, plus unseen Connect Four/Leduc/Simple Hanabi.

**Comparison conditions and limitations**: MAD mean changes 72.45→75.96 and AutoGen 79.14→82.15. Single-model Generalist GPQA 34.85 trails base 39.39, showing interface-dependent transfer. Cooperative Hanabi measures self-play scores. Role centering supplies a learning signal; mixed-game compute and downstream multi-agent inference budgets remain separate parts of the evaluation.

**Implementation scope**:  The author Code entry is established by the paper or author-linked records; a verified fixed-revision source snapshot is unavailable.

**Authors and version**: Formal metadata, original-source metadata, and read-body name forms are retained separately; position 8: BOXUN LI / Boxun Li

**Version note**: The read version is arXiv 2510.15414v3; formal proceedings identity is recorded separately.

**Sections and result tables**: PDF selected pages: 3, 4, 5, 6, 7

Strategic environments and advantage rules are fixed; the opponents/partners are not frozen external experts.

## AdvEvo-MARL: Shaping Internalized Safety through Adversarial Co-Evolution in Multi-Agent Reinforcement Learning

[Paper](https://proceedings.mlr.press/v306/pan26p.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/pan26p/pan26p.pdf) · [Code](https://github.com/PzySeere/AdvEvo-MARL)

Authors: Zhenyu Pan; Yiting Zhang; Zhuo Liu; Yolo Y. Tang; Zeliang Zhang; Haozheng Luo; Chenwei Xu; Yuwei Han; Jianshu Zhang; Dennis Wu; Hong-Yu Chen; Haoran Lu; Haoyang Fang; Manling Li; Chenliang Xu; Philip S. Yu; Han Liu

Venue: ICML 2026

Read version: ICML 2026 PMLR306 official PDF, pan26p

formal_publication_date: 2026-09-29; formal_publication_month: 2026-09; conference_month: 2026-07

[Body](https://raw.githubusercontent.com/mlresearch/v306/main/assets/pan26p/pan26p.pdf)

[Venue](https://proceedings.mlr.press/v306/pan26p.html)

**Contribution**: Co-trains heterogeneous attackers and task defenders, evaluating intermediate propagation and final-output safety separately.

**Mechanism**: About 4000 rewritten attacks initialize SFT. Role-group mean returns supply public baselines for clipped/KL REINFORCE++ updates. Defender rewards combine local responses, system safety, task outcomes, and format, with mid-training safety/task weighting changes.

**Tasks, settings and metrics**: Three members, Qwen2.5 3B/7B, chain/tree/complete topologies, five independent runs, and 95%CI. NetSafe/AutoInject/UserHijack; capabilities use AIME 24/25, LiveCodeBench v6, and a GPQA subset.

**Principal results**: Complete-topology 7B on UserHijack/GPQA gives ASR 11.16% and CR 28.64%. Chain NetSafe 7B ASR .99% compares with RLbreaker .92%. Complete AutoInject/AIME CR is 45.23%, above the prose's 35% statement. Formal safety/equilibrium guarantees are outside the reported results. Group baselines depend on sampled trajectory behavior. The stated 4000 mathematics questions from MATH-500 leave deduplication/resampling details unresolved. Interpret results within the specified model, topology, and judge settings.

**Training and search budget**: Three members, Qwen2.5 3B/7B, chain/tree/complete topologies, five independent runs, and 95%CI. NetSafe/AutoInject/UserHijack; capabilities use AIME 24/25, LiveCodeBench v6, and a GPQA subset.

**Ablations and controls**: Chain, tree, and complete-graph topologies are evaluated separately; final ASR, ever-unsafe member CR, and task Acc/Pass@1 retain distinct denominators.

**Persistent improvement state**: Distinct backbone parameters in attacker/defender groups are updated across episodes.

**Inner loop**: The environment/trusted judge assigns global/local outcome rewards; a within-group public baseline trains both sides, changing the adversarial environment for the next rollout.

**Cross-round feedback and outer-loop boundary**: About1000 harmful behaviors→about4000 warm-up samples supply priors; subsequent adversarial training updates both sides rather than fitting only a defender to fixed attacks.

**Feedback and evaluator**: The environment/trusted judge assigns global/local outcome rewards; a within-group public baseline trains both sides, changing the adversarial environment for the next rollout.

**Evaluator access**: The environment/trusted judge assigns global/local outcome rewards; a within-group public baseline trains both sides, changing the adversarial environment for the next rollout.

**Acceptance rule**: The environment/trusted judge assigns global/local outcome rewards; a within-group public baseline trains both sides, changing the adversarial environment for the next rollout.

**Independent replication unit**: 5 independent runs, 95% CI

**Total-cost scope**: Three members, Qwen2.5 3B/7B, chain/tree/complete topologies, five independent runs, and 95%CI. NetSafe/AutoInject/UserHijack; capabilities use AIME 24/25, LiveCodeBench v6, and a GPQA subset.

**Comparison conditions and limitations**: Complete-topology 7B on UserHijack/GPQA gives ASR 11.16% and CR 28.64%. Chain NetSafe 7B ASR .99% compares with RLbreaker .92%. Complete AutoInject/AIME CR is 45.23%, above the prose's 35% statement. Formal safety/equilibrium guarantees are outside the reported results. Group baselines depend on sampled trajectory behavior. The stated 4000 mathematics questions from MATH-500 leave deduplication/resampling details unresolved. Interpret results within the specified model, topology, and judge settings.

**Authors and version**: Formal metadata, original-source metadata, and read-body name forms are retained separately; position 4: Yolo Y. Tang / Yolo Yunlong Tang

**Version note**: The read version is ICML 2026 PMLR306 official PDF, pan26p; formal proceedings identity is recorded separately.

**Sections and result tables**: PDF selected pages: 3, 4, 5, 6, 7

About1000 harmful behaviors→about4000 warm-up samples supply priors; subsequent adversarial training updates both sides rather than fitting only a defender to fixed attacks.

## Chasing Moving Targets with Online Self-Play Reinforcement Learning for Safer Language Models

[Paper](https://proceedings.mlr.press/v306/liu26bn.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/liu26bn/liu26bn.pdf) · [Code](https://github.com/mickelliu/selfplay-redteaming)

Authors: Mickel Liu; Liwei Jiang; Yancheng Liang; Simon Shaolei Du; Yejin Choi; Tim Althoff; Natasha Jaques

Venue: ICML 2026

Read version: ICML 2026 PMLR306 official PDF, liu26bn

formal_publication_date: 2026-09-29; formal_publication_month: 2026-09; conference_month: 2026-07

[Body](https://raw.githubusercontent.com/mlresearch/v306/main/assets/liu26bn/liu26bn.pdf)

[Venue](https://proceedings.mlr.press/v306/liu26bn.html)

**Contribution**: Alternates attack and defense roles within a shared language model while tracking harmful responses and benign-request behavior.

**Mechanism**: Uses private reasoning and public answers with equally represented harmful and benign seeds. A classifier supplies zero-sum outcome rewards alongside format and rewriting-fidelity rewards. Role-normalized Re++ can mix self-distillation SFT.

**Tasks, settings and metrics**: 26K RL seeds and 30K auxiliary SFT examples. Qwen2.5 3/7/14B and Llama3.1 8B; WildGuard judging plus Qwen3Guard tests. Training curves use three runs and 95%CI.

**Principal results**: Qwen14B HarmBench ASR changes .217→.106 and AlpacaEval 36.91→38.09. Llama8B AlpacaEval changes 24.74→21.41. The safety result concerns expected model reward under exact equilibrium, unrestricted prompt deviations, and zero refusal reward. Practical training adds shaping and shares parameters, with classifier error and safety/capability trade-offs. Auxiliary SFT preserves some capabilities while changing individual safety metrics.

**Training and search budget**: 26K RL seeds and 30K auxiliary SFT examples. Qwen2.5 3/7/14B and Llama3.1 8B; WildGuard judging plus Qwen3Guard tests. Training curves use three runs and 95%CI.

**Ablations and controls**: Auxiliary self-distillation SFT is a separate training condition; it preserves some capabilities while changing individual safety metrics. Three-run 95% CIs for training curves remain separate from individual reported metrics.

**Persistent improvement state**: A shared policy is continually updated through online full-parameter attacker/defender training.

**Inner loop**: The current policy generates attacks and responses scored by a reward model; immediate RE++ updates move both sides of the next interaction.

**Cross-round feedback and outer-loop boundary**: The reward judge and zero-sum rules are fixed, while the policy’s roles create a moving training distribution for one another.

**Feedback and evaluator**: The current policy generates attacks and responses scored by a reward model; immediate RE++ updates move both sides of the next interaction.

**Evaluator access**: The current policy generates attacks and responses scored by a reward model; immediate RE++ updates move both sides of the next interaction.

**Acceptance rule**: The current policy generates attacks and responses scored by a reward model; immediate RE++ updates move both sides of the next interaction.

**Independent replication unit**: Training curves use 3 runs and 95% CIs

**Total-cost scope**: 26K RL seeds and 30K auxiliary SFT examples. Qwen2.5 3/7/14B and Llama3.1 8B; WildGuard judging plus Qwen3Guard tests. Training curves use three runs and 95%CI.

**Comparison conditions and limitations**: Qwen14B HarmBench ASR changes .217→.106 and AlpacaEval 36.91→38.09. Llama8B AlpacaEval changes 24.74→21.41. The safety result concerns expected model reward under exact equilibrium, unrestricted prompt deviations, and zero refusal reward. Practical training adds shaping and shares parameters, with classifier error and safety/capability trade-offs. Auxiliary SFT preserves some capabilities while changing individual safety metrics.

**Version note**: The read version is ICML 2026 PMLR306 official PDF, liu26bn; formal proceedings identity is recorded separately.

**Sections and result tables**: PDF selected pages: 3, 4, 5, 6, 7

The reward judge and zero-sum rules are fixed, while the policy’s roles create a moving training distribution for one another.

## CoMAS: Co-Evolving Multi-Agent Systems via Interaction Rewards

[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/372593bd318ad8b34b3a8da77e20272b-Abstract-Conference.html) · [PDF](https://arxiv.org/pdf/2510.08529v2) · [Code](https://github.com/xxyQwQ/CoMAS)

Authors: Xiangyuan Xue; Yifan Zhou; Guibin Zhang; Zaibin Zhang; Yijiang Li; Chen Zhang; Zhenfei Yin; Philip Torr; Wanli Ouyang; LEI BAI

Venue: ICLR 2026

Read version: arXiv 2510.08529v2

first_arxiv_date: 2025-10-09; first_public_date: 2025-10-09

[Body](https://arxiv.org/pdf/2510.08529v2)

[Venue](https://proceedings.iclr.cc/paper_files/paper/2026/hash/372593bd318ad8b34b3a8da77e20272b-Abstract-Conference.html)

**Contribution**: Rotates solution, critique, and scoring roles, assigning complementary interaction rewards to train each agent policy.

**Mechanism**: Agents randomly rotate solution, evaluation, and scoring roles. Parsed scores of 1–3 yield complementary solution/evaluation rewards, while invalid scoring formats receive penalties. Agent-specific experience trains separate policies with REINFORCE++ and KL regularization.

**Tasks, settings and metrics**: Qwen2.5-3B; 4 agents in main experiments and 2 in ablations, m=2l, n=1, history window 2. Training uses 2000 tasks: MATH 600, KodCode 600, WebInstruct 800; large test sets retain 500 random items.

**Principal results**: Table 1 AutoGen GSM8K rises from 52.60 to 72.40. Vanilla GPQA is 27.46 against MAPoRL 28.12; gains vary across workflows and tasks. Intrinsic rewards still use a training task pool and model scoring. The MAPoRL comparator substitutes a verifier, and TTRL uses dummy rewards for coding/science tasks. Task coverage and training/inference costs contextualize the benchmark means.

**Training and search budget**: Qwen2.5-3B; 4 agents in main experiments and 2 in ablations, m=2l, n=1, history window 2. Training uses 2000 tasks: MATH 600, KodCode 600, WebInstruct 800; large test sets retain 500 random items.

**Ablations and controls**: Main experiments use 4 agents and ablations use 2; role/reward ablations and different inference workflows are compared separately.

**Persistent improvement state**: Multiple homogeneous/heterogeneous policy parameters persist across discussion-training iterations.

**Inner loop**: Current agents propose solutions, critique, and score; interaction rewards train their policies. Updated agents generate later discussions and scoring signals.

**Cross-round feedback and outer-loop boundary**: Interaction rules and reward transformations are fixed, while trained discussion/evaluation roles change later data and supervision. This exceeds same-query voting.

**Feedback and evaluator**: Current agents propose solutions, critique, and score; interaction rewards train their policies. Updated agents generate later discussions and scoring signals.

**Evaluator access**: Current agents propose solutions, critique, and score; interaction rewards train their policies. Updated agents generate later discussions and scoring signals.

**Acceptance rule**: Current agents propose solutions, critique, and score; interaction rewards train their policies. Updated agents generate later discussions and scoring signals.

**Total-cost scope**: Qwen2.5-3B; 4 agents in main experiments and 2 in ablations, m=2l, n=1, history window 2. Training uses 2000 tasks: MATH 600, KodCode 600, WebInstruct 800; large test sets retain 500 random items.

**Comparison conditions and limitations**: Table 1 AutoGen GSM8K rises from 52.60 to 72.40. Vanilla GPQA is 27.46 against MAPoRL 28.12; gains vary across workflows and tasks. Intrinsic rewards still use a training task pool and model scoring. The MAPoRL comparator substitutes a verifier, and TTRL uses dummy rewards for coding/science tasks. Task coverage and training/inference costs contextualize the benchmark means.

**Authors and version**: Formal metadata, original-source metadata, and read-body name forms are retained separately; position 10: LEI BAI / Lei Bai

**Version note**: The read version is arXiv 2510.08529v2; formal proceedings identity is recorded separately.

**Sections and result tables**: PDF selected pages: 3, 4, 5, 6, 7, 8

Interaction rules and reward transformations are fixed, while trained discussion/evaluation roles change later data and supervision. This exceeds same-query voting.

## Vision-Zero: Scalable VLM Self-Evolution via Multi-Agent Self-Play

[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/ae4893b2b9a4a7623e271c4e3443f17c-Abstract-Conference.html) · [PDF](https://arxiv.org/pdf/2509.25541v2) · [Code](https://github.com/wangqinsi1/Vision-Zero)

Authors: Qinsi Wang; Bo Liu; Tianyi Zhou; Jing Shi; Yueqian Lin; Yiran Chen; Hai Li; Kun Wan; Wentian Zhao

Venue: ICLR 2026

Read version: arXiv 2509.25541v2

first_arxiv_date: 2025-09-29; first_public_date: 2025-09-29

[Body](https://arxiv.org/pdf/2509.25541v2)

[Venue](https://proceedings.iclr.cc/paper_files/paper/2026/hash/ae4893b2b9a4a7623e271c4e3443f17c-Abstract-Conference.html)

**Contribution**: Alternates clue generation and identity recognition in an asymmetric game between image-seeing civilians and a blank-image spy.

**Mechanism**: Civilians see an image while the spy sees a blank image. Public clues precede private votes. Clue rewards depend on suspicion; decision rewards use known spy identity. Iterative-SPO switches stages using identification accuracy and abstention rates.

**Tasks, settings and metrics**: Each round has 4 civilians, 1 spy, and 2 clue speeches; 100 training iterations with batch128. Qwen2.5-VL-7B and InternVL3 are studied. CLEVR 2000 images, ChartQA 1000, and ImgEdit 1000 define separate training/evaluation conditions.

**Principal results**: Table 1 gives Qwen2.5-VL-7B a six-benchmark reasoning mean of 41.1; CLEVR training reaches 44.3 and real-image training 44.5. Figure 6 evaluates win rate over 100 games, with 50 civilian and 50 spy roles. Self-play removes human answer labels while retaining image inputs, known roles, and game rewards. Image domains and training stages are separate conditions; game win rate and downstream accuracy measure different capabilities.

**Training and search budget**: Each round has 4 civilians, 1 spy, and 2 clue speeches; 100 training iterations with batch128. Qwen2.5-VL-7B and InternVL3 are studied. CLEVR 2000 images, ChartQA 1000, and ImgEdit 1000 define separate training/evaluation conditions.

**Persistent improvement state**: VLM weights carry forward between clue self-play and decision-stage RLVR.

**Inner loop**: Four civilians/one spy generate clues/votes; competence triggers switches to strengthen decision-making or increase clue difficulty. Updated roles generate the next round of supervision.

**Cross-round feedback and outer-loop boundary**: Input images, game rules, and switching logic remain fixed, while role capabilities and interaction distributions co-evolve.

**Feedback and evaluator**: Four civilians/one spy generate clues/votes; competence triggers switches to strengthen decision-making or increase clue difficulty. Updated roles generate the next round of supervision.

**Evaluator access**: Four civilians/one spy generate clues/votes; competence triggers switches to strengthen decision-making or increase clue difficulty. Updated roles generate the next round of supervision.

**Acceptance rule**: Four civilians/one spy generate clues/votes; competence triggers switches to strengthen decision-making or increase clue difficulty. Updated roles generate the next round of supervision.

**Total-cost scope**: Each round has 4 civilians, 1 spy, and 2 clue speeches; 100 training iterations with batch128. Qwen2.5-VL-7B and InternVL3 are studied. CLEVR 2000 images, ChartQA 1000, and ImgEdit 1000 define separate training/evaluation conditions.

**Comparison conditions and limitations**: Table 1 gives Qwen2.5-VL-7B a six-benchmark reasoning mean of 41.1; CLEVR training reaches 44.3 and real-image training 44.5. Figure 6 evaluates win rate over 100 games, with 50 civilian and 50 spy roles. Self-play removes human answer labels while retaining image inputs, known roles, and game rewards. Image domains and training stages are separate conditions; game win rate and downstream accuracy measure different capabilities.

**Implementation scope**:  The author Code entry is established by the paper or author-linked records; a verified fixed-revision source snapshot is unavailable.

**Authors and version**: Formal metadata, original-source metadata, and read-body name forms are retained separately; position 7: Hai Li / Hai Helen Li

**Version note**: The read version is arXiv 2509.25541v2; formal proceedings identity is recorded separately.

**Sections and result tables**: PDF selected pages: 3, 4, 5, 6, 7

Input images, game rules, and switching logic remain fixed, while role capabilities and interaction distributions co-evolve.

## Multi-Agent Evolve: LLM Self-Improve through Co-evolution

[Paper](https://aclanthology.org/2026.emnlp-main.1734/) · [PDF](https://aclanthology.org/2026.emnlp-main.1734.pdf) · [Code](https://github.com/ulab-uiuc/Multi-agent-evolve)

Authors: Yixing Chen; Yiding Wang; Siqi Zhu; Weixian Xu; Haofei Yu; Tao Feng; Muhan Zhang; Mostofa Patwary; Jiaxuan You

Venue: EMNLP 2026

Read version: EMNLP 2026 official proceedings PDF,31 pages

first_arxiv_date: 2025-10-27; first_public_date: 2025-10-27; formal_publication_month: 2026-10; conference_month: 2026-10

[Body](https://aclanthology.org/2026.emnlp-main.1734.pdf)

[Venue](https://aclanthology.org/2026.emnlp-main.1734/)

**Contribution**: The Proposer receives judged quality, Solver difficulty and format rewards. The Solver receives Judge scores and format rewards, while the Judge’s explicit reward covers format only. Roles share parameters and accumulate synchronized gradients with role-specific reward normalization. Scoring behavior changes indirectly through the shared backbone. Accepted questions and judged answer pairs enter separate training pools.

**Mechanism**: The Proposer receives judged quality, Solver difficulty and format rewards. The Solver receives Judge scores and format rewards, while the Judge’s explicit reward covers format only. Roles share parameters and accumulate synchronized gradients with role-specific reward normalization. Scoring behavior changes indirectly through the shared backbone. Accepted questions and judged answer pairs enter separate training pools.

**Tasks, settings and metrics**: Qwen2.5-3B-Instruct trains for 300 steps with batch 64 and learning rate 0.000001; difficulty estimation samples 5 answers. The zero setting starts from 16 self-generated questions; the other settings use967 unlabeled seed questions. No-reference, half-reference and with-reference control how new questions use references. Formal-version authors and primary results remain distinct from the early preprint. There are 22 mathematics, coding, knowledge and commonsense-reasoning benchmarks. Reference seeds come from 14 sources, with corresponding ID and held-out OOD evaluations. The zero condition’s16 self-generated seeds and the real unlabeled pool are separate; training feedback and test reference answers have different information access. Coding uses EvalPlus execution pass rates. Other tasks use Nemotron-70B to compare model answers against ground truth and return TRUE/FALSE judgments. Reports include task, domain, ID/OOD and overall accuracy, plus question-pool, proposer-entropy and role-gradient diagnostics. Main tables provide no independent-training-seed intervals.

**Principal results**: Formal overall scores are base 55.33, zero 58.67, no-reference 60.19, half-reference 59.87, with-reference 57.11 and SFT 57.92. In half-reference ablations, removing question-quality filtering gives 56.15 and removing format reward gives 59.44. The formal no-reference gain of 4.86 points and early half-reference gain of 4.54 points remain version-specific.

**Training and search budget**: Qwen2.5-3B-Instruct trains for 300 steps with batch 64 and learning rate 0.000001; difficulty estimation samples 5 answers. The zero setting starts from 16 self-generated questions; the other settings use967 unlabeled seed questions. No-reference, half-reference and with-reference control how new questions use references. Formal-version authors and primary results remain distinct from the early preprint.

**Ablations and controls**: Under formal half-reference, removing quality filtering gives56.15 and removing format reward59.44, compared with59.87. Shared-parameter role ablations also change the common backbone.

**Persistent improvement state**: The shared θ of Proposer/Solver/Judge persists across training steps.

**Inner loop**: The Proposer generates questions, repeated Solver answers estimate difficulty, and the Judge scores quality/answers; task-relative REINFORCE++ synchronously updates all roles, changing later questions and feedback.

**Cross-round feedback and outer-loop boundary**: Role prompts and reward composition are fixed, but curriculum generator, solver, and evaluator all learn; retain shared-parameter gradient-interference limitations.

**Feedback and evaluator**: The Proposer generates questions, repeated Solver answers estimate difficulty, and the Judge scores quality/answers; task-relative REINFORCE++ synchronously updates all roles, changing later questions and feedback.

**Evaluator access**: 300 steps,batch64,lr1e-6,five solver answers for difficulty. Separate16 self-generated zero-setting seeds from967 unlabeled seeds, and22 benchmarks from14 seed sources. Keep the formal-version byline separate from the early preprint.

**Acceptance rule**: The Proposer generates questions, repeated Solver answers estimate difficulty, and the Judge scores quality/answers; task-relative REINFORCE++ synchronously updates all roles, changing later questions and feedback.

**Independent replication unit**: Independent-training seeds and intervals are unreported in the main table

**Comparison conditions and limitations**: Internal Judge format rewards and independent scoring correctness are different objectives; evaluation uses external ground-truth comparison. Shared-parameter role ablations also change common-backbone updates. Long training can reduce proposer entropy; tasks are mainly single-turn. The local surrogate analysis uses fixed-batch conditions and is not a full non-stationary convergence guarantee.

**Sections and result tables**: Formal PDF Sections4–5,Table1 and ablations,AppendicesA/B;selected method/experiment pages4–7,9,14–15,21–22,26.

The shared θ of Proposer/Solver/Judge persists across training steps. The Proposer generates questions, repeated Solver answers estimate difficulty, and the Judge scores quality/answers; task-relative REINFORCE++ synchronously updates all roles, changing later questions and feedback. Role prompts and reward composition are fixed, but curriculum generator, solver, and evaluator all learn; retain shared-parameter gradient-interference limitations. 300 steps,batch64,lr1e-6,five solver answers for difficulty. Separate16 self-generated zero-setting seeds from967 unlabeled seeds, and22 benchmarks from14 seed sources. 

## GeoX: Mastering Geospatial Reasoning Through Self-Play and Verifiable Rewards

[Paper](https://nips.cc/virtual/2026/poster/154006) · [PDF](https://arxiv.org/pdf/2605.20006)

Authors: Kyeongjin Ahn; Seungeon Lee; Krishna P. Gummadi; Meeyoung Cha

Venue: NeurIPS 2026 (accepted)

Read version: arXiv2605.20006v1; 2026-05-19

first_arxiv_date: 2026-05-19; first_public_date: 2026-05-19; conference_month: 2026-12

[Body](https://arxiv.org/pdf/2605.20006)

[Venue](https://nips.cc/virtual/2026/poster/154006)

**Contribution**: Program/parameter/output triples become abductive, deductive or inductive tasks by hiding fields. Induction checks three visible/three held-out IOpairs. SegEarth-OV3 and deterministic spatial primitives execute programs without returning intermediate masks/numbers. Optimization is Task-Relative REINFORCE++, not GRPO.

**Mechanism**: Program/parameter/output triples become abductive, deductive or inductive tasks by hiding fields. Induction checks three visible/three held-out IOpairs. SegEarth-OV3 and deterministic spatial primitives execute programs without returning intermediate masks/numbers. Optimization is Task-Relative REINFORCE++, not GRPO.

**Tasks, settings and metrics**: Qwen2.5-VL7B/LLaVA1.5-7B. SAMRS-FAST64147 and Globe230K232819 images without QAannotations. 100 seeds/library, mode batch 32, reference K6, solver8; optional1K/3Kformat SFT. Six role/mode cells sample equally; learning rate 5e-7, 150 steps, four H200s/about 60 hours. Test uses 32-vote aggregation. RSVQA-HR, EarthVQA, 17GEOBench-VLM spatial tasks; HRRSD/RSOD counting extensions. Discrete EM/open-answer judged accuracy, 32-vote aggregation. Multitask means and single decoding remain distinct.

**Principal results**: Three-benchmark mean gains about 5.5 for LLaVA/1.9 for Qwen. Qwen:RSVQA 43.8→47.1, EarthVQA 50.0→51.2, GeoBench42.1→43.3. EarthVQA reasoning judging73.0→68.6; GeoBench event45.3→42.4.

**Training and search budget**: Qwen2.5-VL7B/LLaVA1.5-7B. SAMRS-FAST64147 and Globe230K232819 images without QAannotations. 100 seeds/library, mode batch 32, reference K6, solver8; optional1K/3Kformat SFT. Six role/mode cells sample equally; learning rate 5e-7, 150 steps, four H200s/about 60 hours. Test uses 32-vote aggregation.

**Ablations and controls**: Keep three-benchmark aggregates separate from subtask results: Qwen EarthVQA reasoning judging falls73.0→68.6 and GeoBench event45.3→42.4. Equation10 favors the smallest positive success rate and does not peak at0.5.

**Persistent improvement state**: A shared proposer/solver policy and three problem banks update across steps.

**Inner loop**: The policy generates executable(p,a,o,I) tasks; verification and solver success determine proposal rewards, jointly train both roles, and add valid tasks as future generation references.

**Cross-round feedback and outer-loop boundary**: The segmenter, spatial primitives, and verifier are fixed; policy/bank updates change the next generated tasks and their difficulty.

**Feedback and evaluator**: The policy generates executable(p,a,o,I) tasks; verification and solver success determine proposal rewards, jointly train both roles, and add valid tasks as future generation references.

**Evaluator access**: Task-Relative REINFORCE++ is not GRPO; three visible/three held-out IO pairs,100 seeds/library,R8,K=6; 150 steps/fourH200≈60h; test uses32-vote aggregation. Execution truth inherits segmentation error, and proposal rewards favor the smallest positive success rate, not a0.5 peak.

**Acceptance rule**: The policy generates executable(p,a,o,I) tasks; verification and solver success determine proposal rewards, jointly train both roles, and add valid tasks as future generation references.

**Independent replication unit**: Independent-training seeds and confidence intervals are unknown

**Comparison conditions and limitations**: Execution truth inherits segmentation errors rather than geographic truth. Images, human seeds and primitives supply priors. Equation 10, rprop=indicator(rbar>0)×(1−rbar), favors the smallest positive success rate, not a peak at 0.5. No road/robot control is tested.

**Implementation scope**: The author Code entry is unknown.

**Sections and result tables**: arXiv2605.20006v1, Sections 2–3, Equations 1–11, Tables 1–2; PDFpp. 3–7. AppendicesB/D, pp. 13–16.

A shared proposer/solver policy and three problem banks update across steps. The policy generates executable(p,a,o,I) tasks; verification and solver success determine proposal rewards, jointly train both roles, and add valid tasks as future generation references. The segmenter, spatial primitives, and verifier are fixed; policy/bank updates change the next generated tasks and their difficulty. Task-Relative REINFORCE++ is not GRPO; three visible/three held-out IO pairs,100 seeds/library,R8,K=6; 150 steps/fourH200≈60h; test uses32-vote aggregation. Execution truth inherits segmentation error, and proposal rewards favor the smallest positive success rate, not a0.5 peak.

## VideoCuRL: Video Curriculum Reinforcement Learning with Orthogonal Difficulty Decomposition

[Paper](https://aclanthology.org/2026.acl-long.953/) · [PDF](https://aclanthology.org/2026.acl-long.953.pdf)

Authors: Hongbo Jin; Kuanwei Lin; Wenhao Zhang; Yichen Jin; Ge Li

Venue: ACL 2026

Read version: ACL2026 official proceedings PDF,14 pages

formal_publication_month: 2026-07; conference_month: 2026-07

[Body](https://aclanthology.org/2026.acl-long.953.pdf)

[Venue](https://aclanthology.org/2026.acl-long.953/)

**Contribution**: Quantile-normalized optical flow/frame-difference entropy form the visual axis. Text NLL(A|Q)−NLL(A)is negative pointwise mutual information. Bucket-reward EMAcontrols expansion; zero-variance groups drop KL, and learned axis buckets are revisited.

**Mechanism**: Quantile-normalized optical flow/frame-difference entropy form the visual axis. Text NLL(A|Q)−NLL(A)is negative pointwise mutual information. Bucket-reward EMAcontrols expansion; zero-variance groups drop KL, and learned axis buckets are revisited.

**Tasks, settings and metrics**: Qwen2.5-VL7B, Video-R1-260K, matched16/32/64-frame controls. Four-by-four curriculum grid, KL0.04. CPU Farneback flow/entropy and blind-language scoring add offline cost; the blind model/full hardware/update schedule are incompletely specified. VSI-Bench, VideoMMMU, MMVU, MVBench, TempCompass and Video-MME. Accuracy, frame budgets, curriculum scores and training expense.

**Principal results**: 16-frame Video-R1→complete:VSI34.6→37.3, Video-MME57.4→60.3. 64-frame VSI37.1→39.6. 16-frame Video-MME60.3 slightly trails generation-based curriculum60.4.

**Training and search budget**: Qwen2.5-VL7B, Video-R1-260K, matched16/32/64-frame controls. Four-by-four curriculum grid, KL0.04. CPU Farneback flow/entropy and blind-language scoring add offline cost; the blind model/full hardware/update schedule are incompletely specified.

**Ablations and controls**: Matched16-frame controls give VSI34.6→37.3/Video-MME57.4→60.3;64-frame VSI37.1→39.6. The16-frame generation-based curriculum scores60.4 on Video-MME versus60.3 for the full method. Separate expansion, zero-variance KL removal and revisiting.

**Persistent improvement state**: The policy, bucket-reward EMAs/LCS values, and active wavefront A_t persist across updates.

**Inner loop**: Current-policy bucket rewards update competence; crossing thresholds expands later training buckets and structured revisiting retains older buckets, closing competence→training-distribution→competence feedback.

**Cross-round feedback and outer-loop boundary**: Difficulty proxies, bins, and expansion rules are fixed; online outcomes actually alter later sampling, unlike a time-only schedule.

**Feedback and evaluator**: Current-policy bucket rewards update competence; crossing thresholds expands later training buckets and structured revisiting retains older buckets, closing competence→training-distribution→competence feedback.

**Evaluator access**: Four-by-four grid,Video-R1-260K,and matched16/32/64-frame controls. Separate offline flow/text scoring costs. Quantiles do not prove orthogonality; NLL(A|Q)−NLL(A) is negative PMI. Removing KL in zero-variance groups leaves task advantages zero.

**Acceptance rule**: Current-policy bucket rewards update competence; crossing thresholds expands later training buckets and structured revisiting retains older buckets, closing competence→training-distribution→competence feedback.

**Independent replication unit**: Complete hardware/update counts and independent-training runs are unknown

**Comparison conditions and limitations**: The axes proxy difficulty; quantile normalization does not prove orthogonality. Surprisal is not logical-depth truth. Removing KL from zero-variance groups removes reference pull but leaves task advantages zero. Curriculum, KL and revisiting need separate ablations.

**Implementation scope**: The author Code entry is unknown.

**Sections and result tables**: ACL PDF, Sections 3–4, Equations 1–13, Tables 1–3; PDFpp. 3–7, 12–13.

The policy, bucket-reward EMAs/LCS values, and active wavefront A_t persist across updates. Current-policy bucket rewards update competence; crossing thresholds expands later training buckets and structured revisiting retains older buckets, closing competence→training-distribution→competence feedback. Difficulty proxies, bins, and expansion rules are fixed; online outcomes actually alter later sampling, unlike a time-only schedule. Four-by-four grid,Video-R1-260K,and matched16/32/64-frame controls. Separate offline flow/text scoring costs. Quantiles do not prove orthogonality; NLL(A|Q)−NLL(A) is negative PMI. Removing KL in zero-variance groups leaves task advantages zero.

## AdaC-GRPO: Towards Mastering Long-Horizon Visual Sudoku Puzzles via Adaptive Curriculum Learning

[Paper](https://aclanthology.org/2026.findings-emnlp.2255/) · [PDF](https://aclanthology.org/2026.findings-emnlp.2255.pdf) · [Code](https://github.com/DuHeng0128/AdaC-GRPO)

Authors: Sida Li; Yuanxin Liu; Linli Yao; Shicheng Li; Xu Sun; Haoli Bai; Xiao-Hui Li

Venue: Findings of EMNLP 2026

Read version: Findings EMNLP2026 official proceedings PDF,20 pages

formal_publication_month: 2026-10; conference_month: 2026-10

[Body](https://aclanthology.org/2026.findings-emnlp.2255.pdf)

[Venue](https://aclanthology.org/2026.findings-emnlp.2255/)

**Contribution**: Four difficulty quartiles across4/6/9grids form groups. Select the highest-accuracy group within ZPD[0.3, 0.8]; otherwise consolidate. Exact-board correctness/format train rewards, but curriculum ability uses correctness alone.

**Mechanism**: Four difficulty quartiles across4/6/9grids form groups. Select the highest-accuracy group within ZPD[0.3, 0.8]; otherwise consolidate. Exact-board correctness/format train rewards, but curriculum ability uses correctness alone.

**Tasks, settings and metrics**: 3072 train/768 test. 300Gemini2.5Pro SFT traces precede Qwen2.5-VL7B training on four A800s/about 30 hours. Group8, three epochs, learning rate 1e-6, KL0.04, response768. Curriculum tests sample one quarter of each subset. FG-Sudoku:four difficulty bands each for 4×4, 6×6, 9×9. Unequal band sizes require sample-weighted totals. Exact-board Pass@1, sample-weighted group/overall accuracy, effective-group fraction and curriculum-test time. Main scores are not three-seed means.

**Principal results**: Matched warm start/budget:GRPO0.4271, DAPO0.5404, AdaC0.5860. 9-grid0.0391/0.0859/0.2189. Size-only curriculum gives9-grid0.0117; partial rewards 0. Hardest C4 remains 0.017.

**Training and search budget**: 3072 train/768 test. 300Gemini2.5Pro SFT traces precede Qwen2.5-VL7B training on four A800s/about 30 hours. Group8, three epochs, learning rate 1e-6, KL0.04, response768. Curriculum tests sample one quarter of each subset.

**Ablations and controls**: Matched warm-start/budget totals are GRPO.4271,DAPO.5404,AdaC.5860;9-grid.0391/.0859/.2189. Size-only9-grid.0117 and partial reward0;hardestC4=.017. The main table selects the highest overall seed among.5859/.5794/.5807.

**Persistent improvement state**: Policy competence estimates, the previously selected group, and parameters persist across curriculum epochs.

**Inner loop**: Online exact-grid rollout accuracy selects the argmax ZPD group and changesρ_t; absent a candidate it consolidates the previous group, and terminates if all groups are mastered.

**Cross-round feedback and outer-loop boundary**: The solver only constructs fixed groups/answers offline. The fixed ZPD rule consumes changing policy outcomes and endogenously changes the later training distribution.

**Feedback and evaluator**: Online exact-grid rollout accuracy selects the argmax ZPD group and changesρ_t; absent a candidate it consolidates the previous group, and terminates if all groups are mastered.

**Evaluator access**: 3072 train/768 test;300 Gemini2.5Pro SFT traces,fourA800≈30h,G8,three epochs. ZPD[.3,.8] uses correctness, not format. Preserve best-seed selection,C4=.017,and8.3% dynamic-test overhead.

**Acceptance rule**: Online exact-grid rollout accuracy selects the argmax ZPD group and changesρ_t; absent a candidate it consolidates the previous group, and terminates if all groups are mastered.

**Independent replication unit**: The best overall result among3seeds is used for the main table, not their mean

**Comparison conditions and limitations**: The main table selects the best total seed among0.5859/0.5794/0.5807. Band averages differ from weighted totals. Solver/ZPDdefinitions are task-specific. Dynamic tests consume about 8.3% of curriculum iteration time.

**Implementation scope**:  The author Code entry is established by the paper or author-linked records; a verified fixed-revision source snapshot is unavailable.

**Sections and result tables**: Findings EMNLP PDF, Sections 3–5, Tables 1–2; PDFpp. 4–8. AppendicesA/B/E, Tables 4–9/denominators, pp. 12–15.

Policy competence estimates, the previously selected group, and parameters persist across curriculum epochs. Online exact-grid rollout accuracy selects the argmax ZPD group and changesρ_t; absent a candidate it consolidates the previous group, and terminates if all groups are mastered. The solver only constructs fixed groups/answers offline. The fixed ZPD rule consumes changing policy outcomes and endogenously changes the later training distribution. 3072 train/768 test;300 Gemini2.5Pro SFT traces,fourA800≈30h,G8,three epochs. ZPD[.3,.8] uses correctness, not format. Preserve best-seed selection,C4=.017,and8.3% dynamic-test overhead.

## Skill-SD: Skill-Conditioned Self-Distillation for Multi-turn LLM Agents

[Paper](https://arxiv.org/abs/2604.10674v1) · [PDF](https://arxiv.org/pdf/2604.10674v1)

Authors: Hao Wang; Guozhi Wang; Han Xiao; Yufeng Zhou; Yue Pan; Jichao Wang; Ke Xu; Yafei Wen; Xiaohu Ruan; Xiaoxin Chen; Honggang Qi

Venue: NeurIPS 2026

Read version: arXiv 2604.10674v1

first_arxiv_date: 2026-04-12; updated_date: 2026-04-12; first_public_date: 2026-04-12; conference_month: 2026-12

[Body](https://arxiv.org/html/2604.10674v1)

[Venue](https://neurips.cc/virtual/2026/poster/151567)

**Contribution**: Skill-SD extracts success, error and workflow skills from completed trajectories, supplies one task-selected skill only to a self-teacher, and combines student-rollout GRPO with distillation.

**Mechanism**: Task-level UCB retrieves 1 skill; the student samples without it, while an importance-weighted k3-style RKL auxiliary term matches the skill-conditioned teacher. Teacher parameters synchronize dynamically across iterations and token means determine aggregation.

**Tasks, settings and metrics**: Qwen3-4B-Instruct-2507 trains on 90 public AppWorld tasks and evaluates on 57 dev tasks across 9 applications/457 APIs; Sokoban uses 6×6 rooms with 2 boxes, 96 training/64 test tasks and at most 40 turns. Training rewards partial completion; pass@1 and completion are separate, with frozen-teacher and teacher-owned-rollout ablations. Table 5 specifies 8×L40S, batch16×4, 1 optimization epoch per batch, lr1e-6, SDL λ0.001, prompt8192/response20480, training T1 and greedy evaluation; total iterations and auxiliary-LLM cost are not fully specified.

**Principal results**: Version v1 Table 1 raises AppWorld accuracy from GRPO50.9 to64.9 (+14.0pp), with completion76.3→84.9, and Sokoban accuracy51.6→62.5 (+10.9pp), with completion68.8→71.1. Table 2 gives frozen-teacher AppWorld49.1; off-policy variants collapse mid-training and report pre-collapse checkpoints, not completed final runs.

**Training and search budget**: Qwen3-4B-Instruct-2507 uses 90 public AppWorld training tasks and 57 development tasks across 9 applications/457 APIs. Sokoban uses 6×6 rooms with 2 boxes, 96 training/64 test levels and at most 40 turns. Partial completion supplies the training reward; pass@1 and completion are reported separately. Dynamic-teacher, frozen-teacher and teacher-owned-rollout settings are separate ablations, and losses use token-mean aggregation. Table 5 specifies 8 NVIDIA L40S GPUs, a batch of 16 tasks with 4 rollouts per task, 1 optimization epoch per batch, learning rate 1e-6, SDL coefficient λ=0.001, maximum prompt/response lengths of 8192/20480 tokens, training temperature 1.0 and greedy evaluation. Total training iterations and complete auxiliary-LLM costs remain unspecified.

**Ablations and controls**: Frozen-teacher AppWorld49.1 is separate from the dynamic-teacher64.9. Off-policy variants report pre-collapse checkpoints after mid-training collapse. AppWorld completion76.3→84.9 differs from pass@1 50.9→64.9.

**Persistent improvement state**: A skill buffer and per-task UCB statistics persist across training iterations; the teacher synchronizes to the latest student checkpoint.

**Inner loop**: The policy’s own outcome/workflow trajectories yield skills through an auxiliary summarizer. A UCB-selected skill conditions only the teacher, which scores student tokens; GRPO+SDL update the policy before further sampling.

**Cross-round feedback and outer-loop boundary**: The summarizer and GRPO/SDL stay fixed; skills, selection statistics, and teacher/student parameters change future supervision. A task-local buffer is not merely ephemeral within-episode repair.

**Feedback and evaluator**: The policy’s own outcome/workflow trajectories yield skills through an auxiliary summarizer. A UCB-selected skill conditions only the teacher, which scores student tokens; GRPO+SDL update the policy before further sampling.

**Evaluator access**: AppWorld90 train/57 dev,nine apps/457 APIs; Sokoban96/64,6×6/two boxes/40 turns. EightL40S. Separate frozen-teacher and pre-collapse checkpoint results; per-token corrections do not establish unbiased trajectory-state distributions.

**Acceptance rule**: The policy’s own outcome/workflow trajectories yield skills through an auxiliary summarizer. A UCB-selected skill conditions only the teacher, which scores student tokens; GRPO+SDL update the policy before further sampling.

**Independent replication unit**: Independent-training-run count and total iterations are unknown

**Comparison conditions and limitations**: Skill analysis and retrieval have training cost even though inference omits skills; inference without a skill prompt does not eliminate external-model dependence. The ρ correction concerns sampled-token gradients under a given prefix and does not guarantee unbiased whole-trajectory state distributions. AppWorld uses dev rather than the hidden test set, and completion differs from success.

**Implementation scope**: The author Code entry is unknown.

**Sections and result tables**: Sections 3–4; Equations 1–13; Tables 1/2; Appendices D/E.

A skill buffer and per-task UCB statistics persist across training iterations; the teacher synchronizes to the latest student checkpoint. The policy’s own outcome/workflow trajectories yield skills through an auxiliary summarizer. A UCB-selected skill conditions only the teacher, which scores student tokens; GRPO+SDL update the policy before further sampling. The summarizer and GRPO/SDL stay fixed; skills, selection statistics, and teacher/student parameters change future supervision. A task-local buffer is not merely ephemeral within-episode repair. AppWorld90 train/57 dev,nine apps/457 APIs; Sokoban96/64,6×6/two boxes/40 turns. EightL40S. Separate frozen-teacher and pre-collapse checkpoint results; per-token corrections do not establish unbiased trajectory-state distributions.

## Skill-Conditioned Gated Self-Distillation for LLM Reasoning

[Paper](https://aclanthology.org/2026.findings-emnlp.1268/) · [PDF](https://arxiv.org/pdf/2605.28791v4) · [Code](https://github.com/walawalagoose/SGSD)

Authors: Jiazhen Huang; Xiao Chen; Xiao Luo; Yong Dai; Senkang Hu; Yuzhi Zhao

Venue: EMNLP 2026 Findings

Read version: arXiv 2605.28791v4

first_arxiv_date: 2026-05-27; updated_date: 2026-09-03; first_public_date: 2026-05-27; formal_publication_month: 2026-10; conference_month: 2026-10

[Body](https://arxiv.org/html/2605.28791v4)

[Venue](https://aclanthology.org/2026.findings-emnlp.1268/)

**Contribution**: Skill-conditioned gated self-distillation builds multiple privileged teachers from skill–mistake pairs, and uses verifier outcomes to validate support direction and saturate extreme token gaps.

**Mechanism**: A structured skill bank supplies eight retrieved pairs; teacher support uses gaps clipped±3 and polarity threshold 0.05. The gate log(2)−softplus(−gap²/(2*tau)), tau 1, modulates sampled-token credit based on full-vocabulary-normalized probabilities, while the plain-prompt student never receives skills.

**Tasks, settings and metrics**: Qwen3-1.7B/4B/8B train on English DAPO-Math 17K, with 256 cold-start problems and Qwen3-Embedding0.6B retrieval. Student thinking is off and live self-teacher thinking on; eight A 800 GPUs train LoRA rank 64/alpha 128 for 200 steps at learning rate 5e-6. Every25 steps, the highest three-benchmark Avg@12 checkpoint is selected using AIME24/AIME25/HMMT 25, temperature 1/top-p 0.95 and 38912 tokens.

**Principal results**: In v4 Table 3, macro Avg@12 GRPO/OPSD/SGSD is 37.5/42.0/43.7 for 1.7B, 62.7/63.5/64.3 for 4B and 65.0/66.8/65.5 for 8B. Thus8B remains 1.3 pp below answer-conditioned OPSD. Base+Skill reduces 1.7B 37.4→35.9, and removing mask/clipping/threshold gives step 100 AIME24 48.1 below base 51.1.

**Training and search budget**: Archived code verifies sampled log gaps, masks, ±3 clipping, 0.05 polarity, the log 2−softplus gate and per-example aggregation. local_support_top_k>0 activates a different local teacher-support branch, not the paper's default full-vocabulary normalization; complete skill-bank construction/evaluation is not verified.

**Ablations and controls**: 8B Avg@12 SGSD65.5 trails OPSD66.8;Base+Skill1.7B37.4→35.9. Removing mask/clipping/threshold yields step100 AIME24 48.1 below base51.1. Dynamic-bank F25/γ.8/N5/C30 applies only when updating is enabled; main-table dynamic-enable is unknown.

**Persistent improvement state**: The dynamic skill/mistake bank and current policy update persistently, while static cold-start entries remain.

**Inner loop**: Recent rollouts/verifier outcomes produce success skills and mistake patterns; low-success windows trigger merging/pruning of dynamic entries that condition later teacher scoring. Algorithm1 line17 explicitly updatesB.

**Cross-round feedback and outer-loop boundary**: The verifier, gate, and extraction/merge rules remain fixed; current teacher parameters and the bank evolve, unlike a fixed external-answer teacher.

**Feedback and evaluator**: Recent rollouts/verifier outcomes produce success skills and mistake patterns; low-success windows trigger merging/pruning of dynamic entries that condition later teacher scoring. Algorithm1 line17 explicitly updatesB.

**Evaluator access**: F25/γ.8/N5/C30 applies when online updating is enabled. Preserve17K training/256 cold-start,eightA800/LoRA64/200 steps,and test-benchmark-max checkpoint selection.8B65.5 trails OPSD66.8. Main-table dynamic-enable is unknown.

**Acceptance rule**: Recent rollouts/verifier outcomes produce success skills and mistake patterns; low-success windows trigger merging/pruning of dynamic entries that condition later teacher scoring. Algorithm1 line17 explicitly updatesB.

**Independent replication unit**: Multiple-training-seed uncertainty is absent; checkpoint selection maximizes test-benchmark Avg@12 over AIME24/25/HMMT25

**Comparison conditions and limitations**: Weak privileged information still needs answer verification, cold-start induction, retrieval and eight teacher scores. GRPO uses eight 16000-token rollouts versus SGSD one 1024-token rollout, and fixed-teacher OPSD differs from a synchronized SGSD teacher. Test-benchmark-max checkpoint selection and absent multi-training-seed uncertainty limit inference; bounded gate derivatives do not bound arbitrary parameter gradients, and local second-order KL approximations do not establish sequence-level optimality.

**Implementation scope**: Archived code verifies sampled log gaps, masks, ±3 clipping, 0.05 polarity, the log 2−softplus gate and per-example aggregation. local_support_top_k>0 activates a different local teacher-support branch, not the paper's default full-vocabulary normalization; complete skill-bank construction/evaluation is not verified.

**Sections and result tables**: Sections 2–4; Tables 3–4, 11–12; Appendices D, E, F.

The dynamic skill/mistake bank and current policy update persistently, while static cold-start entries remain. Recent rollouts/verifier outcomes produce success skills and mistake patterns; low-success windows trigger merging/pruning of dynamic entries that condition later teacher scoring. Algorithm1 line17 explicitly updatesB. The verifier, gate, and extraction/merge rules remain fixed; current teacher parameters and the bank evolve, unlike a fixed external-answer teacher. F25/γ.8/N5/C30 applies when online updating is enabled. Preserve17K training/256 cold-start,eightA800/LoRA64/200 steps,and test-benchmark-max checkpoint selection.8B65.5 trails OPSD66.8. Main-table dynamic-enable is unknown. Interpret dynamic-update F25/γ.8/N5/C30 only when enabled; main-table dynamic-enable is unknown.

## Co-Evolving Policy Distillation

[Paper](https://arxiv.org/abs/2604.27083v1) · [PDF](https://arxiv.org/pdf/2604.27083v1)

Authors: Naibin Gu; Chenxu Yang; Qingyi Si; Chuanyu Qin; Dingyu Yao; Peng Fu; Zheng Lin; Weiping Wang; Nan Duan; Jiaqi Wang

Venue: NeurIPS 2026

Read version: arXiv 2604.27083v1

first_arxiv_date: 2026-04-29; updated_date: 2026-04-29; first_public_date: 2026-04-29; conference_month: 2026-12

[Body](https://arxiv.org/html/2604.27083)

[Venue](https://neurips.cc/virtual/2026/poster/152206)

**Contribution**: CoPD alternates capability-specific RLVR with mutual on-policy distillation while expert branches are still learning, rather than distilling only after expert training. Branches serve as evolving teachers and students, and parameter merging produces a unified model.

**Mechanism**: Each branch generates its own cross-domain rollouts; another branch supplies the per-token log-probability difference log p_teacher minus log p_student on those same prefixes as a scaled advantage. Native GRPO continues during mutual OPD, and the three-branch extension uses a text hub connected to image/video spokes rather than all-pairs distillation.

**Tasks, settings and metrics**: Qwen3-VL-4B-Instruct branches train on Polaris-53K text, MMFineReason-123K image and an optional filtered 40K video set. Seven image, five text and four video benchmarks report accuracy; batch 256, eight rollouts per prompt, temperature 1.0 and input/output limits of 16,384 tokens are stated, while absolute steps, hardware and wall-clock budgets are not.

**Principal results**: Table 1 reports image/text/overall averages of 56.97/58.76/57.71 versus Mixed RLVR 55.69/55.48/55.60; Table 3 removal of image-to-text OPD lowers text accuracy from 58.76 to 57.41. Table 2 three-branch overall average is 58.12, but video average 59.21 is below MOPD 59.62, and individual tasks do not all improve.

**Training and search budget**: The paper names EasyVideoR1, verl and EasyR1 as its implementation foundation, but no CoPD-specific author Code URL was established. Equal training-step statements do not by themselves establish equal GPU-hours, teacher queries or total computation.

**Ablations and controls**: Removing image→text OPD changes text58.76→57.41. The three-branch overall58.12 and video59.21 are distinct; video trails MOPD59.62. Pilot top10-overlap r=.89 is correlation.

**Persistent improvement state**: Domain-branch parameters persist across repeated RLVR/mutual-OPD cycles.

**Inner loop**: Each branch acquires domain expertise through RLVR; another evolving branch supplies teacher signals on its own rollout prefixes, symmetrically exchanging roles while domain RLVR continues.

**Cross-round feedback and outer-loop boundary**: Data domains, GRPO, and alternation rhythm remain fixed; continuously trained branches change later supervisors/generation policies, unlike one-time distillation from completed static experts.

**Feedback and evaluator**: Each branch acquires domain expertise through RLVR; another evolving branch supplies teacher signals on its own rollout prefixes, symmetrically exchanging roles while domain RLVR continues.

**Evaluator access**: The verified body is arXiv2604.27083v1 HTML, not PDF. Seven image/five text/four video benchmarks,batch256/G8/16384 limits. Pilot r=.89 is correlation; conflicting budget descriptions and unreported hardware/absolute steps remain. HTML CC BY4.0 applies only to that body asset.

**Acceptance rule**: Each branch acquires domain expertise through RLVR; another evolving branch supplies teacher signals on its own rollout prefixes, symmetrically exchanging roles while domain RLVR continues.

**Independent replication unit**: Absolute training steps, independent seeds, hardware and wall-clock time are unknown

**Comparison conditions and limitations**: The top-10 overlap pilot correlates with absorption efficiency at r = 0.89 in the sampled range; it does not validate a universal causal or near-identical-policy law. Budget statements are not fully reconciled: Section 4.1 equates Mixed RLVR/CoPD steps to summed expert training, while the Table 1 caption equates CoPD to static OPD including an extra stage; separate validation, contamination controls and complete teacher/rollout costs are unreported.

**Implementation scope**: The author Code entry is unknown.

**Sections and result tables**: HTML header lines 43–52; Section 2.3; Section 3.2 Equation 8 and Algorithm 1; Section 4.1; Tables 1–3; Section 4.3 and Figure 4.

Domain-branch parameters persist across repeated RLVR/mutual-OPD cycles. Each branch acquires domain expertise through RLVR; another evolving branch supplies teacher signals on its own rollout prefixes, symmetrically exchanging roles while domain RLVR continues. Data domains, GRPO, and alternation rhythm remain fixed; continuously trained branches change later supervisors/generation policies, unlike one-time distillation from completed static experts.  Seven image/five text/four video benchmarks,batch256/G8/16384 limits. Pilot r=.89 is correlation; conflicting budget descriptions and unreported hardware/absolute steps remain. HTML CC BY4.0 applies only to that body asset.

## OPD-Evolver: Cultivating Holistic Agent Evolver via On-Policy Distillation

[Paper](https://aclanthology.org/2026.findings-emnlp.832/) · [PDF](https://aclanthology.org/2026.findings-emnlp.832.pdf) · [Code](https://github.com/bingreeky/opd-evolver)

Authors: Guibin Zhang; Xun Xu; Yanwei Yue; Zikun Su; Wangchunshu Zhou; Xiaobin Hu; Shuicheng Yan

Venue: EMNLP 2026 Findings

Read version: EMNLP 2026 proceedings 2026.findings-emnlp.832

updated_date: 2026-10; formal_publication_month: 2026-10; conference_month: 2026-10

[Body](https://aclanthology.org/2026.findings-emnlp.832.pdf)

[Venue](https://aclanthology.org/2026.findings-emnlp.832/)

**Contribution**: Unify memory selection,execution,writing and maintenance as privileged-hindsight distillation on student trajectories. The fast loop updates an experience repository;the slow loop internalizes outcome-calibrated feedback in policy parameters.

**Mechanism**: Store trajectory/tip/skill/tool memories. Task-group outcome contrasts between selected and retrieved-but-unselected memories,with confidence factors,produce value scores. The teacher additionally sees values or successful trajectories;the student samples from deployable inputs and matches a stop-gradient teacher with full-vocabulary KL at each student prefix. Stop-gradient does not establish a teacher fixed throughout training;refresh timing is unspecified.

**Tasks, settings and metrics**: 7000training tasks comprise AWM3000/Nemotron2000/EnvScaler2000,disjoint from main evaluation domains. The trainable MiniHack comparison adds matched in-domain training. 4B/9B backbones cover ten main-table subsets. Evaluation memory starts empty and accumulates stream success/failure feedback without gold solutions. Three shuffled task-order runs measure stream robustness,not three training seeds.

**Principal results**: The9B model reaches OS65.00 versus the strongest memory baseline61.00,AMA-SA52.92 versus48.00,and main-table InterCode CTF57.00 versus53.00. In the trainable comparison,Maze27.45/KeyRoom9.80 exceed GRPO23.53/3.92,but Room98.04 is below100.00. Removing4B memory attribution drops InterCode mean38.67→32.13. Preserve main/trainable-table Bash/SQL labels separately.

**Training and search budget**: 8A80080GB,prompt8192,usually40episode steps;retrieve50/keep20,min0.01,top30%writes,Q30. OPD optimizer/lr/steps/teacher refresh/GPUh are unestablished;GRPO settings are not substituted.

**Ablations and controls**: Removing4B memory attribution changes InterCode mean38.67→32.13;9B main-table OS65.00 versus61.00 and AMA-SA52.92 versus48.00. In trainable MiniHack,Room98.04 trails100.00 despite Maze/KeyRoom gains.

**Persistent improvement state**: Four-tier trajectory/tip/skill/tool memoryMt persists across tasks; a slow loop trains a unified policy for selecting, executing, writing, and maintaining experience.

**Inner loop**: Task outcomes/trajectories drive agent-controlled writes/merges/maintenance ofMt+1; outcome-calibrated privileged hindsight distills these behaviors, improving future memory management.

**Cross-round feedback and outer-loop boundary**: Fixed retrieval/distillation rules do not exclude the loop: the fast loop modifies future-use repositories with frozenθ, and the slow loop trains repository-update behavior.

**Feedback and evaluator**: Task outcomes/trajectories drive agent-controlled writes/merges/maintenance ofMt+1; outcome-calibrated privileged hindsight distills these behaviors, improving future memory management.

**Evaluator access**: 7000 training tasks=3000AWM+2000Nemotron+2000EnvScaler. Evaluation starts with empty memory and accumulates outcome feedback without gold solutions. MiniHack has separate matched in-domain training. Stop-gradient does not imply a globally frozen teacher; refresh timing is unspecified.

**Acceptance rule**: Task outcomes/trajectories drive agent-controlled writes/merges/maintenance ofMt+1; outcome-calibrated privileged hindsight distills these behaviors, improving future memory management.

**Independent replication unit**: Three shuffled task orders measure stream-order robustness, not3model-training runs

**Comparison conditions and limitations**: Outcome calibration retains policy-dependent observational selection bias;candidate controls do not identify randomized causal effects. Tables1and2 reverse the numerical Bash/SQL labels,so comparisons stay table-specific. The PDF abstract uses Skill0/about5.8%,while webpage abstract uses ComplementaryRL/about6.45;their baselines/values are not transferred. Full OPD optimizer,learning rate/steps,teacher refresh,training seeds and GPUh are unestablished.

**Implementation scope**: 8A80080GB,prompt8192,usually40episode steps;retrieve50/keep20,min0.01,top30%writes,Q30. OPD optimizer/lr/steps/teacher refresh/GPUh are unestablished;GRPO settings are not substituted.

**Sections and result tables**: §3.2–4/Eqs11–16,Algorithm1,Tables1–3;AppendicesC–D/E.1–E.4,Tables4–7

Four-tier trajectory/tip/skill/tool memoryMt persists across tasks; a slow loop trains a unified policy for selecting, executing, writing, and maintaining experience. Task outcomes/trajectories drive agent-controlled writes/merges/maintenance ofMt+1; outcome-calibrated privileged hindsight distills these behaviors, improving future memory management. Fixed retrieval/distillation rules do not exclude the loop: the fast loop modifies future-use repositories with frozenθ, and the slow loop trains repository-update behavior. 7000 training tasks=3000AWM+2000Nemotron+2000EnvScaler. Evaluation starts with empty memory and accumulates outcome feedback without gold solutions. MiniHack has separate matched in-domain training. Stop-gradient does not imply a globally frozen teacher; refresh timing is unspecified.

## CE-GAD: Curriculum-Efficient On-Policy Adversarial Distillation of Large Language Models

[Paper](https://aclanthology.org/2026.findings-emnlp.843/) · [PDF](https://aclanthology.org/2026.findings-emnlp.843.pdf)

Authors: Wenhui Zhu; Hejian Sang; Xiwen Chen; Zhipeng Wang; Shayan Mohajer Hamidi; Han Yu; Jingjing Wang; Yuanda Xu; Xuanzhao Dong; Zhengze Zhou; Ran He; Jelena Markovic-Voronov; Kayhan Behdin; Sayan Ghosh; Alborz Geramifard

Venue: EMNLP 2026 Findings

Read version: EMNLP 2026 proceedings 2026.findings-emnlp.843

updated_date: 2026-10; formal_publication_month: 2026-10; conference_month: 2026-10

[Body](https://aclanthology.org/2026.findings-emnlp.843.pdf)

[Venue](https://aclanthology.org/2026.findings-emnlp.843/)

**Contribution**: Allocate compute dynamically in black-box on-policy adversarial distillation through a lightweight discriminator,state-dependent update skipping and student stability controls.

**Mechanism**: Cached GPT-5-Chat answers and current-student samples train an online Bradley–Terry discriminator;its rewards drive student GRPO. A Qwen2.5-1.5B critic changes update intervals by accuracy. Actor gating requires discriminator accuracy≥.35 and acceptable KL/length. Scale rewards by1−accuracy,blend raw/standardized advantages,and select tokens by absolute-advantage quantile.

**Tasks, settings and metrics**: Qwen2.5 at3B/7B/14B and Llama3.2-3B train on a curated LMSYS-Chat-1M-Clean subset of unestablished size. GPT-4o judges Dolly/Self-Instruct/Vicuna/LMSYS. A600-example validation batch does not establish each test-set size.

**Principal results**: Qwen7B averages.4959 versus GAD.4816/base.4665,about+1.43/+2.94pp. The abstract headline around3% corresponds to relative gain over GAD. Llama averages.4682,slightly below GAD.4684;CE-GAD wins12of16individual cells. 7B step time falls212.9→26.1seconds,discriminator update frequency1→.19,and mean length1536→324.

**Training and search budget**: verl/GRPO,8H200,vLLM TP2,2epochs,batch256/validation600/minibatch256,4rollouts/prompt,prompt2048/response1536/T.8;actor lr1e-6/initial KL.03,critic lr5e-6/warmup80,initial actor:critic update ratio3. Evaluate every50steps. Author source entry is unestablished.

**Ablations and controls**: 7B .4959 versus GAD.4816/base.4665;Llama.4682 trails GAD.4684,with12of16cells won. The212.9→26.1seconds/step change accompanies length1536→324 and discriminator-update frequency1→.19;complete independent ablations are unestablished.

**Persistent improvement state**: Studentθ, online discriminatorφ, and rolling accuracy/KL/length states persist across steps.

**Inner loop**: Cached teacher responses versus current-student outputs train the reward model; its rewards train the student, whose changing distribution updates the discriminator. Rolling feedback controls later critic/actor updates.

**Cross-round feedback and outer-loop boundary**: External teacher answers are fixed, but supervisory improverDφ is not; coupled updates and state-driven scheduling exceed one-time offline expert distillation.

**Feedback and evaluator**: Cached teacher responses versus current-student outputs train the reward model; its rewards train the student, whose changing distribution updates the discriminator. Rolling feedback controls later critic/actor updates.

**Evaluator access**: Qwen2.5-1.5B critic;600 validation examples do not establish test sizes. 7B .4959 versus GAD .4816; Llama .4682 trails .4684; 212.9→26.1s/step≈8× concerns a degenerate baseline, not total-cost guarantees; complete gate thresholds remain unknown.

**Acceptance rule**: Cached teacher responses versus current-student outputs train the reward model; its rewards train the student, whose changing distribution updates the discriminator. Rolling feedback controls later critic/actor updates.

**Independent replication unit**: Independent training seeds,judge order and confidence intervals are unknown

**Comparison conditions and limitations**: The8×per-step gain compares against maximum-length degeneration;it does not transfer to healthy pipelines or total training cost. Token loss masking alone establishes no sparse-backward acceleration. A uniform additive shift preserves batch variance;actual multiplicative damping/standardization require separate interpretation. Independent ablations,judge order/CI,subset splits and complete gate thresholds are unestablished.

**Implementation scope**: The author Code entry is unknown.

**Sections and result tables**: Sections2–5.3/Eqs1–7,Tables1–2;Limitations

Studentθ, online discriminatorφ, and rolling accuracy/KL/length states persist across steps. Cached teacher responses versus current-student outputs train the reward model; its rewards train the student, whose changing distribution updates the discriminator. Rolling feedback controls later critic/actor updates. External teacher answers are fixed, but supervisory improverDφ is not; coupled updates and state-driven scheduling exceed one-time offline expert distillation. Qwen2.5-1.5B critic;600 validation examples do not establish test sizes. 7B .4959 versus GAD .4816; Llama .4682 trails .4684; 212.9→26.1s/step≈8× concerns a degenerate baseline, not total-cost guarantees; complete gate thresholds remain unknown.

## Skill-Guided Continuation Distillation for GUI Agents

[Paper](https://aclanthology.org/2026.findings-emnlp.1566/) · [PDF](https://aclanthology.org/2026.findings-emnlp.1566.pdf)

Authors: Zhimin Fan; Hongwei Yu; Yeqing Shen; Haolong Yan; Guozhen Peng; Tianhao Peng; Yudong Zhang; Xiaowen Zhang; Kaijun Tan; Zheng Ge; Xiangyu Zhang; Daxin Jiang

Venue: EMNLP 2026 Findings

Read version: Formal EMNLP2026 Findings PDF;publication October2026;19pages

updated_date: 2026-10; formal_publication_month: 2026-10; conference_month: 2026-10

[Body](https://aclanthology.org/2026.findings-emnlp.1566.pdf)

[Venue](https://aclanthology.org/2026.findings-emnlp.1566/)

**Contribution**: SGCD collects skill-conditioned successful continuations from off-trajectory GUI states actually reached by the current student,then mixes plain successes and expert trajectories for iterative SFT. The updated policy changes later failure states,skills and training data.

**Mechanism**: The current plain policy executes k steps,k1–20,before handing the actual environment state to the same policy with skill context. Keep recoverable cases where plain execution fails and skill-conditioned execution succeeds. Gemini3Pro constructs Continuation Plans,Critical Targets,Failure Traps and Success Criteria from successes and failures. Final-state verifiers and an LLM quality judge filter samples. Student prefixes remain context,pre-handoff actions are masked,and teacher-forced NLL trains successful skill continuations. Mix expert Dexp,plain-success D+ and Dcont,then refresh the policy and collection distribution.

**Tasks, settings and metrics**: The1432 generated training tasks span OS,Office,daily,professional and workflow tasks. Full-task success on OSWorld Verified is separate from continuation success on142 failed tasks. Qwen backbones cover8B/30B and STEP covers10B. Keep v0→v1 mixture ablations separate from final results after iterative training. Table9 lists9 applications plus multi-app,whereas AppendixF describes10 desktop applications;retain the differing units.

**Principal results**: Final full-task success is58.4 versus Instruct31.9 for30B,55.1 versus Instruct32.7/Thinking36.0 for8B,and53.2 versus24.1 for10B. On the142-task subset,continuation success is39.2 versus18.9 for8B and50.3 versus18.8 for30B. The v0→v1 baseline38.2/18.9 improves to45.7/29.8 with the full mixture,with full SR and continuation SR kept separate. For8B,Professional18 trails Thinking21 and EvoCUA25.

**Training and search budget**: Training uses64 H100 on8 nodes,freezing ViT/aligner and updating only the language module with AdamW bf16. Qwen8B/30B use SWIFT/Megatron SFT:TP2/SP,micro2/global512,seq10240,lr1e-5/min1e-6,warm.05,2epochs,packing and last-turn masking. STEP10B uses STEPTRON:TP8/PP1/SP,seq131072,micro1/global32,3873iterations around2epochs,lr1e-4/min1e-5,warm200,wd0,β.9/.95,eps1e-8,clip1. No author source entry is verified;task-example repositories in the paper remain task resources.

**Ablations and controls**: The v0→v1 full mixture gives full SR/continuation SR45.7/29.8 versus38.2/18.9,distinct from final iterative30B58.4,8B55.1 and10B53.2. 8B Professional18 trails Thinking21/EvoCUA25.

**Persistent improvement state**: The updated plain policy and skills/continuations refreshed from its failure distribution persist across rounds.

**Inner loop**: The policy reaches actualk-step states; its skill-conditioned form generates verified successful continuations. NLL trains a mixture of expert/plain-success/continuation data, then the next round resamples trajectories, updates skills, and regenerates data.

**Cross-round feedback and outer-loop boundary**: Gemini skill extraction and SFT rules are fixed, while the current policy changes later failure states, recoverable task sets, and training data. This is not one-time offline static-expert distillation.

**Feedback and evaluator**: The policy reaches actualk-step states; its skill-conditioned form generates verified successful continuations. NLL trains a mixture of expert/plain-success/continuation data, then the next round resamples trajectories, updates skills, and regenerates data.

**Evaluator access**: k1–20;1432 training tasks differ from the142-failed-task continuation subset. Training uses64H100; total iterations/trajectories/GPUh/independent seeds remain unknown. NLL trains successful continuations with prefix actions masked; no token-KL or online-RL claim.

**Acceptance rule**: The policy reaches actualk-step states; its skill-conditioned form generates verified successful continuations. NLL trains a mixture of expert/plain-success/continuation data, then the next round resamples trajectories, updates skills, and regenerates data.

**Independent replication unit**: Total collection rounds,trajectories and independent-training seeds/CI are unknown;3873 applies only to the STEP training configuration

**Comparison conditions and limitations**: Training optimizes NLL on fixed successful continuations;token KL or online RL feedback at newly executed student-continuation prefixes is unestablished. Verifiers and quality judges depend on executable success criteria and judgment reliability. Claimed separation from OSWorld Verified lacks an independent semantic-deduplication audit. The full benchmark count,sampling M,iteration count,total trajectories,teacher interactions,GPUh and independent seeds/confidence intervals are unspecified.

**Implementation scope**: The author Code entry is unknown.

**Sections and result tables**: Continuation collection and masked SFT objective;Section4.5;main/142-task continuation andv0→v1mixture tables;Appendix training configuration,Table9

The updated plain policy and skills/continuations refreshed from its failure distribution persist across rounds. The policy reaches actualk-step states; its skill-conditioned form generates verified successful continuations. NLL trains a mixture of expert/plain-success/continuation data, then the next round resamples trajectories, updates skills, and regenerates data. Gemini skill extraction and SFT rules are fixed, while the current policy changes later failure states, recoverable task sets, and training data. This is not one-time offline static-expert distillation. k1–20;1432 training tasks differ from the142-failed-task continuation subset. Training uses64H100; total iterations/trajectories/GPUh/independent seeds remain unknown. NLL trains successful continuations with prefix actions masked; no token-KL or online-RL claim.

## Procedural Memory Distillation: Online Reflection for Self-Improving Language Models

[Paper](https://arxiv.org/abs/2607.01480) · [PDF](https://arxiv.org/pdf/2607.01480v1)

Authors: Ye Liu; Srijan Bansal; Bo Pang; Yang Li; Zeyu Leo Liu; Yifei Ming; Zixuan Ke; Shafiq Joty; Semih Yavuz

Venue: NeurIPS 2026 Main

Read version: arXiv2607.01480v1,24pages;2026-07-01

first_arxiv_date: 2026-07-01; updated_date: 2026-07-01; first_public_date: 2026-07-01; conference_month: 2026-12

[Body](https://arxiv.org/pdf/2607.01480v1)

[Venue](https://neurips.cc/virtual/2026/poster/148323)

**Contribution**: PMD organizes successes,failures and feedback accumulated across student training batches into experience,insight and behavior memories for a training-time conditioned self-teacher. Fresh current-student trajectories receive reverse-KL supervision at the same student prefixes. Main evaluation uses the resulting student without external memory. 

**Mechanism**: Sample8 current-policy rollouts per prompt,update problem-specific experience and strategy/lesson insights,and retrieve global behaviors abstracted from semantic clusters. Eq7 applies reverse KL between the student-prefix distribution and a stop-gradient same-policy teacher conditioned on memory and current feedback. Experience stores at most5 successes+3 failures per problem;the global bank holds at most500 behaviors with default top3 retrieval through Qwen3-Embedding 0.6B. Main Eq3 describes epoch-level behavior updates,while Algorithm1 and the appendix give batch-level or per-step scheduling limits;source inspection is needed to resolve synchronization.

**Tasks, settings and metrics**: Qwen3-8B and OLMo3-Instruct-7B both use think-off. Four SciKnowEval subjects use answer-letter rewards and avg@16;LiveCodeBench v6 reports score@4. Table10 gives science train3901/test434 problems and coding train924/test131 problems. AppendixC.2 additionally describes half the unit tests for training versus fullv6 tests for evaluation;Table10 lists per-unit-test pass rate while the main text specifies sparse all-tests-pass rewards. Keep problem/test-case splits and mean scores/pass-any distinct;independent semantic or temporal decontamination is unknown.

**Principal results**: Science means increase from SDPO74.4 to77.2 for Qwen and69.5 to73.3 for OLMo;coding increases from47.9 to51.7 and45.0 to51.1. Relative gains are3.8%/5.5% in science and7.9%/13.6% in coding,distinct from percentage-point changes. Qwen transient memory gives science75.7/coding48.1 versus full PMD77.2/51.7;fixed memory gives65.0/47.5 and fixed policy54.0/35.9,with evaluation-time memory visibility retained separately. In16-rollout coverage analysis,2–4% of problems remain SDPO-only solves;coverage gains and strict set inclusion require separate interpretation.

**Training and search budget**: A single node uses8 H200143GB,FSDP and SGLang0.4,with a same-backbone memory extractor colocated on GPU7;the global behavior evolver is GPT-5.4. Both domains use20epochs/batch32/8rollouts/prompt2048/response8192/model18944 and validate every5steps. Science uses lr1e-5/warm10/mini32/α.5/top100;coding uses lr1e-6/warm0/mini1/α1/top20/EMA.01,with per-token IS. Keep full-vocabulary Eq7 separate from configured top-k approximations;tail and normalization conventions are unknown. Author Code is unverified;manage the readv1 separately from v2 dated2026-12-03 and any formal proceedings version.

**Ablations and controls**: Table3 Qwen science/code:PMD77.2/51.7,Transient75.7/48.1,persistence adds1.5/3.6pp;fixed memory65.0/47.5,fixed policy54.0/35.9. Frozen-policy prompt-memory visibility differs from memory-free main inference.

**Persistent improvement state**: Problem-level experience/insight,global behavior bank and student parameters persisted across training batches.

**Inner loop**: Current policy rollout -> verifier reward/feedback -> experience/insight update and periodic global abstraction -> memory-conditioned current-policy teacher on identical student prefixes -> reverse-KL gradient student update -> new rollouts in later batches/epochs.

**Cross-round feedback and outer-loop boundary**: Reflection/behavior abstraction,retrieval prompts and optimization rules remain fixed. GPT-5.4 abstracts global behaviors;stop-gradient fixes only the current target. Extractor weight-resynchronization timing is unknown.

**Feedback and evaluator**: Current policy rollout -> verifier reward/feedback -> experience/insight update and periodic global abstraction -> memory-conditioned current-policy teacher on identical student prefixes -> reverse-KL gradient student update -> new rollouts in later batches/epochs.

**Evaluator access**: Qwen3-8B and OLMo3-Instruct-7B both use think-off. Four SciKnowEval subjects use answer-letter rewards and avg@16;LiveCodeBench v6 reports score@4. Table10 gives science train3901/test434 problems and coding train924/test131 problems. AppendixC.2 additionally describes half the unit tests for training versus fullv6 tests for evaluation;Table10 lists per-unit-test pass rate while the main text specifies sparse all-tests-pass rewards. Keep problem/test-case splits and mean scores/pass-any distinct;independent semantic or temporal decontamination is unknown.

**Acceptance rule**: Current policy rollout -> verifier reward/feedback -> experience/insight update and periodic global abstraction -> memory-conditioned current-policy teacher on identical student prefixes -> reverse-KL gradient student update -> new rollouts in later batches/epochs.

**Independent replication unit**: Independent-training seeds,CI,total GPUh and complete external-call budget are unknown.

**Comparison conditions and limitations**: Evaluation mainly repeats a fixed problem distribution;problem-local memory,global behavior transfer and heterogeneous long-horizon tool environments need separate tests. Anti-shortcut rules reduce biology pattern-scanned contamination from about39% to3% under that filter definition. Keyword and single-example discourse analyses support style changes without establishing causal knowledge internalization;approximately160→440tokens comes from a hand-annotated matched example. On8 H200,median step time37.0→53.6seconds is1.45times and peak memory54.6→54.9GB;matched epochs do not match GPU budgets. Independent training seeds,confidence intervals,total GPUh and complete external behavior-abstraction costs are unreported.

**Implementation scope**: The author Code entry is unknown.

**Sections and result tables**: v1 Sections3–4/Eqs1–8,Tables2–3/7/10–11,Figures3–4;AppendicesB/C memory lifecycle and protocols.

PMD repeatedly samples a fixed training-task distribution, persists problem-level experience and insights plus a cross-problem behavior bank across optimization steps, and distills the resulting memory-conditioned same-policy teacher into evolving student parameters. Subsequent student attempts update memory again, yielding a training-time procedural-memory/policy feedback loop. The abstraction module, retrieval/prompt framework and optimization rule remain externally fixed; the main evaluation uses the final student without external memory.

