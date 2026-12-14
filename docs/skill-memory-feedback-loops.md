# Persistent skills, memory programs and experience feedback

[Catalogue](../README.md) · [Data and protocols](dataset-protocols.md)

## Harnessing LLM Agents with Skill Programs

[Paper](https://aclanthology.org/2026.emnlp-main.2086/) · [PDF](https://aclanthology.org/2026.emnlp-main.2086.pdf) · [Code](https://github.com/HolaYan/ExecutableSkills-HASP)

Authors: Hongjun Liu; Yifei Ming; Shafiq Joty; Chen Zhao

Venue: EMNLP 2026

Read version: Official proceedings PDF

formal_publication_month: 2026-10; conference_month: 2026-10

[Body](https://aclanthology.org/2026.emnlp-main.2086.pdf)

[Venue](https://aclanthology.org/2026.emnlp-main.2086/)

**Contribution**: Procedural functions use should_activate/intervene to inspect state and proposed actions, rewrite actions or inject context. Intervention timing, actions, correctness and outcomes support weighted SFT, rejection sampling and OPD. Candidate programs pass executability checks and multidimensional teacher review/revision. PF-only and teacher-assisted selection stay separate.

**Mechanism**: Procedural functions use should_activate/intervene to inspect state and proposed actions, rewrite actions or inject context. Intervention timing, actions, correctness and outcomes support weighted SFT, rejection sampling and OPD. Candidate programs pass executability checks and multidimensional teacher review/revision. PF-only and teacher-assisted selection stay separate.

**Tasks, settings and metrics**: Qwen2.5-7B-Instruct with LoRA; HotpotQA/2WikiMultiHopQA/MuSiQue; AIME24/AMC23/Game24; HumanEval/MBPP and enhanced tests, plus BigCodeBench full/hard. QA accuracy, math correctness and code pass rates have separate units.

**Principal results**: Web-task means move from multi-turn ReAct 31.2 to PF-only 51.0 (+19.8 percentage points) and teacher-assisted 56.2 (+25 points). Evolve+RS reaches 60.3 versus fixed-library RS 59.3; fixed-library OPD 62.5 exceeds evolving OPD 56.7. Math AgentFlow 51.5 exceeds HASP 45.4.

**Training and search budget**: Qwen2.5-7B-Instruct uses LoRA. Intervention timing, actions, correctness, and outcomes supply weighted-SFT, RS, and OPD training data. PF-only, teacher-assisted selection, and teacher-reference distillation have different supervision requirements.

**Ablations and controls**: Library-filtering ablations are 36.3 unfiltered, 48.8 executability only, 47.2 teacher only, and 60.3 with both gates. Fixed/evolving libraries and RS/OPD remain separate; the teacher-assisted 25-point gain is not PF-only.

**Persistent improvement state**: The Program Function library M persists across training intervals alongside student-policy updates. Revisions and new failure categories enter the next library only after two gates.

**Inner loop**: Remaining failures under the current checkpoint produce failure/repair patterns and candidate PFs. Parsing, interface, and mock checks precede five-dimensional teacher review/revision and M(r+1); PF-intervened traces also train RS/SFT/OPD variants.

**Cross-round feedback and outer-loop boundary**: The teacher, PF interface, gate weights/thresholds, and outer training recipes remain fixed. Persistent library/policy adaptation does not establish an autonomously upgraded teacher or optimizer.

**Feedback and evaluator**: Training/evaluation use verifiable QA, mathematics, and code outcomes. Executability and five-dimensional teacher review both govern library evolution; RS without teacher trajectories can still use a teacher-reviewed library.

**Evaluator access**: Training/evaluation use verifiable QA, mathematics, and code outcomes. Executability and five-dimensional teacher review both govern library evolution; RS without teacher trajectories can still use a teacher-reviewed library.

**Acceptance rule**: Parsing/interface/mock-execution checks precede five-dimensional teacher review and revision before admission to the next program library.

**Comparison conditions and limitations**: Executability does not establish semantic safety. RS without teacher trajectories can still use a teacher-reviewed library; OPD adds teacher references. Main pipelines retain runtime procedural guidance. Math AgentFlow 51.5 exceeds HASP 45.4. Results concern verifiable environments and a limited task range.

**Implementation scope**: Procedural skills, filtering/evolution, training and verifier directories; model weights, external data and cluster training dependencies are separate.

**Sections and result tables**: Sections 3–4, Tables 1–3 and limitations; PDF pp.3–7,9.

## Towards Self-Improving Error Diagnosis in Multi-Agent Systems

[Paper](https://aclanthology.org/2026.findings-acl.98/) · [PDF](https://aclanthology.org/2026.findings-acl.98.pdf)

Authors: Jiazheng Li; Emine Yilmaz; Bei Chen; Dieu-Thu Le

Venue: Findings of ACL 2026

Read version: ACL Anthology official PDF

formal_publication_month: 2026-07; conference_month: 2026-07

[Body](https://aclanthology.org/2026.findings-acl.98.pdf)

[Venue](https://aclanthology.org/2026.findings-acl.98/)

**Contribution**: Marks local MAST failure signals and prunes backward from terminal symptoms along information dependencies. Strategist hypothesizes, Investigator collects CodeExec/LogicProbe evidence, and Arbiter decides. Only high-confidence diagnoses passing tool rechecks enter structured experiential memory; retrieval requires a matching failure tag and similarity≥0.75.

**Mechanism**: Marks local MAST failure signals and prunes backward from terminal symptoms along information dependencies. Strategist hypothesizes, Investigator collects CodeExec/LogicProbe evidence, and Arbiter decides. Only high-confidence diagnoses passing tool rechecks enter structured experiential memory; retrieval requires a matching failure tag and similarity≥0.75.

**Tasks, settings and metrics**: TracerTraj code subset and algorithm/manual Who&When; Claude 3.7 Sonnet, GPT-OSS-120B and Qwen3-32B. Agent/Step top-1 macro-averages three datasets. Memory updates online; KodCode/MBPP/GSM8K/MATH support in-/cross-domain analyses.

**Principal results**: Claude step macro means are single judge 21.27→tool judge 24.73→ErrorProbe 41.90→memory 42.73%; memory-augmented manual Who&When is 29.30%. GPT-OSS step means move 25.83→31.10%. Claude no-memory Agent mean 56.33 trails single judge 57.03%.

**Training and search budget**: Claude 3.7 Sonnet, GPT-OSS-120B, and Qwen3-32B serve as diagnostic models. Each new trace is predicted before memory writing; multi-agent tool checks add latency.

**Ablations and controls**: Compare single judges, tool-augmented judges, ErrorProbe, and memory augmentation separately, with Agent and Step top-1 kept distinct. Qwen single-judge results are omitted for context truncation, preventing a full matched-budget ranking.

**Persistent improvement state**: Structured failure patterns, verification recipes, and recency/frequency/impact/delta statistics persist across failed traces.

**Inner loop**: A new trace first retrieves prior memory. The Investigator uses CodeExec/LogicProbe; only a high-confidence Arbiter verdict with successful Verify writes the next M_t. Cold starts revert to first-principles diagnosis.

**Cross-round feedback and outer-loop boundary**: The three roles, MAST taxonomy, tools, and write rule remain fixed. Persistent change lies in diagnostic experience, not an upgraded evaluation model or tool.

**Feedback and evaluator**: Strategist proposes hypotheses, Investigator uses CodeExec/LogicProbe, and Arbiter decides. Successful tool Verify and high confidence gate writes. Training/cross-domain analyses and online-memory order retain their respective protocols.

**Evaluator access**: Strategist proposes hypotheses, Investigator uses CodeExec/LogicProbe, and Arbiter decides. Successful tool Verify and high confidence gate writes. Training/cross-domain analyses and online-memory order retain their respective protocols.

**Acceptance rule**: Only high-confidence diagnoses passing tool Verify enter memory; retrieval requires matching failure tags and similarity≥0.75.

**Comparison conditions and limitations**: Localization metrics leave automated repair success separate. Reproducing a local anomaly does not identify unique causal responsibility. Explicit symptoms help while silent semantic faults remain difficult. Multi-agent checks add latency. Qwen single-judge is omitted for truncation, and streaming-memory evaluation is distinct from independent identically distributed examples.

**Authors and version**: Publisher metadata lists Thu Le; the official PDF lists Dieu-Thu Le. Both displayed forms are retained without inferring a rename or author-order change.

**Sections and result tables**: Sections 3–6/Algorithm 1/Tables 1–2 and Limitations; PDF pp.3–9.

## REINS: A Self-Evolving Agent Harness for Real-Time Trajectory Planning

[Paper](https://arxiv.org/abs/2611.10748) · [PDF](https://arxiv.org/pdf/2611.10748v1) · [Code](https://github.com/ZhihongCui/REINS)

Authors: Zhihong Cui; Hengyu Liu; Haoran Tang; Shijun Liu; Amir Taherkordi; Tor Skeie

Venue: NeurIPS 2026 poster

Read version: arXiv 2611.10748v1  [cs.RO]  7 Nov 2026

first_arxiv_date: 2026-11-07; updated_date: 2026-11-07; conference_month: 2026-12

[Body](https://arxiv.org/pdf/2611.10748v1)

[Venue](https://neurips.cc/virtual/2026/poster/153736)

**Contribution**: Prior-constrained tactical driving dynamics calibrate LLM knowledge into Neo4j rules. Runtime retrieves, scores and validates actions with model rollouts. Missing rules trigger asynchronous proposal/validation; weights stay fixed.

**Mechanism**: Prior-constrained tactical driving dynamics calibrate LLM knowledge into Neo4j rules. Runtime retrieves, scores and validates actions with model rollouts. Missing rules trigger asynchronous proposal/validation; weights stay fixed.

**Tasks, settings and metrics**: Four highway-env scenarios plus highD/rounD replay. Clean structured observations, five actions,100 steps/episode at 5Hz, 15 vehicles, five seeds. Recorded surrounding-vehicle motion leaves live closed-loop road deployment separate.

**Principal results**: Highway collision-episode rate is 5.67% versus Plan-R1 at 12.83%. Over 1000 online episodes, rules grow 88→145 and LLM-call rate falls 70.0→12.81%. Synchronous planning takes 2.4998 ms excluding asynchronous acquisition; a complete miss cycle takes about 1.59 seconds.

**Training and search budget**: Four highway-env scenarios plus highD/rounD replay; 100 steps per episode at 5 Hz, 15 vehicles, and 5 seeds. Rule acquisition/data calibration are asynchronous; 2.4998 ms synchronous latency is not end-to-end cost.

**Ablations and controls**: Plan-R1 collision rate, rule-lifecycle/call-rate changes, and synchronous/asynchronous latency are distinct comparison dimensions. Surrounding vehicles follow recorded highD/rounD motion; real-data replay does not establish live closed-loop road deployment.

**Persistent improvement state**: Rule-graph memory persists and expands across driving scenes/episodes; familiar scenes retrieve from memory without another LLM call.

**Inner loop**: A retrieval miss triggers LLM rule proposals, calibrated predicates and dynamics-rollout verification, then admission to memory for later scenes. Deployment experience changes future call paths.

**Cross-round feedback and outer-loop boundary**: The LLM, dynamics-learning pipeline, rule templates, calibration/verification/acquisition programs remain fixed. Persistent change is rule accumulation and call-rate adaptation, not autonomously rewritten safety proofs.

**Feedback and evaluator**: Clean structured traffic observations drive five-action planning. Dynamics-model rollouts and calibrated predicates verify new rules; acquisition also includes a novelty gate.

**Evaluator access**: Clean structured traffic observations drive five-action planning. Dynamics-model rollouts and calibrated predicates verify new rules; acquisition also includes a novelty gate.

**Acceptance rule**: Retrieval misses trigger asynchronous rule generation; predicate calibration, dynamics-rollout verification, and acquisition gates precede rule-graph writes.

**Independent replication unit**: Five simulation seeds, not five independent discoveries of a rule-learning algorithm

**Comparison conditions and limitations**: Validation depends on a correlational dynamics model. Rule compliance and real safety differ. Monotone rule count leaves miss-rate monotonicity unproved with confidence thresholds/reranking. Public acquisition also has a novelty gate; full protocol remains unreplicated.

**Implementation scope**: Dynamics/scoring training, planning/retrieval and rule proposal/calibration/storage; actual miss logic includes a novelty gate beyond text's empty-retrieval/confidence definition.

**Sections and result tables**: Sections 4–6; Tables 1–3; Appendix A.4.4; PDF pp.5–10, 18; acquirer.py.

## Are Online Skill and Memory Modules Always Worth Their Tokens? A Budget-Constrained Study of Web Agents

[Paper](https://aclanthology.org/2026.emnlp-main.1657/) · [PDF](https://aclanthology.org/2026.emnlp-main.1657.pdf) · [Code](https://github.com/ServiceNow/budget-constrained-web-agents) · [Project](https://sinahmr.github.io/budget-constrained-web-agents/)

Authors: Sina Hajimiri; Masih Aminbeidokhti; Jose Dolz; Ismail Ben Ayed; Issam H. Laradji; Spandana Gella; Nicolas Gontier

Venue: EMNLP 2026

Read version: EMNLP2026 proceedings PDF

conference_month: 2026-10

[Body](https://aclanthology.org/2026.emnlp-main.1657.pdf)

[Venue](https://aclanthology.org/2026.emnlp-main.1657/)

**Contribution**: Count actor prompt/output and workflow induction, skill synthesis, retrieval and verification. Compare ten-step augmented agents with fifteen-step plain agents and tree-pruned variants, then sweep horizons and repeated-task stability. Original empirical budget study rather than a new learned compressor. Auxiliary modules perform online inference. Evaluate three backbones and three repeated runs; offline skill amortization is outside the central setting.

**Mechanism**: Count actor prompt/output and workflow induction, skill synthesis, retrieval and verification. Compare ten-step augmented agents with fifteen-step plain agents and tree-pruned variants, then sweep horizons and repeated-task stability. Original empirical budget study rather than a new learned compressor. Auxiliary modules perform online inference. Evaluate three backbones and three repeated runs; offline skill amortization is outside the central setting.

**Tasks, settings and metrics**: WebArena655 tasks across four domains187/106/182/180, excludingMaps, with task-weighted success/totaltokens. WorkArena-L1 has33task types×3seeds forQwen3.6-27B. Any/All over three runs differs from one-run success.

**Principal results**: Gemini plain-agent mean is 44.78% success / 73.6k tokens versus AWM 39.34% / 99.3k. A Reddit horizon sweep can exceed AWM success within its token budget. GPT-mini plain 90.2k versus AWM 88.5k shows that horizon matching only approximates budget control.

**Training and search budget**: Three backbones and three repeated runs; WebArena has 655 tasks across four domains, and WorkArena-L1 has 33 types×3 seeds for Qwen3.6-27B only. The study measures online-module overhead rather than long-term amortization of offline skills.

**Ablations and controls**: Compare 10-step augmented methods with 15-step plain/tree-pruned variants, additionally sweeping horizons, matching pruning, and measuring Any/All stability over three runs. Actor and induction/synthesis/retrieval/verification tokens are all counted.

**Persistent improvement state**: Evaluated AWM/ASI/ReasoningBank methods extract and persist workflows, skills, and strategies from earlier trajectories for later tasks in a sequential stream. The study does not introduce a new recursive optimizer.

**Inner loop**: All module construction/retrieval/verification tokens are counted alongside actor input/output. Sequential learning modules are compared with an extended-horizon vanilla actor across three runs, including success/cost and Any/All.

**Cross-round feedback and outer-loop boundary**: This evaluates budgets and stability of persistent online learning with fixed weights and original update rules. Ten versus fifteen steps approximates budget control rather than enforcing exact per-task token equality.

**Feedback and evaluator**: AWM/ASI/ReasoningBank retain their original creation/retrieval/verification rules in sequential streams. All module LLM calls are counted, without hard per-task token matching.

**Evaluator access**: AWM/ASI/ReasoningBank retain their original creation/retrieval/verification rules in sequential streams. All module LLM calls are counted, without hard per-task token matching.

**Acceptance rule**: The evaluation study adds no acceptance algorithm; tested methods retain their original memory/skill-update rules.

**Independent replication unit**: Three repeated runs and three backbones; Any/All concern task outcomes across runs, not new optimizer-training repeats

**Total-cost scope**: Actor and induction/synthesis/retrieval/verification LLM tokens are counted;10/15 steps approximate budget control, without long-term offline-skill amortization

**Comparison conditions and limitations**: Tokens are not hard matched per task. Results concern self-contained online web tasks, not amortized offline reusable skills or strong cross-session dependencies. Source supports vanilla/AWM/ASI; complete ReasoningBank/WorkArena reproduction entry points remain unlocated.

**Sections and result tables**: EMNLP proceedings Sections 3.1–3.3/4–5, Tables 1–5; Sections 6/8 andAppendicesC–F Tables 6–8

## MemGen: Weaving Generative Latent Memory for Self-Evolving Agents

[Paper](https://arxiv.org/abs/2509.24704) · [PDF](https://arxiv.org/pdf/2509.24704v2) · [Code](https://github.com/KANABOON1/MemGen)

Authors: Guibin Zhang; Muxin Fu; Shuicheng YAN

Venue: ICLR 2026 Poster

Read version: 2509.24704v2

first_arxiv_date: 2025-09-29; updated_date: 2025-10-12; conference_month: 2026-04

[Body](https://arxiv.org/pdf/2509.24704v2)

[Venue](https://proceedings.iclr.cc/paper_files/paper/2026/hash/26407588dfb08e48c459c074ab6adb7d-Abstract-Conference.html)

**Contribution**: A frozen reasoner is augmented by separately trained LoRA trigger and weaver modules. At delimiter boundaries, the trigger decides whether the weaver generates K latent tokens for injection. Weaver SFT/GRPO, random/all-boundary trigger controls, cross-domain/sequential training, and whole-sequence cluster-removal interventions examine how learned latent experience affects deployment.

**Mechanism**: A frozen reasoner is augmented by separately trained LoRA trigger and weaver modules. At delimiter boundaries, the trigger decides whether the weaver generates K latent tokens for injection. Weaver SFT/GRPO, random/all-boundary trigger controls, cross-domain/sequential training, and whole-sequence cluster-removal interventions examine how learned latent experience affects deployment.

**Tasks, settings and metrics**: Nine datasets in five domains: TriviaQA/PopQA, ALFWorld, AQuA/GSM8K/MATH, GPQA, and KodCode/BigCodeBench; ScienceWorld/FEVER provide transfer. Backbones include Qwen-1.5B, Smol-3B, and Qwen3-8B. Each injected latent sequence uses K=2/4/8, with sensitivity 2→32. TriviaQA failures receive one manual label from eight categories; sequence means form four clusters, and a whole sequence is filtered when a target center is among its top10 vocabulary/center neighbors. Qwen3-8B ALFWorld SFT is 19.76 seconds / 83.59, versus MemGen 20.08 seconds / 85.82.

**Principal results**: On Qwen3-8B ALFWorld, MemGen-SFT gives 20.08 seconds / 85.82, ordinary SFT 19.76 seconds / 83.59, and vanilla 55.42 seconds. Faster than vanilla does not imply faster than SFT; training and judging costs remain separate.

**Training and search budget**: Train LoRA weaver and trigger separately while freezing the reasoner. Trigger training fixes the weaver and adds sparsity based on activation rates in high-reward trajectories. K=2/4/8 and sensitivity 2→32 count injected-sequence length rather than training samples.

**Ablations and controls**: Compare SFT/GRPO weavers, random/all-boundary triggers, cross-domain/sequential training, and whole-sequence removal across four clusters. Eight-category single-label TriviaQA analysis excludes out-of-category trajectories; no matched-token random-removal control isolates causal skill effects.

**Persistent improvement state**: Experience persists in weaver LoRA through SFT/GRPO. A trigger LoRA learns invocation timing from rewards on trajectories generated with current memory assistance; reasoner weights remain frozen.

**Inner loop**: Prior tasks/trajectories feed generated latent memory, a frozen reasoner executes, and task rewards update memory modules. Trigger training fixes the weaver and uses a sparsity penalty derived from activation rates on high-reward trajectories.

**Cross-round feedback and outer-loop boundary**: Memory parameters and invocation policies persist, not the individual task's latent tokens. Training algorithms/module definitions remain fixed; human-like cluster labels do not establish an autonomously upgraded improver.

**Feedback and evaluator**: Task trajectories and terminal rewards train memory modules; TriviaQA error analysis uses eight manual single-label categories, while the deployed reasoner remains parameter-frozen.

**Evaluator access**: Task trajectories and terminal rewards train memory modules; TriviaQA error analysis uses eight manual single-label categories, while the deployed reasoner remains parameter-frozen.

**Acceptance rule**: SFT/GRPO and trigger sparsity objectives update modules; no independent per-update non-regression gate is specified.

**Comparison conditions and limitations**: Experience is primarily internalized in weaver parameters, so the method is not parameter-update-free. Whole-cluster removal is an intervention, but single-label failure analysis excludes other trajectories and removes entire sequences without a matched-token random-removal control. It does not isolate independent causal skills. Table 7 is faster than vanilla but slower than SFT, excluding total training/judging cost.

**Implementation scope**: The author implementation includes weaver/trigger training and evaluation, ChatML/prompt-format corrections, and a multiround TriviaQA GRPO entry point.

**Version note**: The read v2 sidebar revision date is2025-10-12; the front page separately displays Date October14.

## From Interactions to Principles: Experience-Driven Self-Distillation for Evolving LLM Agents

[Paper](https://proceedings.mlr.press/v306/wu26bf.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/wu26bf/wu26bf.pdf) · [Code](https://github.com/Edaizi/EvolveR)

Authors: Rong Wu; Xiaoman Wang; Jianbiao Mei; Pinlong Cai; Daocheng Fu; Cheng Yang; Licheng Wen; Xuemeng Yang; Yufan Shen; Yuxin Wang; Botian Shi

Venue: ICML 2026 regular

Read version: PMLR306 wu26bf official PDF

first_arxiv_date: 2025-10-17; formal_publication_date: 2026-09-29; formal_publication_month: 2026-09; conference_month: 2026-07

[Body](https://raw.githubusercontent.com/mlresearch/v306/main/assets/wu26bf/wu26bf.pdf)

[Venue](https://proceedings.mlr.press/v306/wu26bf.html)

**Contribution**: EvolveR alternates parameter-frozen distillation of success/failure principles, semantic deduplication, and smoothed-utility pruning with parameter-updating online GRPO. Natural-language principles and triples link to trajectories, with top3 experience and top3 external-knowledge retrieval. Matched-weight retrieval-disabled, external-teacher, and SFT comparisons distinguish deployment memory from training history.

**Mechanism**: EvolveR alternates parameter-frozen distillation of success/failure principles, semantic deduplication, and smoothed-utility pruning with parameter-updating online GRPO. Natural-language principles and triples link to trajectories, with top3 experience and top3 external-knowledge retrieval. Matched-weight retrieval-disabled, external-teacher, and SFT comparisons distinguish deployment memory from training history.

**Tasks, settings and metrics**: Natural Questions/HotpotQA supply training; TriviaQA/PopQA/2Wiki/MuSiQue/Bamboogle are OOD, with seven-dataset macro EM 0.382 for 3B and 0.417 for 7B. For 3B, the trained system with experience retrieval disabled scores 0.340, experience-free RL 0.325, and the experience variant without GRPO 0.357. Training uses eight A100-80GB GPUs for 39.4 hours; roughly 14K principles support top3 retrieval at about 0.06 seconds. BGE-M3 similarity is 0.85 and pruning threshold 0.3.

**Principal results**: Seven-dataset macro EM is 0.382 for 3B and 0.417 for 7B. For 3B, the same trained weights without experience retrieval score 0.340; experience-free RL 0.325; experience without GRPO 0.357. Self-distillation gives 0.382 versus teacher 0.370 at 3B, while 0.5B/1.5B benefit more from the teacher.

**Training and search budget**: Offline frozen-policy principle distillation alternates with online GRPO; training uses 8 A100-80GB GPUs for 39.4 hours. About 14K principles, top3 experience and top3 knowledge, BGE-M3 similarity 0.85, and pruning 0.3 define the setting; 0.06 seconds is retrieval latency.

**Ablations and controls**: Separate same-trained-weight retrieval removal, experience-free RL, experience without GRPO, external teachers, and SFT. Table 4 prose calls 0.340 RL-only, but it is retrieval disabled after experience training; actual experience-free RL is 0.325.

**Persistent improvement state**: Principle memory and policy weights persist across phases/rounds. Success/failure trajectories generate principles and update their historical-use utility.

**Inner loop**: A frozen policy distills its own trajectories, principles are semantically deduplicated/integrated, online actions retrieve principles and external knowledge, and new trajectories drive GRPO updates before the next offline reflection/maintenance phase.

**Cross-round feedback and outer-loop boundary**: GRPO, retrieval/matching thresholds, maintenance prompts, and the historical-utility formula remain fixed. Policy/data/bank co-evolution does not establish learning-algorithm rewriting or causal credit for each principle.

**Feedback and evaluator**: NQ/Hotpot training sources are separate from five OOD datasets. Online actions retrieve experience and external knowledge; success/failure trajectories generate principles and train the policy.

**Evaluator access**: NQ/Hotpot training sources are separate from five OOD datasets. Online actions retrieve experience and external knowledge; success/failure trajectories generate principles and train the policy.

**Acceptance rule**: Semantic deduplication/integration uses historical utility (success+1)/(use+2) with pruning 0.3 and matching similarity 0.85.

**Total-cost scope**: Reported training uses8A100-80GB for39.4hours; retrieval latency~0.06seconds is separate from distillation/rollout/training cost

**Comparison conditions and limitations**: Utility (success+1)/(use+2) is a smoothed historical association, not causal credit per principle or confidence under drift. The 3B self-distillation result 0.382 exceeds teacher 0.370, while 0.5B/1.5B benefit more from teachers, limiting universal cognitive-alignment claims. The Table 4 prose label for 0.340 differs from its retrieval-disabled condition; true experience-free RL is 0.325. SFT/RL feedback and hyperparameters differ, so losses are not isolated alone.

**Implementation scope**: The fixed author implementation includes an experience vector bank and training/retrieval service configurations and entry points. README links point to NQ/Hotpot data,3B weights,and a Wikipedia index; external large assets require separate access.

**Version note**: Methods/experiments correspond to formal PMLR306 wu26bf; the older arXiv title EvolveR: Self-Evolving LLM Agents through an Experience-Driven Lifecycle is a version alias.

## MemRL: Self-Evolving Agents via Runtime Reinforcement Learning on Episodic Memory

[Paper](https://arxiv.org/abs/2601.03192) · [PDF](https://arxiv.org/pdf/2601.03192v2) · [Code](https://github.com/MemTensor/MemRL)

Authors: Shengtao Zhang; Jiaqian Wang; Ruiwen Zhou; Junwei Liao; Yuchen Feng; Zhuo Li; Yujie Zheng; Weinan Zhang; Ying Wen; Zhiyu Li; Feiyu Xiong; Yutao Qi; Bo Tang; Muning Wen

Venue: NeurIPS 2026 poster

Read version: 2601.03192v2

first_arxiv_date: 2026-01-06; updated_date: 2026-02-12; conference_month: 2026-12

[Body](https://arxiv.org/pdf/2601.03192v2)

[Venue](https://neurips.cc/virtual/2026/poster/154245)

**Contribution**: MemRL freezes the LLM and stores intent–experience–scalar-utility triples. A semantic gate precedes reranking by normalized similarity and Q. Terminal environment rewards update the injected entries through EMA, while new experience enters the persistent bank.

**Mechanism**: MemRL freezes the LLM and stores intent–experience–scalar-utility triples. A semantic gate precedes reranking by normalized similarity and Q. Terminal environment rewards update the injected entries through EMA, while new experience enters the persistent bank.

**Tasks, settings and metrics**: HLE uses 2500 questions for ten runtime rounds. OS/DB/BigCodeBench describe 7:3 partitions, with Table 9 totals distinct from realized splits. ALFWorld uses 3553 source experiences and 140 valid_seen tasks. Summary Mean CSR is 0.798, last-round SR 0.772, and FR 0.041; backbones differ across benchmarks.

**Principal results**: Reported Mean CSR is 0.798, final-round SR 0.772, and FR 0.041. CSR counts success at least once over ten rounds, final SR measures current performance, and FR uses current failures as denominator.

**Training and search budget**: LLM parameters remain frozen; terminal rewards update Q for multiple injected memories through EMA/Monte Carlo-style rules. HLE uses ten rounds on 2500 questions; ALF uses 3553 experiences and 140 valid_seen tasks.

**Ablations and controls**: Separate semantic recall/Q reranking, runtime updating, and frozen-bank held-out transfer. HLE cross-model reuse retains the same workload’s memory rather than evaluating fresh questions. Table 2 selects the best validation results.

**Persistent improvement state**: Intent–experience–Q triplets persist across tasks/runtime rounds. New experience enters later retrieval, and Q values of used entries update from terminal rewards.

**Inner loop**: Semantic recall and similarity/Q reranking guide frozen-LLM execution. Environmental rewards update Q through EMA/Monte Carlo-style rules and add memories for later tasks; frozen-bank transfer is evaluated separately.

**Cross-round feedback and outer-loop boundary**: The LLM and two-phase retrieval/utility-update algorithm remain fixed. Several injected memories share rewards, so historical Q is not independent item-level causal utility.

**Feedback and evaluator**: Current environment rewards update retrieved memories and add experience; held-out transfer also freezes the bank. HLE same-workload cross-model reuse remains separate from new-question generalization.

**Evaluator access**: Current environment rewards update retrieved memories and add experience; held-out transfer also freezes the bank. HLE same-workload cross-model reuse remains separate from new-question generalization.

**Acceptance rule**: A semantic gate precedes normalized-similarity/Q reranking. Terminal-reward EMA updates injected entries, with multiple memories sharing the return.

**Comparison conditions and limitations**: Several injected memories share terminal rewards, preventing independent causal credit. CSR is cumulative ten-round coverage rather than final accuracy; FR divides by current failures rather than previously solved tasks. Cross-model HLE reuses the same workload’s memory, and Table 2 selects best validation results. Fixed-distribution, repeated-visit, and frozen-evaluation assumptions do not guarantee permanent retention under drift.

**Sections and result tables**: Sections 3–5; Equations 1–7; Tables 1–3 and 9; Figures 4–5; selected Appendices A.1/B.1/C.1/E.3

## Darwinian Memory: A Training-Free Self-Regulating Memory System for GUI Agent Evolution

[Paper](https://proceedings.mlr.press/v306/mi26b.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/mi26b/mi26b.pdf)

Authors: Hongze Mi; Yibo Feng; Wenjie Lu; Song Cao; Jinyuan Li; Yanming Li; Xuelin Zhang; Haotian Luo; Songyang Peng; He Cui; Tengfei Tian; Jun Fang; Hua Chai; Naiqiang Tan

Venue: ICML 2026

Read version: pmlr-v306-mi26b official PDF

formal_publication_date: 2026-09-29; formal_publication_month: 2026-09; conference_month: 2026-07

[Body](https://raw.githubusercontent.com/mlresearch/v306/main/assets/mi26b/mi26b.pdf)

[Venue](https://proceedings.mlr.press/v306/mi26b.html)

**Contribution**: Index replayable subtrajectories by preconditions/goals. Reuse frequency, temporal decay, failure penalties, and cold-start protection determine survival values. Elbow-point pruning/expansion and risk suppression maintain the bank; shorter successful trajectories mutate entries through in-place replacement.

**Mechanism**: Index replayable subtrajectories by preconditions/goals. Reuse frequency, temporal decay, failure penalties, and cold-start protection determine survival values. Elbow-point pruning/expansion and risk suppression maintain the bank; shorter successful trajectories mutate entries through in-place replacement.

**Tasks, settings and metrics**: AndroidWorld has 116 tasks in 20 applications with repeated rounds and4 backbones including Qwen2.5-VL-72B. Matched PA-Lite 41.0→DMS66.4 is +25.4 percentage points. Metrics are SR, success-retention rate, replayed-action ratio, and normalized time conditioned on success. Dynamic storage uses a 1000-plan setting; removing self-regulation gives 39.2 versus full 66.4.

**Principal results**: Matched PA-Lite 41.0→DMS66.4 is +25.4 absolute percentage points. Removing self-regulation yields 39.2 versus full 66.4. Main baselines use multiround peaks while DMS uses the final round; time comparisons condition on successful trials.

**Training and search budget**: Model weights are unchanged. AndroidWorld uses 116 tasks/20 apps, repeated rounds, and 4 backbones. Storage uses a 1000-plan setting; ε-probability fresh exploration and3 accumulated failures can replace/remove entries.

**Ablations and controls**: Interpret self-regulation removal, dynamic storage, reuse/failure/age maintenance, and repeated-round retention separately. SRR conditions on success in the prior round, and MRR counts replayed atomic actions.

**Persistent improvement state**: Replayable subtrajectories with preconditions/goals persist across GUI tasks and repeated rounds, alongside reuse/time/failure statistics and risk.

**Inner loop**: Retrieved experience is replayed, with ε-probability fresh exploration. A shorter successful new trajectory replaces the old entry; failure penalties, temporal decay, and pruning then change later memory and retrieval.

**Cross-round feedback and outer-loop boundary**: Planner/Actor, verifier, mutation probability, and lifecycle formulas remain fixed. Calling generated plans ground-truth summaries does not remove hallucinations; History-First verification can produce correlated errors.

**Feedback and evaluator**: GUI preconditions/goals retrieve subtrajectories. History-First verification uses screenshots to veto strong contradictions; task failure can penalize several active memories together.

**Evaluator access**: GUI preconditions/goals retrieve subtrajectories. History-First verification uses screenshots to veto strong contradictions; task failure can penalize several active memories together.

**Acceptance rule**: Shorter successful trajectories can replace entries in place; survival values, elbow-point pruning/expansion, risk suppression, and3 accumulated failures govern lifecycle.

**Comparison conditions and limitations**: Plans remain generated and can hallucinate despite a ground-truth-summary label. History-First verification assumes success unless screenshots strongly contradict it; 3 accumulated failures do not establish independent-error probability PFN^K. Main baselines use multiround peaks while DMS uses its final round. SRR conditions on prior success, and time excludes failures. Shared task failures can penalize multiple active memories.

## XSkill: Continual Learning from Experience and Skills in Multimodal Agents

[Paper](https://arxiv.org/abs/2603.12056) · [PDF](https://arxiv.org/pdf/2603.12056v3) · [Code](https://github.com/XSkill-Agent/XSkill)

Authors: Guanyu Jiang; Zhaochen Su; Xiaoye Qu; Yi R. Fung

Venue: ICML 2026 regular

Read version: 2603.12056v3

first_arxiv_date: 2026-03-12; updated_date: 2026-07-01; formal_publication_date: 2026-09-29; formal_publication_month: 2026-09; conference_month: 2026-07

[Body](https://arxiv.org/pdf/2603.12056v3)

[Venue](https://proceedings.mlr.press/v306/jiang26aq.html)

**Contribution**: From image-grounded, answer-supervised multiple rollouts, infer action experiences and task skills separately. Success/failure cross-trajectory critiques drive merging, revision, and pruning. At inference, subtask retrieval rewrites experiences for the current image and adapts skills; cross-task and fixed-knowledge cross-model reuse are evaluated separately.

**Mechanism**: From image-grounded, answer-supervised multiple rollouts, infer action experiences and task skills separately. Success/failure cross-trajectory critiques drive merging, revision, and pruning. At inference, subtask retrieval rewrites experiences for the current image and adapts skills; cross-task and fixed-knowledge cross-model reuse are evaluated separately.

**Tasks, settings and metrics**: Train/test counts are VisualToolBench100/214, filtered TIR-Bench100/200, MMSearch-Plus100/211, and AgentVista100/109. MMBrowseComp130 is OOD only. Seed42 and Average@4/Pass@4 are specified separately. Experience uses 120 entries of 64 words, with a 1000-word skill threshold; single-component ablations use the same Gemini Pro backbone.

**Principal results**: In VisualToolBench transfer with Qwen235B/32B, Average@4 remains below the tool baseline while Pass@4 improves. Typical-attempt performance and four-attempt coverage do not jointly establish universal transfer gains.

**Training and search budget**: Training answers and four rollouts per task support experience/skill accumulation; seed42, 120 experiences of 64 words, and a 1000-word skill threshold define the setting. Visual adaptation and knowledge-management calls also incur costs.

**Ablations and controls**: Single-component ablations use the same Gemini Pro backbone, with separate cross-task and fixed-knowledge cross-model reuse. Baselines share data/backbones but retain their own retrieval counts/content lengths, leaving tokens unmatched.

**Persistent improvement state**: Markdown skills and JSON experiences accumulate across training tasks; merge/modify/delete persistently change their contents. Test-time visual adaptation consumes the accumulated bank.

**Inner loop**: Training answers and multiple rollouts drive visual summaries, success/failure critiques, and skill/experience consolidation. Histories of the used K_adapted/E_ret feed the next accumulation stage to guide later critique and revision.

**Cross-round feedback and outer-loop boundary**: MLLMexec/MLLMkb roles, prompts, and retrieval/length thresholds remain fixed. Stronger external knowledge management, training answers, and four rollouts are supervision/budget conditions; cross-rollout critique is not controlled causal attribution.

**Feedback and evaluator**: Training answers and image-grounded multiple rollouts support success/failure critique and bank updates; tests adapt and consume the existing bank for current images.

**Evaluator access**: Training answers and image-grounded multiple rollouts support success/failure critique and bank updates; tests adapt and consume the existing bank for current images.

**Acceptance rule**: Success/failure critiques drive merge/modify/delete; histories of actual use return to accumulation, with fixed retrieval/length thresholds.

**Comparison conditions and limitations**: Cross-trajectory criticism is not controlled causal attribution. Qwen235B/32B VisualToolBench transfer improves Pass@4 while Average@4 trails the tool baseline. Baselines share data/backbones but retain default retrieval counts/content lengths, without strict token matching. Training answers, four rollouts, stronger external knowledge managers, and visual-adaptation costs remain supervision/budget conditions.

**Implementation scope**: Experience critique/retrieval/management,skill construction,visual analysis,accumulation/inference entry points,and prompts/tools are included. Example tasks do not constitute complete five-benchmark splits or accumulated banks. External model/search services are required.

**Authors and version**: The formal record uses Yi R. Fung; the read arXiv v3 first page uses Yi R. (May) Fung, retained as a name-form variant.

## PEAM: Parametric Embodied Agent Memory for Continual Skill Learning via Internalization of Experience in Minecraft

[Paper](https://aclanthology.org/2026.findings-emnlp.1326/) · [PDF](https://aclanthology.org/2026.findings-emnlp.1326.pdf)

Authors: Yuchen Guo; Junli Gong; Weicheng Wang; Hongmin Cai; Yiu-ming Cheung; Weifeng Su

Venue: Findings of EMNLP 2026

Read version: Findings EMNLP2026 official1326 (14p)

conference_month: 2026-10

[Body](https://aclanthology.org/2026.findings-emnlp.1326.pdf)

[Venue](https://aclanthology.org/2026.findings-emnlp.1326/)

**Contribution**: A slow planner generates and verifies code; matched-context failure/successful-correction pairs jointly train category-isolated LoRA through BC+DPO. PV selects candidates and STC compares current with historical failure rates to schedule consolidation. Fast-path failures fall back to the slow planner.

**Mechanism**: A slow planner generates and verifies code; matched-context failure/successful-correction pairs jointly train category-isolated LoRA through BC+DPO. PV selects candidates and STC compares current with historical failure rates to schedule consolidation. Fast-path failures fall back to the slow planner.

**Tasks, settings and metrics**: Minecraft1.19 uses11 tasks×3 seeds=33 trials. PEAM succeeds23/33=69.7%, versus Voyager18/33=54.5%, with reported Wilson95%CI[53.0,83.4]. Inference is3.2seconds/call and4.6Ktokens/task. Valid output formats are DPO-only0/12 versus BC+DPO12/12. Consolidation costs and inference savings are separate.

**Principal results**: 11 tasks×3 seeds give33 trials; success23/33=69.7% versus Voyager18/33=54.5%, with Wilson95%CI[53.0,83.4]. Inference is3.2seconds/call and4.6Ktokens/task. DPO-only valid format0/12 versus BC+DPO12/12; within-category BWT is−2.5 points.

**Training and search budget**: The slow path generates/verifies corrective code. Matched-context failure/success pairs train the category LoRA with BC+DPO; the pre-update fast policy becomes the next DPO reference. Consolidation and inference costs remain separate.

**Ablations and controls**: DPO-only and BC+DPO format comparisons; PV grid-searched weights and STC fixed statistical hyperparameters. Isolation of craft/gather/combat does not remove within-category forgetting; navigation has no usable correction pairs.

**Persistent improvement state**: Category-isolated LoRA adapters and internalized skills P persist across tasks/consolidation cycles; the current fast policy is snapshotted as the next DPO reference.

**Inner loop**: Fast-path failure invokes slow fallback and successful correction, which enters episodic E. Matched failure/correction pairs pass PV+STC selection before BC+DPO updates the category adapter; later tasks again try the fast path.

**Cross-round feedback and outer-loop boundary**: The slow model, route categories/thresholds, PV weights, STC statistics, and BC/DPO algorithms remain fixed. Slow-planner corrections are external, but fast-policy failures feed back into new internalization, unlike fixed offline expert distillation.

**Feedback and evaluator**: Fast-path failures invoke slow fallback and successful corrections enter episodes; PV+STC select matched failure/success pairs for training.

**Evaluator access**: Fast-path failures invoke slow fallback and successful corrections enter episodes; PV+STC select matched failure/success pairs for training.

**Acceptance rule**: PV selects candidates and STC triggers consolidation relative to historical failure rates; only the corresponding category adapter updates, with slow fallback on failure.

**Independent replication unit**: 11tasks×3seeds=33trials, not33 independent complete consolidation trainings

**Comparison conditions and limitations**: Only crafting/gathering/combat have usable corrections; navigation does not. Category isolation differs from within-category retention, with BWT−2.5 points. STC keeps fixed statistical hyperparameters and PV weights use grid search; distribution stability mainly uses trajectory reslicing. Small33-trial samples and differing single/8-A100 service descriptions limit generalization/efficiency interpretation.

## Unified Context Evolution for LLM Agents

[Paper](https://aclanthology.org/2026.emnlp-main.2188/) · [PDF](https://aclanthology.org/2026.emnlp-main.2188.pdf)

Authors: Zixuan Zhu; Yitong Hu; Yong Dai; Junfeng Fang; Chunyang Jiang; Senkang Hu; Yuzhi Zhao

Venue: EMNLP 2026

Read version: EMNLP2026 official2188 (29p)

formal_publication_month: 2026-10; conference_month: 2026-10

[Body](https://aclanthology.org/2026.emnlp-main.2188.pdf)

[Venue](https://aclanthology.org/2026.emnlp-main.2188/)

**Contribution**: Represent Memory, Strategy, Workflow, and Skill as four ECU types. Retrieve by task type/context, score cumulative usage outcomes, and generate/clean entries. KYS allocates generation budgets using coverage gaps and historical yield; evaluation trajectories never update the experience bank.

**Mechanism**: Represent Memory, Strategy, Workflow, and Skill as four ECU types. Retrieve by task type/context, score cumulative usage outcomes, and generate/clean entries. KYS allocates generation budgets using coverage gaps and historical yield; evaluation trajectories never update the experience bank.

**Tasks, settings and metrics**: ALFWorld134 tasks and WebShop100 use k=2 stratified collection/evaluation. Evolution runs5/11 cycles with one attempt per task/cycle in the main method. Peak ALF success75.4→96.3%; WebShop score45.1→61.3 and success30→42%. Reflexion uses pass@3, leaving budgets unmatched. The generator is GPT-5.2; complete runs use tens of thousands of actor calls.

**Principal results**: Peak ALF success75.4→96.3%; WebShop task score45.1→61.3 and success30→42%. Single-Workflow ALF97.0 exceeds four-type96.3; KYS and uniform allocation both reach97.8 in their comparison.

**Training and search budget**: k=2 stratified collection/evaluation,5/11cycles, and one attempt per task/cycle. GPT-5.2 generates entries; complete runs use tens of thousands of actor calls across generation, collection, and evaluation.

**Ablations and controls**: Separate four-type/single-type ECU and KYS/uniform-budget controls. Alternative actors are GPT-4.1-mini reasoning-prompt variants, each evolving its own bank, rather than frozen-bank cross-model transfer.

**Persistent improvement state**: Four ECU types and global/type-conditional usage statistics persist across cycles. Collection outcomes change fitness, next-cycle generation budgets, and cleanup.

**Inner loop**: Evaluate freezes the bank; Collect supplies outcomes and usage counts; KYS allocates by coverage/quality and historical yield; generation and deduplication/cleanup produce the next cycle. Evaluation trajectories never update memory.

**Cross-round feedback and outer-loop boundary**: The actor, generator, four-type definitions, KYS fusion/EMA, and fitness formula remain fixed. Cumulative use association is not causal credit per ECU; separately evolved prompt-variant banks are not frozen-bank cross-model transfer.

**Feedback and evaluator**: Evaluate freezes the bank; only Collect traces update statistics. KYS budgets by coverage/quality and historical yield, followed by generation/deduplication/cleanup.

**Evaluator access**: Evaluate freezes the bank; only Collect traces update statistics. KYS budgets by coverage/quality and historical yield, followed by generation/deduplication/cleanup.

**Acceptance rule**: Cumulative-use fitness guides generation, deduplication, and cleanup; four-type definitions, EMA/KYS fusion, and outer scheduling remain fixed.

**Comparison conditions and limitations**: Scores accumulate outcomes conditional on use, not causal credit per ECU or recent-drift detection. Alternative actors are reasoning-prompt variants of GPT-4.1-mini and evolve separate banks, rather than transferring a fixed skill bank across models. Reported peaks differ from independently selected final generalization. Single-Workflow ALF97.0 exceeds four-type96.3; KYS/uniform allocation both reach97.8.

