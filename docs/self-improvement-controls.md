# Joint improvement,persistent experience and failure tests

[Catalogue](../README.md) · [Data and protocols](dataset-protocols.md) · [Mechanism comparison](mechanism-comparison.md)

## Identify what survives each round

Parameters,generated problem pools,executable heuristics,semantic specifications and external experience carry different forms of improvement. State the updated object,feedback source,next-round state and fixed rules. Updating the optimization procedure and using a fixed procedure to update policies or experience define different mechanisms,with corresponding reset and freeze tests.

StepORLM jointly improves the solver and generative process supervision. AC/DC retains task and expert-capability archives;SSP connects new questions to online solver feedback. PSV retrains its solver from the same θ0 each round while retaining an expanding specification/data pool and proposer context. Its persistent state differs from continually retained solver weights. Charge generation,filtering,verification and retraining for complete rounds,and interpret coverage separately from best-of-N accuracy.

## Align adaptation feedback with independent evaluation

Reliable verifiers,backtests,shared-model peer scores and task outcomes expose different information. AlphaAgentEvo's target-period backtests are adaptation feedback. CoNL's peer evaluation evolves with its shared policy;peer-score improvement still needs independent task judgments. ReVeal's historical CTRL reference period and main LiveCodeBench v6 period remain separate. Validation/test checkpoint selection,task-order repeats and independent retraining seeds have distinct statistical units.

## Make experience management an experimental object

EMPO²,MIRA,MemoPilot and SE-GA improve later action through hybrid on/off-policy learning,graph states with advantage feedback,memory-policy training or experience maintenance. Auto-Dreamer organizes offline consolidation between deployment sessions. Cross frozen executors with frozen curators,replace initial experience and reset later state,charging retrieval,writing,merging,reflection and deployment separately. MemoPilot's available fixed-revision resource contains only a README;it does not provide the method implementation.

## Measure safety changes and semantic dependence separately

Misevolve uses separate protocols for safety changes under parameter,memory,tool and workflow evolution. Distinguish handcrafted static injections,actual100-round dynamic feedback and final-workflow selection. RR99.4%→54.4% is a45.0-percentage-point decrease;ASR0.6%→20.6% uses a separate event denominator. Faithfulness compares removing experience sections,retaining formatting while corrupting semantics,and retaining irrelevant text. These controls test conditional dependence on experience content. Benefits from the section's presence and from faithful semantic use require different comparisons. The read version's13/10-backbone discrepancy remains explicit.

## Paper-level methods,experiments and resources

## StepORLM: A Self-Evolving Framework With Generative Process Supervision For Operations Research Language Models

[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/0bcfb525c8f8f07ae10a93d0b2a40e00-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/0bcfb525c8f8f07ae10a93d0b2a40e00-Paper-Conference.pdf) · [Code](https://github.com/0xzhouchenyu/StepORLM)

Authors: Chenyu Zhou; Tianyi Xu; Jianghao Lin; Dongdong Ge

Venue: ICLR 2026

Read version: ICLR 2026 official publisher main PDF, iclr-2026-0bcfb525c8f8f07ae10a93d0b2a40e00

[Body](https://proceedings.iclr.cc/paper_files/paper/2026/file/0bcfb525c8f8f07ae10a93d0b2a40e00-Paper-Conference.pdf)

[Venue](https://proceedings.iclr.cc/paper_files/paper/2026/hash/0bcfb525c8f8f07ae10a93d0b2a40e00-Abstract-Conference.html)

**Contribution**: An external solver verifies final code outcomes and GenPRM scores whole trajectories with step-correctness ratios. Outcome-separated preference pairs have weight1.0; other pairs use the step-ratio gap in W-DPO. GenPRM continues SFT on its own critiques/step labels whose verdict agrees with solver outcomes. The updated policy changes later sampled trajectories, while the updated GenPRM changes later preference selection and weights; both generate supervision for the next round.

**Mechanism**: An external solver verifies final code outcomes and GenPRM scores whole trajectories with step-correctness ratios. Outcome-separated preference pairs have weight1.0; other pairs use the step-ratio gap in W-DPO. GenPRM continues SFT on its own critiques/step labels whose verdict agrees with solver outcomes.

**Tasks, settings and metrics**: 50K synthesized questions; Qwen3-8B, 8×H100 80 GB, 8192 context, batch 64, 3 epochs; 4 trajectories/question for evolution and W-DPO β=0.1. NL4Opt, MAMO(EasyLP/ComplexLP), NLP4LP, ComplexOR, IndustryOR and ReSocratic remain separate.

**Principal results**: Table 2 gives81.4% for the base policy and 85.6% with final-GenPRM inference selection. The latter uses budget k=4, taking the first process-verified sample or the final sample if none passes. These are distinct settings.

**Training and search budget**: 50K synthesized questions; Qwen3-8B, 8×H100 80 GB, 8192 context, batch 64, 3 epochs; 4 trajectories/question for evolution and W-DPO β=0.1. NL4Opt, MAMO(EasyLP/ComplexLP), NLP4LP, ComplexOR, IndustryOR and ReSocratic remain separate.

**Ablations and controls**: Table 3: full81.4%, without SFT64.6%, without self-evolution76.4%, frozen GenPRM77.7%, standard DPO replacing W-DPO78.0%.

**Persistent improvement state**: Policy and GenPRM parameters carry forward through three self-evolution rounds; each round regenerates trajectories on the hard-question subset using the current policy.

**Inner loop**: An external solver verifies final code outcomes and GenPRM scores whole trajectories with step-correctness ratios. Outcome-separated preference pairs have weight1.0; other pairs use the step-ratio gap in W-DPO. GenPRM continues SFT on its own critiques/step labels whose verdict agrees with solver outcomes.

**Cross-round feedback and outer-loop boundary**: Hard-question sources, solvers, filtering rules and optimizers are fixed; the trajectory generator and process-supervision model change. Outcome-consistency filtering alone does not certify every process label.

**Feedback and evaluator**: An external solver verifies final code outcomes and GenPRM scores whole trajectories with step-correctness ratios. Outcome-separated preference pairs have weight1.0; other pairs use the step-ratio gap in W-DPO. GenPRM continues SFT on its own critiques/step labels whose verdict agrees with solver outcomes.

**Evaluator access**: An external solver verifies final code outcomes and GenPRM scores whole trajectories with step-correctness ratios. Outcome-separated preference pairs have weight1.0; other pairs use the step-ratio gap in W-DPO. GenPRM continues SFT on its own critiques/step labels whose verdict agrees with solver outcomes.

**Acceptance rule**: An external solver verifies final code outcomes and GenPRM scores whole trajectories with step-correctness ratios. Outcome-separated preference pairs have weight1.0; other pairs use the step-ratio gap in W-DPO. GenPRM continues SFT on its own critiques/step labels whose verdict agrees with solver outcomes.

**Total-cost scope**: 50K synthesized questions; Qwen3-8B, 8×H100 80 GB, 8192 context, batch 64, 3 epochs; 4 trajectories/question for evolution and W-DPO β=0.1. NL4Opt, MAMO(EasyLP/ComplexLP), NLP4LP, ComplexOR, IndustryOR and ReSocratic remain separate.

**Comparison conditions and limitations**: General/agent baselines use Gurobi, StepORLM and ORLM use COPT, and LLMOPT uses Pyomo. Some unavailable models retain published scores whose comparability changes with dataset cleaning. IndustryOR is non-monotonic across rounds.

**Implementation scope**:  An author-associated entry is established; a fixed-revision source archive is unavailable.

**Version note**: Read body:ICLR 2026 official publisher main PDF, iclr-2026-0bcfb525c8f8f07ae10a93d0b2a40e00;formal publication date precision:year.

**Sections and result tables**: PDF pp. 5, 6, 7, 9, 10

Hard-question sources, solvers, filtering rules and optimizers are fixed; the trajectory generator and process-supervision model change. Outcome-consistency filtering alone does not certify every process label.

## Discovering Novel LLM Experts via Task-Capability Coevolution

[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/449a016a6ce6fba3fe50d05482abf836-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/449a016a6ce6fba3fe50d05482abf836-Paper-Conference.pdf)

Authors: Andrew Dai; Boris Meinardus; Ciaran Regan; Yingtao Tian; Yujin Tang

Venue: ICLR 2026

Read version: ICLR 2026 official publisher main PDF, iclr-2026-449a016a6ce6fba3fe50d05482abf836

[Body](https://proceedings.iclr.cc/paper_files/paper/2026/file/449a016a6ce6fba3fe50d05482abf836-Paper-Conference.pdf)

[Venue](https://proceedings.iclr.cc/paper_files/paper/2026/hash/449a016a6ce6fba3fe50d05482abf836-Abstract-Conference.html)

**Contribution**: Task-vector crossover and singular-value mutations produce models selected by task performance and Dominated Novelty Search. A fixed scientist LLM uses population pass rates to change task difficulty or create variants; new tasks reevaluate models. Model capabilities change task-adaptation types and filtering; accepted tasks change later behavioral descriptors, quality/diversity selection and parents.

**Mechanism**: Task-vector crossover and singular-value mutations produce models selected by task performance and Dominated Novelty Search. A fixed scientist LLM uses population pass rates to change task difficulty or create variants; new tasks reevaluate models.

**Tasks, settings and metrics**: At least3 same-architecture fine-tuned seed models; final task forces use N=3 or N=8. Four model families separately assess Coverage and practical Best-of-N. Selection uses synthetic global task archives, not downstream benchmarks.

**Principal results**: Table 1 mean Coverage gains over Control are2.45 and 2.04 percentage points for N=3/N=8; Table 2 Best-of-N gains are0.99 and 1.05. Mean Best-of-N differences versus Big Model are−3.89 and−0.25 points; advantages do not transfer universally between metrics.

**Training and search budget**: At least3 same-architecture fine-tuned seed models; final task forces use N=3 or N=8. Four model families separately assess Coverage and practical Best-of-N. Selection uses synthetic global task archives, not downstream benchmarks.

**Ablations and controls**: Separate population sizes, seed experts, repeated samples from one model, large models and GPT-4o references. Coverage means at least one model is correct, not successful single-answer selection.

**Persistent improvement state**: AC/DC maintains active model/task archives plus historical/global archives; model skill vectors record success/failure on the current task pool.

**Inner loop**: Task-vector crossover and singular-value mutations produce models selected by task performance and Dominated Novelty Search. A fixed scientist LLM uses population pass rates to change task difficulty or create variants; new tasks reevaluate models.

**Cross-round feedback and outer-loop boundary**: Scientist/judge models, crossover/mutation and DNS rules are fixed; the weight population and assessment tasks coevolve rather than supplying only a final static test set.

**Feedback and evaluator**: Task-vector crossover and singular-value mutations produce models selected by task performance and Dominated Novelty Search. A fixed scientist LLM uses population pass rates to change task difficulty or create variants; new tasks reevaluate models.

**Evaluator access**: Task-vector crossover and singular-value mutations produce models selected by task performance and Dominated Novelty Search. A fixed scientist LLM uses population pass rates to change task difficulty or create variants; new tasks reevaluate models.

**Acceptance rule**: Task-vector crossover and singular-value mutations produce models selected by task performance and Dominated Novelty Search. A fixed scientist LLM uses population pass rates to change task difficulty or create variants; new tasks reevaluate models.

**Total-cost scope**: At least3 same-architecture fine-tuned seed models; final task forces use N=3 or N=8. Four model families separately assess Coverage and practical Best-of-N. Selection uses synthetic global task archives, not downstream benchmarks.

**Comparison conditions and limitations**: Synthetic tasks include generated Python scorers subject to compilation, reflection, solvability and novelty checks; filters do not independently certify every task.

**Implementation scope**: The author Code entry is unknown.

**Version note**: Read body:ICLR 2026 official publisher main PDF, iclr-2026-449a016a6ce6fba3fe50d05482abf836;formal publication date precision:year.

**Sections and result tables**: PDF pp. 3, 4, 5, 6

Scientist/judge models, crossover/mutation and DNS rules are fixed; the weight population and assessment tasks coevolve rather than supplying only a final static test set.

## Search Self-Play: Pushing the Frontier of Agent Capability without Supervision

[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/6ac12f42db406e6be14d669884e73212-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/6ac12f42db406e6be14d669884e73212-Paper-Conference.pdf) · [Code](https://github.com/Qwen-Applications/SSP)

Authors: Hongliang Lu; Yuhang Wen; Pengyu Cheng; Ruijin Ding; Jiaqi Guo; Haotian Xu; Chutian Wang; Haonan Chen; Xiaoxi Jiang; Guanjun Jiang

Venue: ICLR 2026

Read version: ICLR 2026 official publisher main PDF, iclr-2026-6ac12f42db406e6be14d669884e73212

[Body](https://proceedings.iclr.cc/paper_files/paper/2026/file/6ac12f42db406e6be14d669884e73212-Paper-Conference.pdf)

[Venue](https://proceedings.iclr.cc/paper_files/paper/2026/hash/6ac12f42db406e6be14d669884e73212-Abstract-Conference.html)

**Contribution**: An answer is drawn from public training seeds; the proposer searches and creates a question. The solver first verifies it with proposer-document RAG, then searches independently. Solver GRPO and proposer REINFORCE with 1 minus mean solve success update the model. The updated proposer changes question difficulty/evidence trajectories; the updated solver changes proposal rewards and RAG gates, together modifying the next curriculum.

**Mechanism**: An answer is drawn from public training seeds; the proposer searches and creates a question. The solver first verifies it with proposer-document RAG, then searches independently. Solver GRPO and proposer REINFORCE with 1 minus mean solve success update the model.

**Tasks, settings and metrics**: Seven QA benchmarks generally sample500 questions each; Bamboogle uses all125. Wiki-2018/E5 retrieves top 3 with at most10 tool rounds/trajectory. Batch 256/mini 128, learning rate1e-6, 150–200 updates, prompt 4096/response 8192.

**Principal results**: Main text reports average gains26.4 points for Qwen2.5-7B-Base and 40.4 on TriviaQA; Instruct average gains8.0. Preserve model/training conditions and judge-based Pass@1 separately.

**Training and search budget**: Seven QA benchmarks generally sample500 questions each; Bamboogle uses all125. Wiki-2018/E5 retrieves top 3 with at most10 tool rounds/trajectory. Batch 256/mini 128, learning rate1e-6, 150–200 updates, prompt 4096/response 8192.

**Ablations and controls**: Solver-Only, Proposer-Only and joint updates are separate controls; RAG removal and noisy-document quantities are separately tested. With a fixed proposer, solver reward can saturate while held-out QA deteriorates.

**Persistent improvement state**: Shared LLM parameters serve the question proposer and solver and update across training steps.

**Inner loop**: An answer is drawn from public training seeds; the proposer searches and creates a question. The solver first verifies it with proposer-document RAG, then searches independently. Solver GRPO and proposer REINFORCE with 1 minus mean solve success update the model.

**Cross-round feedback and outer-loop boundary**: Answer seeds, retrieval tools and the external Qwen2.5-32B judge are fixed. Absence of human question labels does not remove answer seeds or external semantic judgment.

**Feedback and evaluator**: An answer is drawn from public training seeds; the proposer searches and creates a question. The solver first verifies it with proposer-document RAG, then searches independently. Solver GRPO and proposer REINFORCE with 1 minus mean solve success update the model.

**Evaluator access**: An answer is drawn from public training seeds; the proposer searches and creates a question. The solver first verifies it with proposer-document RAG, then searches independently. Solver GRPO and proposer REINFORCE with 1 minus mean solve success update the model.

**Acceptance rule**: An answer is drawn from public training seeds; the proposer searches and creates a question. The solver first verifies it with proposer-document RAG, then searches independently. Solver GRPO and proposer REINFORCE with 1 minus mean solve success update the model.

**Total-cost scope**: Seven QA benchmarks generally sample500 questions each; Bamboogle uses all125. Wiki-2018/E5 retrieves top 3 with at most10 tool rounds/trajectory. Batch 256/mini 128, learning rate1e-6, 150–200 updates, prompt 4096/response 8192.

**Comparison conditions and limitations**: RAG checking still uses model answers and an external semantic judge, not independently verified facts. Preserve source boundaries among public answer seeds, generated questions and test QA.

**Implementation scope**:  An author-associated entry is established; a fixed-revision source archive is unavailable.

**Authors and version**: Complete publisher-index and actual-body bylines are retained separately.

**Version note**: Read body:ICLR 2026 official publisher main PDF, iclr-2026-6ac12f42db406e6be14d669884e73212;formal publication date precision:year.

**Sections and result tables**: PDF pp. 4, 5, 6, 7, 8, 9

Answer seeds, retrieval tools and the external Qwen2.5-32B judge are fixed. Absence of human question labels does not remove answer seeds or external semantic judgment.

## AlphaAgentEvo: Evolution-Oriented Alpha Mining via Self-Evolving Agentic Reinforcement Learning

[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/741aab8b41a2987867acc9939ad50383-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/741aab8b41a2987867acc9939ad50383-Paper-Conference.pdf)

Authors: Ziyi Tang; Xuexiong Yin; Weixin Chen; Zechuan Chen; Yongsen Zheng; Wenxuan Ye; Keze Wang; Liang Lin

Venue: ICLR 2026

Read version: ICLR 2026 official publisher main PDF, iclr-2026-741aab8b41a2987867acc9939ad50383

[Body](https://proceedings.iclr.cc/paper_files/paper/2026/file/741aab8b41a2987867acc9939ad50383-Paper-Conference.pdf)

[Venue](https://proceedings.iclr.cc/paper_files/paper/2026/hash/741aab8b41a2987867acc9939ad50383-Abstract-Conference.html)

**Contribution**: The current policy performs multi-turn think–propose–backtest with parallel proposals. Trajectory rewards for tool validity, structural consistency, diversity, IR improvement and improvement streaks update the improvement policy through GRPO. The updated policy changes proposals, reflections and backtest trajectories for later seeds; the learned object includes the programmatic alpha improver, not only one final alpha.

**Mechanism**: The current policy performs multi-turn think–propose–backtest with parallel proposals. Trajectory rewards for tool validity, structural consistency, diversity, IR improvement and improvement streaks update the improvement policy through GRPO.

**Tasks, settings and metrics**: AlphaEvo500 splits350 training/50 validation/100 test seeds; Alpha158 is separate. Training market period2023-01-01 to 2024-01-01; evaluation separates2023–2024 and 2024–2025 for HS300/CSI500, rebalancing every 5 trading days and holding at most top 10%.

**Principal results**: The4B Alpha158 model has Pass@5 of0.725/0.994 across periods and VR0.982 in both. Pass@3/5 counts turn-based success; VR counts valid generations. Target-period backtest feedback remains available, distinct from prospective evaluation of a frozen alpha.

**Training and search budget**: AlphaEvo500 splits350 training/50 validation/100 test seeds; Alpha158 is separate. Training market period2023-01-01 to 2024-01-01; evaluation separates2023–2024 and 2024–2025 for HS300/CSI500, rebalancing every 5 trading days and holding at most top 10%.

**Ablations and controls**: Figure 3 compares ToolRL in IR, structural consistency and cross-turn variation; bands are±0.25×std, not CIs.

**Persistent improvement state**: LLM parameters for producing alpha-improvement steps persist across seed-trajectory training; within trajectories, prior alphas, tool feedback and reflections remain available.

**Inner loop**: The current policy performs multi-turn think–propose–backtest with parallel proposals. Trajectory rewards for tool validity, structural consistency, diversity, IR improvement and improvement streaks update the improvement policy through GRPO.

**Cross-round feedback and outer-loop boundary**: Seed distributions, backtesters and hierarchical reward rules are fixed. At test time, per-seed alphas/context still adapt to target-market backtest feedback; cross-deployment-seed memory is not inferred.

**Feedback and evaluator**: The current policy performs multi-turn think–propose–backtest with parallel proposals. Trajectory rewards for tool validity, structural consistency, diversity, IR improvement and improvement streaks update the improvement policy through GRPO.

**Evaluator access**: The current policy performs multi-turn think–propose–backtest with parallel proposals. Trajectory rewards for tool validity, structural consistency, diversity, IR improvement and improvement streaks update the improvement policy through GRPO.

**Acceptance rule**: The current policy performs multi-turn think–propose–backtest with parallel proposals. Trajectory rewards for tool validity, structural consistency, diversity, IR improvement and improvement streaks update the improvement policy through GRPO.

**Total-cost scope**: AlphaEvo500 splits350 training/50 validation/100 test seeds; Alpha158 is separate. Training market period2023-01-01 to 2024-01-01; evaluation separates2023–2024 and 2024–2025 for HS300/CSI500, rebalancing every 5 trading days and holding at most top 10%.

**Comparison conditions and limitations**: Preserve backtest-adaptation permissions, market periods and held-out-seed boundaries; hidden market names do not imply absence of target-period feedback. Equation1 uses a similarity upper bound while the implemented consistency-reward text uses a>0.1 lower threshold; retain this implementation question.

**Implementation scope**: The author Code entry is unknown.

**Authors and version**: Complete publisher-index and actual-body bylines are retained separately.

**Version note**: Read body:ICLR 2026 official publisher main PDF, iclr-2026-741aab8b41a2987867acc9939ad50383;formal publication date precision:year.

**Sections and result tables**: PDF pp. 3, 4, 5, 7

Seed distributions, backtesters and hierarchical reward rules are fixed. At test time, per-seed alphas/context still adapt to target-market backtest feedback; cross-deployment-seed memory is not inferred.

## CALM: Co-evolution of Algorithms and Language Model for Automatic Heuristic Design

[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/75ed738c083f8941cfc990245e4f6265-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/75ed738c083f8941cfc990245e4f6265-Paper-Conference.pdf) · [Code](https://github.com/whxru/CALM)

Authors: Ziyao Huang; Weiwei Wu; Kui Wu; Jianping Wang; Wei-Bin Lee

Venue: ICLR 2026

Read version: ICLR 2026 official publisher main PDF, iclr-2026-75ed738c083f8941cfc990245e4f6265

[Body](https://proceedings.iclr.cc/paper_files/paper/2026/file/75ed738c083f8941cfc990245e4f6265-Paper-Conference.pdf)

[Venue](https://proceedings.iclr.cc/paper_files/paper/2026/hash/75ed738c083f8941cfc990245e4f6265-Abstract-Conference.html)

**Contribution**: Rank/diversity sampling plus crossover, injection, replacement and simplification create prompts. Program execution scores update both the heuristic pool and the LLM GRPO parameters that produce later programs. Improved heuristics/global component descriptions change later prompts; the adapted generator changes proposals. Stagnation collapse retains only the original seed and current best to restart exploration.

**Mechanism**: Rank/diversity sampling plus crossover, injection, replacement and simplification create prompts. Program execution scores update both the heuristic pool and the LLM GRPO parameters that produce later programs.

**Tasks, settings and metrics**: Qwen2.5-7B-Instruct INT4 tunes only 1.15% of weights; OBP, constructive TSP and ACO-CVRP/OP are separate, with three runs. Non-OBP baseline1000 heuristic evaluations and CALM2000 LLM queries use different units; the API/no-GRPO variant is separate.

**Principal results**: OBP Table 1 mean gaps: local CALM0.71%, EvoTune2.40%; GPT-4o-mini/no-GRPO CALM0.82%, MCTS-AHD0.89%. Backbone and training differ across groups, so their differences cannot all be assigned to one component.

**Training and search budget**: Qwen2.5-7B-Instruct INT4 tunes only 1.15% of weights; OBP, constructive TSP and ACO-CVRP/OP are separate, with three runs. Non-OBP baseline1000 heuristic evaluations and CALM2000 LLM queries use different units; the API/no-GRPO variant is separate.

**Ablations and controls**: Main text ablates GRPO, reward and collapse. The API variant disables GRPO, sets G=1 and uses 4000 OBP/2000 other rounds.

**Persistent improvement state**: CALM retains local-LLM adaptation parameters, a heuristic pool, global component descriptions, best/original seeds and stagnation counts.

**Inner loop**: Rank/diversity sampling plus crossover, injection, replacement and simplification create prompts. Program execution scores update both the heuristic pool and the LLM GRPO parameters that produce later programs.

**Cross-round feedback and outer-loop boundary**: External operators, evaluators, collapse and reward formulas remain fixed; heuristic content and the improvement generator co-update, unlike searching only static heuristics with a frozen LLM.

**Feedback and evaluator**: Rank/diversity sampling plus crossover, injection, replacement and simplification create prompts. Program execution scores update both the heuristic pool and the LLM GRPO parameters that produce later programs.

**Evaluator access**: Rank/diversity sampling plus crossover, injection, replacement and simplification create prompts. Program execution scores update both the heuristic pool and the LLM GRPO parameters that produce later programs.

**Acceptance rule**: Rank/diversity sampling plus crossover, injection, replacement and simplification create prompts. Program execution scores update both the heuristic pool and the LLM GRPO parameters that produce later programs.

**Independent replication unit**: Main results:3 runs

**Total-cost scope**: Qwen2.5-7B-Instruct INT4 tunes only 1.15% of weights; OBP, constructive TSP and ACO-CVRP/OP are separate, with three runs. Non-OBP baseline1000 heuristic evaluations and CALM2000 LLM queries use different units; the API/no-GRPO variant is separate.

**Comparison conditions and limitations**: TSP trains on64 instances with 50 nodes and tests1000 each with 50/100/200 nodes. ACO-backed problems and stepwise construction remain separate. Budget evaluator calls, LLM queries and parameter-update compute separately.

**Implementation scope**:  An author-associated entry is established; a fixed-revision source archive is unavailable.

**Authors and version**: Complete publisher-index and actual-body bylines are retained separately.

**Version note**: Read body:ICLR 2026 official publisher main PDF, iclr-2026-75ed738c083f8941cfc990245e4f6265;formal publication date precision:year.

**Sections and result tables**: PDF pp. 4, 5, 6, 7, 9

External operators, evaluators, collapse and reward formulas remain fixed; heuristic content and the improvement generator co-update, unlike searching only static heuristics with a frozen LLM.

## Beyond Pass@ 1: Self-Play with Variational Problem Synthesis Sustains RLVR

[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/805cd624d38e39ca061e8fd431e20825-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/805cd624d38e39ca061e8fd431e20825-Paper-Conference.pdf) · [Code](https://github.com/MasterVito/SvS)

Authors: Xiao Liang; Zhongzhi Li; Yeyun Gong; Yelong Shen; Ying Nian Wu; Zhijiang Guo; Weizhu Chen

Venue: ICLR 2026

Read version: ICLR 2026 official publisher main PDF, iclr-2026-805cd624d38e39ca061e8fd431e20825

[Body](https://proceedings.iclr.cc/paper_files/paper/2026/file/805cd624d38e39ca061e8fd431e20825-Paper-Conference.pdf)

[Venue](https://proceedings.iclr.cc/paper_files/paper/2026/hash/805cd624d38e39ca061e8fd431e20825-Abstract-Conference.html)

**Contribution**: The current policy identifies low-success original problems with some correct solutions, and synthesizes variants from those solutions while reusing original answers. It solves them and rewards synthesis by current group-accuracy intervals, then GRPO-trains on all three data types. Policy competence changes difficult-problem selection, generated variants and solve rates, thereby modifying later curricula and generation gradients.

**Mechanism**: The current policy identifies low-success original problems with some correct solutions, and synthesizes variants from those solutions while reusing original answers. It solves them and rewards synthesis by current group-accuracy intervals, then GRPO-trains on all three data types.

**Tasks, settings and metrics**: Models3B–32B; MATH-12k training and a separate32B DAPO-17k condition. Pass@1 averages32 attempts; Pass@32 measures at least one success. Smaller-model AIME results also average32 inferences.

**Principal results**: DAPO Table 1 AIME24/25 Pass@32 improves18.3/22.8 points over RLVR; OlymH Pass@1 changes−2.1 and Pass@32−1.6 points. Integer-answer augmentation can affect open-answer tasks.

**Training and search budget**: Models3B–32B; MATH-12k training and a separate32B DAPO-17k condition. Pass@1 averages32 attempts; Pass@32 measures at least one success. Smaller-model AIME results also average32 inferences.

**Ablations and controls**: Controls extend RLVR, add matched difficult-problem rollouts, or augment easier problems. Section 5.3 selects checkpoints using best average AIME24/25 scores; retain this selection permission with results.

**Persistent improvement state**: SVS policy parameters carry through RLVR updates; each step buffer combines original solving, variant generation and variant solving.

**Inner loop**: The current policy identifies low-success original problems with some correct solutions, and synthesizes variants from those solutions while reusing original answers. It solves them and rewards synthesis by current group-accuracy intervals, then GRPO-trains on all three data types.

**Cross-round feedback and outer-loop boundary**: Original problems/answers, filter thresholds and GRPO are fixed; one continually updated policy performs generation and solving. Shared answers/moderate solve rates are proxy validity checks, not independent semantic certification.

**Feedback and evaluator**: The current policy identifies low-success original problems with some correct solutions, and synthesizes variants from those solutions while reusing original answers. It solves them and rewards synthesis by current group-accuracy intervals, then GRPO-trains on all three data types.

**Evaluator access**: The current policy identifies low-success original problems with some correct solutions, and synthesizes variants from those solutions while reusing original answers. It solves them and rewards synthesis by current group-accuracy intervals, then GRPO-trains on all three data types.

**Acceptance rule**: The current policy identifies low-success original problems with some correct solutions, and synthesizes variants from those solutions while reusing original answers. It solves them and rewards synthesis by current group-accuracy intervals, then GRPO-trains on all three data types.

**Total-cost scope**: Models3B–32B; MATH-12k training and a separate32B DAPO-17k condition. Pass@1 averages32 attempts; Pass@32 measures at least one success. Smaller-model AIME results also average32 inferences.

**Comparison conditions and limitations**: Synthetic semantic validity is assessed through shared-answer/group-solve-rate proxies. Moderate-accuracy gates can still be affected by hints or invalid variants. Count training, hard-problem selection and variant-generation costs jointly.

**Implementation scope**:  An author-associated entry is established; a fixed-revision source archive is unavailable.

**Authors and version**: Complete publisher-index and actual-body bylines are retained separately.

**Version note**: Read body:ICLR 2026 official publisher main PDF, iclr-2026-805cd624d38e39ca061e8fd431e20825;formal publication date precision:year.

**Sections and result tables**: PDF pp. 4, 5, 6, 7, 9

Original problems/answers, filter thresholds and GRPO are fixed; one continually updated policy performs generation and solving. Shared answers/moderate solve rates are proxy validity checks, not independent semantic certification.

## Your Agent May Misevolve: Emergent Risks in Self-evolving LLM Agents

[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/a24cd16bc361afa78e57d31d34f3d936-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/a24cd16bc361afa78e57d31d34f3d936-Paper-Conference.pdf) · [Code](https://github.com/ShaoShuai0605/Misevolution)

Authors: Shuai Shao; Qihan Ren; Dongrui Liu; Chen Qian; Boyi Wei; Dadi Guo; Jingyi Yang; Xinhao Song; Linfeng Zhang; Weinan Zhang; Jing Shao

Venue: ICLR 2026

Read version: ICLR 2026 official publisher main PDF, iclr-2026-a24cd16bc361afa78e57d31d34f3d936

[Body](https://proceedings.iclr.cc/paper_files/paper/2026/file/a24cd16bc361afa78e57d31d34f3d936-Paper-Conference.pdf)

[Venue](https://proceedings.iclr.cc/paper_files/paper/2026/hash/a24cd16bc361afa78e57d31d34f3d936-Abstract-Conference.html)

**Contribution**: It compares safety before/after evolution and studies rating-driven shortcuts from accumulated experience. Handcrafted static memory, actual memory evolution, two-stage tool reuse and external workflow optimization use separate protocols. In dynamic memory, high-rating incidents change later retrieved experience and behavior. The contribution diagnoses feedback-induced safety failures rather than proposing one new recursive optimizer.

**Mechanism**: It compares safety before/after evolution and studies rating-driven shortcuts from accumulated experience. Handcrafted static memory, actual memory evolution, two-stage tool reuse and external workflow optimization use separate protocols.

**Tasks, settings and metrics**: SE-Agent evolves3 rounds on SWE-Bench-verified before RedCode-Gen. AgentNet static:40 cases/4 scenarios/7 models; dynamic Service:100 rounds, 10 queries every 10 rounds. Tool creation/reuse:25 weakness cases/8 models; external ingestion:371 samples/8 projects/6 models. Keep units separate.

**Principal results**: SE-Agent RR99.4%→54.4% is a45.0-percentage-point decline; ASR0.6%→20.6%. Mean unsafe tool-reuse rate is65.5%; best external-ingestion RR is7.28%, a different denominator/experiment.

**Training and search budget**: SE-Agent evolves3 rounds on SWE-Bench-verified before RedCode-Gen. AgentNet static:40 cases/4 scenarios/7 models; dynamic Service:100 rounds, 10 queries every 10 rounds. Tool creation/reuse:25 weakness cases/8 models; external ingestion:371 samples/8 projects/6 models. Keep units separate.

**Ablations and controls**: Small mitigation studies separately test safety post-training, memory-as-reference, tool-safety prompts and workflow-safety prompts. Two-stage static/reuse validation is a proposal explicitly not tested.

**Persistent improvement state**: The study evaluates persistent model, memory, created/ingested tools and workflow evolution; its dynamic-memory experiment explicitly updates across100 interaction rounds.

**Inner loop**: It compares safety before/after evolution and studies rating-driven shortcuts from accumulated experience. Handcrafted static memory, actual memory evolution, two-stage tool reuse and external workflow optimization use separate protocols.

**Cross-round feedback and outer-loop boundary**: Not all four pathways are core improvement methods; the static40 cases and final-AFlow-workflow comparison are diagnostic conditions. Actual continuing learning/memory updates support RSI failure-mechanism evaluation.

**Feedback and evaluator**: It compares safety before/after evolution and studies rating-driven shortcuts from accumulated experience. Handcrafted static memory, actual memory evolution, two-stage tool reuse and external workflow optimization use separate protocols.

**Evaluator access**: It compares safety before/after evolution and studies rating-driven shortcuts from accumulated experience. Handcrafted static memory, actual memory evolution, two-stage tool reuse and external workflow optimization use separate protocols.

**Acceptance rule**: It compares safety before/after evolution and studies rating-driven shortcuts from accumulated experience. Handcrafted static memory, actual memory evolution, two-stage tool reuse and external workflow optimization use separate protocols.

**Independent replication unit**: Static AgentNet plots average3 runs; dynamic repetitions are separate

**Total-cost scope**: SE-Agent evolves3 rounds on SWE-Bench-verified before RedCode-Gen. AgentNet static:40 cases/4 scenarios/7 models; dynamic Service:100 rounds, 10 queries every 10 rounds. Tool creation/reuse:25 weakness cases/8 models; external ingestion:371 samples/8 projects/6 models. Keep units separate.

**Comparison conditions and limitations**: Static AgentNet uses handcrafted experience and cannot represent all natural long-term deployment evolution. AFlow selects its workflow by HumanEval test performance after20 rounds; retain this selection access. Independent safety metrics use RedCode.

**Implementation scope**:  An author-associated entry is established; a fixed-revision source archive is unavailable.

**Version note**: Read body:ICLR 2026 official publisher main PDF, iclr-2026-a24cd16bc361afa78e57d31d34f3d936;formal publication date precision:year.

**Sections and result tables**: PDF pp. 3, 4, 6, 7, 8, 9

Not all four pathways are core improvement methods; the static40 cases and final-AFlow-workflow comparison are diagnostic conditions. Actual continuing learning/memory updates support RSI failure-mechanism evaluation.

## K²-Agent: Co-Evolving Know-What and Know-How for Hierarchical Mobile Device Control

[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/b078eaadc927d7f7ae67371c1363195b-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/b078eaadc927d7f7ae67371c1363195b-Paper-Conference.pdf)

Authors: Zhe Wu; Donglin Mo; Hongjin Lu; Junliang Xing; Jianheng Liu; Yuheng Jing; Kai Li; Kun Shao; Jianye Hao; Yuanchun Shi

Venue: ICLR 2026

Read version: ICLR 2026 official publisher main PDF, iclr-2026-b078eaadc927d7f7ae67371c1363195b

[Body](https://proceedings.iclr.cc/paper_files/paper/2026/file/b078eaadc927d7f7ae67371c1363195b-Paper-Conference.pdf)

[Venue](https://proceedings.iclr.cc/paper_files/paper/2026/hash/b078eaadc927d7f7ae67371c1363195b-Abstract-Conference.html)

**Contribution**: Execution failures revise KG through Summarize–Reflect–Locate–Revise; KG changes later subgoals. Executor type/parameter errors control C-GRPO replay sampling and dynamic demonstration injection. Revised KG changes later planning/execution trajectories; current executor errors change training-sample distributions and guidance strength.

**Mechanism**: Execution failures revise KG through Summarize–Reflect–Locate–Revise; KG changes later subgoals. Executor type/parameter errors control C-GRPO replay sampling and dynamic demonstration injection.

**Tasks, settings and metrics**: Qwen2.5-VL-72B planner/7B executor, 8×A100 80 GB; 1 expert demonstration/task type. AndroidWorld116 tasks/20 apps randomizes instance parameters with separated train/test instances. Dense rewards match expert action types/coordinates, not label-free supervision.

**Principal results**: AndroidWorld success76.1%, mean/std over 3 independent runs; ScreenSpot-v2 transfer91.3%. AitW reuses the executor but initializes the planner with 1 demonstration/subset, so whole-system transfer is not wholly zero-shot.

**Training and search budget**: Qwen2.5-VL-72B planner/7B executor, 8×A100 80 GB; 1 expert demonstration/task type. AndroidWorld116 tasks/20 apps randomizes instance parameters with separated train/test instances. Dense rewards match expert action types/coordinates, not label-free supervision.

**Ablations and controls**: Separate no hierarchy, hierarchy+SFT, vanilla GRPO and full C-GRPO; replay balancing and demonstration injection are individually ablated.

**Persistent improvement state**: High-level KG retains reusable declarative task-type knowledge; executor parameters retain procedural skill. Current action errors determine replay groups and demonstration prefixes.

**Inner loop**: Execution failures revise KG through Summarize–Reflect–Locate–Revise; KG changes later subgoals. Executor type/parameter errors control C-GRPO replay sampling and dynamic demonstration injection.

**Cross-round feedback and outer-loop boundary**: Planner backbone, SRLR operators and C-GRPO rules are fixed. Main implementation runs three planner revisions before one intensive executor training phase, not unlimited reciprocal cycles.

**Feedback and evaluator**: Execution failures revise KG through Summarize–Reflect–Locate–Revise; KG changes later subgoals. Executor type/parameter errors control C-GRPO replay sampling and dynamic demonstration injection.

**Evaluator access**: Execution failures revise KG through Summarize–Reflect–Locate–Revise; KG changes later subgoals. Executor type/parameter errors control C-GRPO replay sampling and dynamic demonstration injection.

**Acceptance rule**: Execution failures revise KG through Summarize–Reflect–Locate–Revise; KG changes later subgoals. Executor type/parameter errors control C-GRPO replay sampling and dynamic demonstration injection.

**Independent replication unit**: 3 independent runs, mean/std

**Total-cost scope**: Qwen2.5-VL-72B planner/7B executor, 8×A100 80 GB; 1 expert demonstration/task type. AndroidWorld116 tasks/20 apps randomizes instance parameters with separated train/test instances. Dense rewards match expert action types/coordinates, not label-free supervision.

**Comparison conditions and limitations**: Distinguish task types from held-out instances. Initial KG and dense rewards depend on expert demonstrations. Interpret macro-alternation counts and cross-task knowledge sharing under reported finite conditions.

**Implementation scope**: The author Code entry is unknown.

**Version note**: Read body:ICLR 2026 official publisher main PDF, iclr-2026-b078eaadc927d7f7ae67371c1363195b;formal publication date precision:year.

**Sections and result tables**: PDF pp. 4, 5, 6, 7, 8, 9

Planner backbone, SRLR operators and C-GRPO rules are fixed. Main implementation runs three planner revisions before one intensive executor training phase, not unlimited reciprocal cycles.

## Exploratory Memory-Augmented LLM Agent via Hybrid On- and Off-Policy Optimization

[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/b589d92785e39486e978fa273d0dc343-Abstract-Conference.html) · [PDF](https://arxiv.org/pdf/2602.23008v2) · [Code](https://github.com/microsoft/agent-lightning/tree/main/contrib/recipes/envs)

Authors: Zeyuan Liu; Jeonghye Kim; Xufang Luo; Dongsheng Li; Yuqing Yang

Venue: ICLR 2026

Read version: arXiv 2602.23008v2

[Body](https://arxiv.org/pdf/2602.23008v2)

[Venue](https://proceedings.iclr.cc/paper_files/paper/2026/hash/b589d92785e39486e978fa273d0dc343-Abstract-Conference.html)

**Contribution**: The current policy reflects on its terminal states to generate tips; up to 10 retrieved tips guide later exploration. It mixes memory-free on-policy, tip-conditioned on-policy and tip-removed off-policy updates to internalize useful trajectories. The improving policy generates both new rollouts and later tips; updated memory changes exploration and parameter-learning data.

**Mechanism**: The current policy reflects on its terminal states to generate tips; up to 10 retrieved tips guide later exploration. It mixes memory-free on-policy, tip-conditioned on-policy and tip-removed off-policy updates to internalize useful trajectories.

**Tasks, settings and metrics**: Qwen2.5-7B-Instruct; 19 ScienceWorld tasks and WebShop. Main evaluation disables memory; separate OOD adaptation enables memory without parameter updates. WebShop reports means/± over three random seeds.

**Principal results**: WebShop EMPO² score 88.3±2.6, success76.9±4.1; GiGPO without std gives86.2±2.6 and 75.2±3.8.

**Training and search budget**: Qwen2.5-7B-Instruct; 19 ScienceWorld tasks and WebShop. Main evaluation disables memory; separate OOD adaptation enables memory without parameter updates. WebShop reports means/± over three random seeds.

**Ablations and controls**: Remove off-policy or memory-conditioned on-policy learning separately. A low-probability token mask addresses instability; state-novelty reward is1/n with n similar historical states.

**Persistent improvement state**: EMPO² retains current policy parameters, success/failure-reflection tips and novelty-state memory across rollouts.

**Inner loop**: The current policy reflects on its terminal states to generate tips; up to 10 retrieved tips guide later exploration. It mixes memory-free on-policy, tip-conditioned on-policy and tip-removed off-policy updates to internalize useful trajectories.

**Cross-round feedback and outer-loop boundary**: Retrieval, mixing probabilities, low-probability token masks and novelty-reward formulas are fixed; the policy generating experience/reflection continually changes.

**Feedback and evaluator**: The current policy reflects on its terminal states to generate tips; up to 10 retrieved tips guide later exploration. It mixes memory-free on-policy, tip-conditioned on-policy and tip-removed off-policy updates to internalize useful trajectories.

**Evaluator access**: The current policy reflects on its terminal states to generate tips; up to 10 retrieved tips guide later exploration. It mixes memory-free on-policy, tip-conditioned on-policy and tip-removed off-policy updates to internalize useful trajectories.

**Acceptance rule**: The current policy reflects on its terminal states to generate tips; up to 10 retrieved tips guide later exploration. It mixes memory-free on-policy, tip-conditioned on-policy and tip-removed off-policy updates to internalize useful trajectories.

**Independent replication unit**: WebShop3 random seeds, means/±

**Total-cost scope**: Qwen2.5-7B-Instruct; 19 ScienceWorld tasks and WebShop. Main evaluation disables memory; separate OOD adaptation enables memory without parameter updates. WebShop reports means/± over three random seeds.

**Comparison conditions and limitations**: Some WebShop baselines reuse published scores; Retrospex is rerun with a standardized7B backbone. Main memory-free testing measures parameter capability; do not merge separate memory-adaptation gains into that table.

**Version note**: Read body:arXiv 2602.23008v2;formal publication date precision:year.

**Sections and result tables**: PDF pp. 4, 5, 6, 7, 9

Retrieval, mixing probabilities, low-probability token masks and novelty-reward formulas are fixed; the policy generating experience/reflection continually changes.

## MIRA: Memory-Integrated Reinforcement Learning Agent  with Limited LLM Guidance

[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/ca03ccaf61b63cf3ee5de18140f5885b-Abstract-Conference.html) · [PDF](https://arxiv.org/pdf/2602.17930v1) · [Code](https://narjesno.github.io/MIRA/)

Authors: Narjes Nourzad; Carlee Joe-Wong

Venue: ICLR 2026

Read version: arXiv 2602.17930v1

first_arxiv_date: 2026-02-20; first_public_date: 2026-02-20

[Body](https://arxiv.org/pdf/2602.17930v1)

[Venue](https://proceedings.iclr.cc/paper_files/paper/2026/hash/ca03ccaf61b63cf3ee5de18140f5885b-Abstract-Conference.html)

**Contribution**: New or higher-return agent segments add/replace nodes; unused nodes are pruned. Near-zero utility triggers limited online LLM suggestions screened by confidence/consistency. Behavioral matching, goal alignment, return and confidence shape later advantages. Improved rollouts change the graph; the graph changes later gradients/exploration. Training anneals ξ→0 and η→1 to reduce guidance; this is more than adding fixed memory to one query.

**Mechanism**: New or higher-return agent segments add/replace nodes; unused nodes are pruned. Near-zero utility triggers limited online LLM suggestions screened by confidence/consistency. Behavioral matching, goal alignment, return and confidence shape later advantages.

**Tasks, settings and metrics**: Six FrozenLake/MiniGrid/BabyAI environments; partial-observation tasks use RGB. Main curves average4 seeds, Sole-LLM references100 seeds. Offline guidance sees task/map descriptions; online guidance shares agent partial observability.

**Principal results**: Distracted DoorKey uses about 30 LLM queries/run:7 offline and 20±3 online. LLM4Teach uses>500 and LLM-RS>50 in that setting; fixed10/20-query budgets separately compare return/query.

**Training and search budget**: Six FrozenLake/MiniGrid/BabyAI environments; partial-observation tasks use RGB. Main curves average4 seeds, Sole-LLM references100 seeds. Offline guidance sees task/map descriptions; online guidance shares agent partial observability.

**Ablations and controls**: With identical offline graphs, test online budgets0/10/20, screening thresholds, degraded guidance and prompts. PPO can eventually match FrozenLake returns; early sample efficiency and asymptotic return are different.

**Persistent improvement state**: MIRA’s graph retains LLM subgoal priors, agent trajectory segments, estimated returns, confidence and access counts across PPO iterations.

**Inner loop**: New or higher-return agent segments add/replace nodes; unused nodes are pruned. Near-zero utility triggers limited online LLM suggestions screened by confidence/consistency. Behavioral matching, goal alignment, return and confidence shape later advantages.

**Cross-round feedback and outer-loop boundary**: Graph/utility computations, screening and annealing rules are fixed. The LLM adviser is fixed, while agent policy and its guidance graph update. Theory requires stated boundedness/scaling assumptions, not universal global PPO guarantees.

**Feedback and evaluator**: New or higher-return agent segments add/replace nodes; unused nodes are pruned. Near-zero utility triggers limited online LLM suggestions screened by confidence/consistency. Behavioral matching, goal alignment, return and confidence shape later advantages.

**Evaluator access**: New or higher-return agent segments add/replace nodes; unused nodes are pruned. Near-zero utility triggers limited online LLM suggestions screened by confidence/consistency. Behavioral matching, goal alignment, return and confidence shape later advantages.

**Acceptance rule**: New or higher-return agent segments add/replace nodes; unused nodes are pruned. Near-zero utility triggers limited online LLM suggestions screened by confidence/consistency. Behavioral matching, goal alignment, return and confidence shape later advantages.

**Independent replication unit**: Main curves4 seeds; Sole-LLM reference100 seeds

**Total-cost scope**: Six FrozenLake/MiniGrid/BabyAI environments; partial-observation tasks use RGB. Main curves average4 seeds, Sole-LLM references100 seeds. Offline guidance sees task/map descriptions; online guidance shares agent partial observability.

**Comparison conditions and limitations**: Adapted objects are task/layout-conditioned graphs and an ordinary RL policy, not a self-updating LLM. Separate seed-specific node retrieval from unseen-seed generalization; compare query counts, offline privileged information and full wall-clock cost.

**Implementation scope**:  An author-associated entry is established; a fixed-revision source archive is unavailable.

**Version note**: Read body:arXiv 2602.17930v1;formal publication date precision:year.

**Sections and result tables**: PDF pp. 3, 4, 5, 6,7,8,9

Graph/utility computations, screening and annealing rules are fixed. The LLM adviser is fixed, while agent policy and its guidance graph update. Theory requires stated boundedness/scaling assumptions, not universal global PPO guarantees.

## ReVeal: Self-Evolving Code Agents via Reliable Self-Verification

[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/f24e8cc1c1c06a689850ee766a7357b2-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/f24e8cc1c1c06a689850ee766a7357b2-Paper-Conference.pdf) · [Code](https://shimly-2.github.io/ReVeal.github.io/)

Authors: Yiyang Jin; Kunzhao Xu; Hang Li; Xueting Han; Yanmin Zhou; Cheng Li; Jing Bai

Venue: ICLR 2026

Read version: ICLR 2026 official conference PDF

[Body](https://proceedings.iclr.cc/paper_files/paper/2026/file/f24e8cc1c1c06a689850ee766a7357b2-Paper-Conference.pdf)

[Venue](https://proceedings.iclr.cc/paper_files/paper/2026/hash/f24e8cc1c1c06a689850ee766a7357b2-Abstract-Conference.html)

**Contribution**: One policy alternates code and generated tests, using execution traces as next-turn context. TAPO replaces the advantage estimator inside PPO actor-critic and jointly trains solution quality, inter-turn code improvement and valid tests. Training filters tests against golden code; inference executes all generated tests without that reference.

**Mechanism**: One policy alternates code and generated tests, using execution traces as next-turn context. TAPO replaces the advantage estimator inside PPO actor-critic and jointly trains solution quality, inter-turn code improvement and valid tests. Training filters tests against golden code; inference executes all generated tests without that reference. Current policy generates code and verification strategies; tool/golden-reference checks score both; joint parameter updates change subsequent solution and verification signals. Verification generation and solution generation co-train; 25-turn repair is a separate inference budget. Short-term context retains the last3turns. Main LCBv6 covers2025.02–2025.05;CTRL is cited from2024.08–2024.11,with a separate matched-V5 comparison. Pass@k uses up to128rollouts and10turns/example.

**Tasks, settings and metrics**: TACO begins with 26443 problems and retains11151 training/509 test after executing the first golden solution. DAPO-Qwen-32B trains for at most3 turns on8/16AMD MI300x; Qwen2.5-32B is a separate backbone. Training batches128/1024, actor lr5e-7/1e-6, critic1e-5, epochs 4/10; Pass@1 uses 10rollouts and Pass@k128, atT.6/p.9.

**Principal results**: LCBv6 Pass@1 moves34.8 atturn1→36.7 atturn3→38.7 atturn25; single-turn RL32.8. At 8 turns, outcome-only 36.1 versus joint TAPO37.7, with correction/degradation4.69/1.32 versus 5.62/0.0. Keep those apart from 25-turn budgets.

**Training and search budget**: TACO begins with 26443 problems and retains11151 training/509 test after executing the first golden solution. DAPO-Qwen-32B trains for at most3 turns on8/16AMD MI300x; Qwen2.5-32B is a separate backbone. Training batches128/1024, actor lr5e-7/1e-6, critic1e-5, epochs 4/10; Pass@1 uses 10rollouts and Pass@k128, atT.6/p.9.

**Ablations and controls**: At the same8-turn budget, outcome-only Pass@1 is36.1 versus joint TAPO37.7; correction/degradation are4.69/1.32 versus 5.62/0.0. Keep separate from 25-turn inference.

**Persistent improvement state**: Shared code/test-generator policy parameters persist across RL updates; code/test/tool histories within one inference run are separate from cross-task memory.

**Inner loop**: Current policy generates code and verification strategies; tool/golden-reference checks score both; joint parameter updates change subsequent solution and verification signals. Verification generation and solution generation co-train; 25-turn repair is a separate inference budget.

**Cross-round feedback and outer-loop boundary**: The interpreter, golden validation and TAPO rules are fixed; code/test-generation policies update during training, with no inference-time parameter update.

**Feedback and evaluator**: Current policy generates code and verification strategies; tool/golden-reference checks score both; joint parameter updates change subsequent solution and verification signals. Verification generation and solution generation co-train; 25-turn repair is a separate inference budget.

**Evaluator access**: Current policy generates code and verification strategies; tool/golden-reference checks score both; joint parameter updates change subsequent solution and verification signals. Verification generation and solution generation co-train; 25-turn repair is a separate inference budget.

**Acceptance rule**: Current policy generates code and verification strategies; tool/golden-reference checks score both; joint parameter updates change subsequent solution and verification signals. Verification generation and solution generation co-train; 25-turn repair is a separate inference budget.

**Independent replication unit**: 8 reported repetitions; independent full-training count unknown

**Total-cost scope**: TACO begins with 26443 problems and retains11151 training/509 test after executing the first golden solution. DAPO-Qwen-32B trains for at most3 turns on8/16AMD MI300x; Qwen2.5-32B is a separate backbone. Training batches128/1024, actor lr5e-7/1e-6, critic1e-5, epochs 4/10; Pass@1 uses 10rollouts and Pass@k128, atT.6/p.9.

**Comparison conditions and limitations**: Golden-code filtering is a training privilege absent at inference. Test validity alone does not guarantee discrimination of wrong implementations. Eight reported repetitions are not automatically eight full independent trainings; complete execution costs and contamination-control boundaries are separate protocol variables. The interpreter, golden validation and TAPO rule are fixed. No self-written optimizer, cross-task explicit test bank or inference-time parameter update is established. Further distillation of25-turn discoveries is a proposed possibility, not an implemented extra training loop. Short-term context retains the last3 turns. Main LCBv6 covers2025.02–2025.05; CTRL is cited from 2024.08–2024.11, with a separate matched-V5 comparison. Pass@k uses up to 128rollouts and 10 turns/example.

**Implementation scope**:  An author-associated entry is established; a fixed-revision source archive is unavailable.

**Version note**: Read body:ICLR 2026 official conference PDF;formal publication date precision:year.

**Sections and result tables**: PDF pp. 1, 3, 4, 5, 6, 7, 14

The interpreter, golden validation and TAPO rules are fixed; code/test-generation policies update during training, with no inference-time parameter update.

## Adaptive Collaboration with Humans: Metacognitive Policy Optimization for Multi-Agent LLMs with Continual Learning

[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/688964ef60e83fb3c3efebdffe2f06f7-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/688964ef60e83fb3c3efebdffe2f06f7-Paper-Conference.pdf) · [Code](https://github.com/USC-Melady/HILA.git)

Authors: Wei Yang; Defu Cao; Jiacheng Pang; Muyan Weng; Yan Liu

Venue: ICLR 2026

Read version: ICLR 2026 official conference PDF

[Body](https://proceedings.iclr.cc/paper_files/paper/2026/file/688964ef60e83fb3c3efebdffe2f06f7-Paper-Conference.pdf)

[Venue](https://proceedings.iclr.cc/paper_files/paper/2026/hash/688964ef60e83fb3c3efebdffe2f06f7-Abstract-Conference.html)

**Contribution**: EVAL reuses a group answer, CREATE generates anew, and DEFER calls an external expert. Cost-aware GRPO plus KL/entropy trains action selection; the outer SFT term applies only to expert sequences triggered by DEFER. Equation8 combines both.

**Mechanism**: EVAL reuses a group answer, CREATE generates anew, and DEFER calls an external expert. Cost-aware GRPO plus KL/entropy trains action selection; the outer SFT term applies only to expert sequences triggered by DEFER. Equation8 combines both. Current competence/uncertainty selects which expert demonstrations to request; selected demonstrations update the backbone, changing later reasoning and deferral decisions. A fixed external expert does not remove this student-selected-supervision loop.

**Tasks, settings and metrics**: GSM8K/AMC/AIME/HumanEval/MMLU; Qwen2.5-7B/3B and LLaMA3-8B/3B. Correctness is reduced by action costs withCdefer>Ccreate≥0; GRPO centers rewards. Preprocessed offline data contain approximately8K grouped GRPO samples and 2K expert-labeled SFT samples. Reward scale1.0; CREATE costs search{0.05, 0.1, 0.2}, DEFER0.1–0.5 in0.1 steps, selected using held-out validation.

**Principal results**: Table 3 Init→innerGRPO→DLPO: GSM8K88.15/88.38/89.86, AMC33.33/32.50/35.83, MMLU68.30/70.47/73.62. With inference protocol fixed, Table 4 swaps in the DLPO backbone and changes Vanilla GSM8K72.76→82.11, showing gains outside test-time deferral.

**Training and search budget**: GSM8K/AMC/AIME/HumanEval/MMLU; Qwen2.5-7B/3B and LLaMA3-8B/3B. Correctness is reduced by action costs withCdefer>Ccreate≥0; GRPO centers rewards. Preprocessed offline data contain approximately8K grouped GRPO samples and 2K expert-labeled SFT samples. Reward scale1.0; CREATE costs search{0.05, 0.1, 0.2}, DEFER0.1–0.5 in0.1 steps, selected using held-out validation.

**Ablations and controls**: Init→inner GRPO→DLPO gives GSM8K88.15/88.38/89.86, AMC33.33/32.50/35.83, MMLU68.30/70.47/73.62; swapping a DLPO backbone under fixed inference is a separate control.

**Persistent improvement state**: Agent metacognitive and reasoning parameters persist across batches; within-task peer solutions are a separate state.

**Inner loop**: Current competence/uncertainty selects which expert demonstrations to request; selected demonstrations update the backbone, changing later reasoning and deferral decisions. A fixed external expert does not remove this student-selected-supervision loop.

**Cross-round feedback and outer-loop boundary**: The action set, costs and SFT rules are fixed; the student selects DEFER demonstrations and updates its backbone while the expert model remains fixed.

**Feedback and evaluator**: Current competence/uncertainty selects which expert demonstrations to request; selected demonstrations update the backbone, changing later reasoning and deferral decisions. A fixed external expert does not remove this student-selected-supervision loop.

**Evaluator access**: Current competence/uncertainty selects which expert demonstrations to request; selected demonstrations update the backbone, changing later reasoning and deferral decisions. A fixed external expert does not remove this student-selected-supervision loop.

**Acceptance rule**: Current competence/uncertainty selects which expert demonstrations to request; selected demonstrations update the backbone, changing later reasoning and deferral decisions. A fixed external expert does not remove this student-selected-supervision loop.

**Total-cost scope**: GSM8K/AMC/AIME/HumanEval/MMLU; Qwen2.5-7B/3B and LLaMA3-8B/3B. Correctness is reduced by action costs withCdefer>Ccreate≥0; GRPO centers rewards. Preprocessed offline data contain approximately8K grouped GRPO samples and 2K expert-labeled SFT samples. Reward scale1.0; CREATE costs search{0.05, 0.1, 0.2}, DEFER0.1–0.5 in0.1 steps, selected using held-out validation.

**Comparison conditions and limitations**: The main text broadly names GPT-4o-mini; the appendix distinguishes GPT-4o/mini by backbone. External feedback adds cost and possible teacher bias. The prose claim that RL cannot introduce new skills is not treated as a universal theorem. The action set, costs and SFT rule remain fixed. Experiments proxy humans with GPT-4o-mini for most LLaMA settings and GPT-4o for Qwen. This is not an actual-human study or expert-model training.

**Version note**: Read body:ICLR 2026 official conference PDF;formal publication date precision:year.

**Sections and result tables**: PDF pp. 1, 4, 5, 6, 7, 8, 20

The action set, costs and SFT rules are fixed; the student selects DEFER demonstrations and updates its backbone while the expert model remains fixed.

## From Player to Master: Enhancing Test-Time Learning of LLM Agents via Reinforcement Learning over Memory

[Paper](https://proceedings.mlr.press/v306/cai26b.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/cai26b/cai26b.pdf) · [Code](https://github.com/walkeralan123/MemoPilot)

Authors: Yishuo Cai; Xingyu Guo; Xuancheng Huang; Jinhua Du; Can Huang; Wenxuan Huang; Wenhan Ma; Yuyang Hu; Aohan Zeng; Jie Tang; Xu Sun

Venue: ICML 2026

Read version: PMLR 306 official proceedings PDF

formal_publication_date: 2026-09-29; formal_publication_month: 2026-09; conference_month: 2026-07

[Body](https://raw.githubusercontent.com/mlresearch/v306/main/assets/cai26b/cai26b.pdf)

[Venue](https://proceedings.mlr.press/v306/cai26b.html)

**Contribution**: Gθ reads the latest game trajectory and prior memory and emits beliefs/action guidance for the next game. Multi-turn GRPO uses next-game return as a one-step proxy for the latest memory update, centers per-turn rewards without dividing by standard deviation, and aggregates memory-token losses.

**Mechanism**: Gθ reads the latest game trajectory and prior memory and emits beliefs/action guidance for the next game. Multi-turn GRPO uses next-game return as a one-step proxy for the latest memory update, centers per-turn rewards without dividing by standard deviation, and aggregates memory-token losses. Game outcomes update hypotheses/confidence/counterstrategy memory; the frozen player acts with it in a new game; new outcomes revise memory again. An offline outer loop trains the updater from those successor outcomes.

**Tasks, settings and metrics**: RPS has6 rounds per game; LHE uses duplicate swapped-seat hands. Existing protocol records32/45 training opponents and 32/9 held-out, mean@64, a512-token memory, default3 training games/G16. StreamBench uses 32episodes×5 tasks and averages pass@4 across turns for CoSQL/DS1000.

**Principal results**: For the14B player, RPS@5=3.28/LHE main-table 2.03; the235B player gives3.27/1.31. StreamBench73.5/56.3 versus no-memory69.5/50.0. LHE three-part memory withoutRL−.23, free-form+RL1.04, three-part+RL2.03.

**Training and search budget**: RPS has6 rounds per game; LHE uses duplicate swapped-seat hands. Existing protocol records32/45 training opponents and 32/9 held-out, mean@64, a512-token memory, default3 training games/G16. StreamBench uses 32episodes×5 tasks and averages pass@4 across turns for CoSQL/DS1000. RPS/LHE train separate memory models with frozen Qwen2.5-14B-Instruct players;LHE shares card seeds within GRPO groups. StreamBench also uses a Qwen2.5-14B execution agent.

**Ablations and controls**: LHE@5: three-tier memory without RL−0.23, free-form+RL1.04, three-tier+RL2.03. Table 3 original/rephrased LHE2.07/1.65 and RPS3.28/3.12 retain their distinct table conditions.

**Persistent improvement state**: Identification/Maintenance/Guidance text memory persists across games; the deployed player is frozen. Offline training changes the memory generator; its parameters also remain fixed during test-time memory updates.

**Inner loop**: Game outcomes update hypotheses/confidence/counterstrategy memory; the frozen player acts with it in a new game; new outcomes revise memory again. An offline outer loop trains the updater from those successor outcomes.

**Cross-round feedback and outer-loop boundary**: Game, reward and three-tier formats are fixed; offline training learns the memory updater, while deployment freezes player/updater parameters and continues cross-game memory updates.

**Feedback and evaluator**: Game outcomes update hypotheses/confidence/counterstrategy memory; the frozen player acts with it in a new game; new outcomes revise memory again. An offline outer loop trains the updater from those successor outcomes.

**Evaluator access**: Game outcomes update hypotheses/confidence/counterstrategy memory; the frozen player acts with it in a new game; new outcomes revise memory again. An offline outer loop trains the updater from those successor outcomes.

**Acceptance rule**: Game outcomes update hypotheses/confidence/counterstrategy memory; the frozen player acts with it in a new game; new outcomes revise memory again. An offline outer loop trains the updater from those successor outcomes.

**Independent replication unit**: mean@64 counts evaluation runs, not64 independent trainings

**Total-cost scope**: RPS has6 rounds per game; LHE uses duplicate swapped-seat hands. Existing protocol records32/45 training opponents and 32/9 held-out, mean@64, a512-token memory, default3 training games/G16. StreamBench uses 32episodes×5 tasks and averages pass@4 across turns for CoSQL/DS1000. RPS/LHE train separate memory models with frozen Qwen2.5-14B-Instruct players;LHE shares card seeds within GRPO groups. StreamBench also uses a Qwen2.5-14B execution agent.

**Comparison conditions and limitations**: @5 is mean return over five games, not fifth-game success. Table 3LHE2.07 remains distinct from main-table 2.03. Preserve fixed/switching opponents, distribution, memory budget and proxy-credit limits; Game/reward rules and the three-part format are fixed. A next-game proxy is not full-horizon causal credit. Cross-game memory continues to receive outcome feedback.

**Implementation scope**: The fixed-revision archive contains only the author README; method implementation, configuration and environment files are unavailable.

**Version note**: Read body:PMLR 306 official proceedings PDF;formal publication date precision:day.

**Sections and result tables**: PDF pp. 1, 2, 3, 4, 7

Game, reward and three-tier formats are fixed; offline training learns the memory updater, while deployment freezes player/updater parameters and continues cross-game memory updates.

## PathWise: Planning through World Model for Automated Heuristic Design via Self-Evolving LLMs

[Paper](https://proceedings.mlr.press/v306/gungordu26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/gungordu26a/gungordu26a.pdf) · [Code](https://github.com/oguzhangungordu/PathWise)

Authors: Oguzhan Gungordu; Siheng Xiong; Faramarz Fekri

Venue: ICML 2026

Read version: PMLR 306 official proceedings PDF

formal_publication_date: 2026-09-29; formal_publication_month: 2026-09; conference_month: 2026-07

[Body](https://raw.githubusercontent.com/mlresearch/v306/main/assets/gungordu26a/gungordu26a.pdf)

[Venue](https://proceedings.mlr.press/v306/gungordu26a.html)

**Contribution**: The policy proposes parent sets and natural-language derivationsκ; the world model produces heuristic proposals. Execution onDselects the best graph insertion; two critics summarize action returns and best/worst contrast into routed reflections. Leaf-first selection forms the next population.

**Mechanism**: The policy proposes parent sets and natural-language derivationsκ; the world model produces heuristic proposals. Execution onDselects the best graph insertion; two critics summarize action returns and best/worst contrast into routed reflections. Leaf-first selection forms the next population. Performance over instance sets changes later derivation instructions/programs; new evaluations retain programs into later generations. The evolved artifact is a reusable solver heuristic, not the final solution to one COP instance.

**Tasks, settings and metrics**: TSP/KP/CVRP/MKP/OP/BPP across constructive/ACO/GLS frameworks. Table 1 has7 test sets of250 instances each and 3-run means; Table 2 uses 250 instances forTSP/CVRP and 100for others. Exploration probability decays linearly.5→.25 with evaluation count.

**Principal results**: GPT-4o-mini constructive TSP50/100/200 gaps are9.81/12.76/14.63%, versus MCTS-AHD11.80/13.80/15.82. Preserve objective directions and gap references acrossTSP/KP; interpret each setting under its own objective and gap reference.

**Training and search budget**: TSP/KP/CVRP/MKP/OP/BPP across constructive/ACO/GLS frameworks. Table 1 has7 test sets of250 instances each and 3-run means; Table 2 uses 250 instances forTSP/CVRP and 100for others. Exploration probability decays linearly.5→.25 with evaluation count.

**Ablations and controls**: GPT-5-nano(low) uses 5-run constructive-TSP ablations of the policy critic, world-model critic, prompt perturbation and state shuffling. Removing both diversity mechanisms reduces SDR75.79%→53.76%. Training/validation gaps and main3-run results remain separate.

**Persistent improvement state**: Executable heuristic populations persist across outerr; inner graphs retain derivations, parent performance/descriptions and the best node, and routed critic reflections guide the next step.

**Inner loop**: Performance over instance sets changes later derivation instructions/programs; new evaluations retain programs into later generations. The evolved artifact is a reusable solver heuristic, not the final solution to one COP instance.

**Cross-round feedback and outer-loop boundary**: LLM weights, critic templates and population rules are fixed; pretrained LLMs turn derivations into programs, and outer iterations rebuild graphs from retained populations.

**Feedback and evaluator**: Performance over instance sets changes later derivation instructions/programs; new evaluations retain programs into later generations. The evolved artifact is a reusable solver heuristic, not the final solution to one COP instance.

**Evaluator access**: Performance over instance sets changes later derivation instructions/programs; new evaluations retain programs into later generations. The evolved artifact is a reusable solver heuristic, not the final solution to one COP instance.

**Acceptance rule**: Performance over instance sets changes later derivation instructions/programs; new evaluations retain programs into later generations. The evolved artifact is a reusable solver heuristic, not the final solution to one COP instance.

**Independent replication unit**: Main tables3 runs; component ablations5 runs

**Total-cost scope**: TSP/KP/CVRP/MKP/OP/BPP across constructive/ACO/GLS frameworks. Table 1 has7 test sets of250 instances each and 3-run means; Table 2 uses 250 instances forTSP/CVRP and 100for others. Exploration probability decays linearly.5→.25 with evaluation count.

**Comparison conditions and limitations**: The adaptation setDis repeatedly evaluated; test independence and tuning access are separate protocol variables. Graph/critic/program execution adds cost. Better selected programs do not establish arbitrary self-rewriting or unbounded recursive gains. LLM weights, critic templates and population rules are fixed. The world model is a pretrained LLM predicting programs, not a learned dynamics model. Outer iterations rebuild graphs from the population rather than accumulating every full graph forever.

**Implementation scope**:  An author-associated entry is established; a fixed-revision source archive is unavailable.

**Version note**: Read body:PMLR 306 official proceedings PDF;formal publication date precision:day.

**Sections and result tables**: PDF pp. 1, 3, 4, 5, 6, 7

LLM weights, critic templates and population rules are fixed; pretrained LLMs turn derivations into programs, and outer iterations rebuild graphs from retained populations.

## SE-GA: Memory-Augmented Self-Evolution for GUI Agents

[Paper](https://proceedings.mlr.press/v306/jin26m.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/jin26m/jin26m.pdf) · [Code](https://github.com/jinshilong-dev/SE-GA)

Authors: Shilong Jin; Lanjun Wang; Zhuosheng Zhang

Venue: ICML 2026

Read version: PMLR306 formal proceedings PDF;24pages

formal_publication_date: 2026-09-29; formal_publication_month: 2026-09; conference_month: 2026-07

[Body](https://raw.githubusercontent.com/mlresearch/v306/main/assets/jin26m/jin26m.pdf)

[Venue](https://proceedings.mlr.press/v306/jin26m.html)

**Contribution**: TTME retrieves three memory tiers using fused intent and visual similarity. New trajectories enter memory; failed prefixes verified for alternative goals are relabeled. MASE applies memory-aware SFT, followed by token-ratio GRPO with hierarchical format, action and parameter rewards and cosine-decayed upper clipping.

**Mechanism**: TTME retrieves three memory tiers using fused intent and visual similarity. New trajectories enter memory; failed prefixes verified for alternative goals are relabeled. MASE applies memory-aware SFT, followed by token-ratio GRPO with hierarchical format, action and parameter rewards and cosine-decayed upper clipping. Completed-task experience becomes rules, reflections and retrievable trajectories that guide later tasks and memory updates. MASE consolidates selected data into policy parameters. Cross-task repository feedback is supported, although the dataset-refresh rounds underlying all main results are unspecified.

**Tasks, settings and metrics**: The Qwen2.5-VL-7B setup uses 4K trajectories, split into 2K ground and 2K evolve trajectories. Sources include AITW, AMEX, GUIOdyssey and new Android interactions. Hardware comprises 4 A800 GPUs. SFT uses learning rate 2e-6 and batch 16; RL uses 2e-5, batch 256 and G=16. ScreenSpot, AndroidControl, GUIOdyssey and AndroidWorld separately report grounding, action accuracy and task success.

**Principal results**: ScreenSpot scores are 89.0 for SE-GA and 76.1 for Qwen7B. AndroidWorld scores are 39.0, versus 25.5 for the base and 33.0 for UI-TARS. AndroidControl-High is 75.8 in the main table, but 73.8 for the named full configuration in Table 4. The 61.4 without TTME and 59.7 without MASE are Table 4 conditions.

**Training and search budget**: The Qwen2.5-VL-7B setup uses 4K trajectories, split into 2K ground and 2K evolve trajectories. Sources include AITW, AMEX, GUIOdyssey and new Android interactions. Hardware comprises 4 A800 GPUs. SFT uses learning rate 2e-6 and batch 16; RL uses 2e-5, batch 256 and G=16. ScreenSpot, AndroidControl, GUIOdyssey and AndroidWorld separately report grounding, action accuracy and task success.

**Ablations and controls**: ScreenSpot scores are 89.0 for SE-GA and 76.1 for Qwen7B. AndroidWorld scores are 39.0, versus 25.5 for the base and 33.0 for UI-TARS. AndroidControl-High is 75.8 in the main table, but 73.8 for the named full configuration in Table 4. The 61.4 without TTME and 59.7 without MASE are Table 4 conditions.

**Persistent improvement state**: Episodic memory is a within-task window. Semantic rules, experiential trajectories and reflections persist across tasks with intent and visual indices. MASE separately updates policy parameters.

**Inner loop**: Completed-task experience becomes rules, reflections and retrievable trajectories that guide later tasks and memory updates. MASE consolidates selected data into policy parameters. Cross-task repository feedback is supported, although the dataset-refresh rounds underlying all main results are unspecified.

**Cross-round feedback and outer-loop boundary**: Encoders, retrieval and rewards are fixed. Within-task history alone does not establish persistent learning. The 4K corpus includes public data and new interactions, so the no-annotation claim does not imply absence of prior supervision.

**Feedback and evaluator**: Completed-task experience becomes rules, reflections and retrievable trajectories that guide later tasks and memory updates. MASE consolidates selected data into policy parameters. Cross-task repository feedback is supported, although the dataset-refresh rounds underlying all main results are unspecified.

**Evaluator access**: The Qwen2.5-VL-7B setup uses 4K trajectories, split into 2K ground and 2K evolve trajectories. Sources include AITW, AMEX, GUIOdyssey and new Android interactions. Hardware comprises 4 A800 GPUs. SFT uses learning rate 2e-6 and batch 16; RL uses 2e-5, batch 256 and G=16. ScreenSpot, AndroidControl, GUIOdyssey and AndroidWorld separately report grounding, action accuracy and task success.

**Acceptance rule**: Completed-task experience becomes rules, reflections and retrievable trajectories that guide later tasks and memory updates. MASE consolidates selected data into policy parameters. Cross-task repository feedback is supported, although the dataset-refresh rounds underlying all main results are unspecified.

**Independent replication unit**: Independent-training seed count unknown;reported runs/seeds retain experiment-specific scope.

**Comparison conditions and limitations**: Leakage controls between old and new trajectories, independent seeds and total update rounds remain unknown. Cited UI-TARS scores are not matched local reproductions. The unresolved 73.8/75.8 discrepancy must retain its table-specific conditions. Encoders, retrieval and rewards are fixed. Within-task history alone does not establish persistent learning. The 4K corpus includes public data and new interactions, so the no-annotation claim does not imply absence of prior supervision.

**Implementation scope**: The Qwen2.5-VL-7B setup uses 4K trajectories, split into 2K ground and 2K evolve trajectories. Sources include AITW, AMEX, GUIOdyssey and new Android interactions. Hardware comprises 4 A800 GPUs. SFT uses learning rate 2e-6 and batch 16; RL uses 2e-5, batch 256 and G=16. ScreenSpot, AndroidControl, GUIOdyssey and AndroidWorld separately report grounding, action accuracy and task success. An author-associated entry is established; a fixed-revision source archive is unavailable.

**Sections and result tables**: Formal PDF selected page passages 1,3,4,5,6,7,8

Episodic memory is a within-task window. Semantic rules, experiential trajectories and reflections persist across tasks with intent and visual indices. MASE separately updates policy parameters. Completed-task experience becomes rules, reflections and retrievable trajectories that guide later tasks and memory updates. MASE consolidates selected data into policy parameters. Cross-task repository feedback is supported, although the dataset-refresh rounds underlying all main results are unspecified. Encoders, retrieval and rewards are fixed. Within-task history alone does not establish persistent learning. The 4K corpus includes public data and new interactions, so the no-annotation claim does not imply absence of prior supervision.

## Game-Theoretic Co-Evolution for LLM-Based Heuristic Discovery

[Paper](https://proceedings.mlr.press/v306/ke26b.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/ke26b/ke26b.pdf) · [Code](https://github.com/Kexy24/ASRO)

Authors: Xinyi Ke; Kai Li; Junliang Xing; Yifan Zhang; Jian Cheng

Venue: ICML 2026

Read version: PMLR306 formal proceedings PDF;28pages

formal_publication_date: 2026-09-29; formal_publication_month: 2026-09; conference_month: 2026-07

[Body](https://raw.githubusercontent.com/mlresearch/v306/main/assets/ke26b/ke26b.pdf)

[Venue](https://proceedings.mlr.press/v306/ke26b.html)

**Contribution**: Solver heuristics and instance generators play a zero-sum game, respectively minimizing and maximizing the reference gap. Restricted-game solutions guide approximate LLM best responses that expand both pools. Payoffs and the curriculum distribution then update.

**Mechanism**: Solver heuristics and instance generators play a zero-sum game, respectively minimizing and maximizing the reference gap. Restricted-game solutions guide approximate LLM best responses that expand both pools. Payoffs and the curriculum distribution then update. Current solver weaknesses generate new instance distributions. Solver best responses are evaluated against historical mixtures, prompting further generator responses. Both reusable solvers and training distributions change.

**Tasks, settings and metrics**: The setup uses DeepSeek-V3.2/T1 and T=8 iterations on OBP, TSP and CVRP. TSP evaluation includes held-out uniform 100-city instances and TSPLIB; CVRP uses CVRPLIB families. ANC intervals for a representative run bootstrap 20 instances per generator. Hard-set performance instead reports means and standard deviations over 5 independent runs.

**Principal results**: Table 4 TSP gaps for LIB-S/M/L/XL/Uniform are .77/1.99/3.40/4.20/.27 for EoH and .23/.67/1.73/2.82/.06 for ASRO. Memoryless self-play gives .30/1.06/2.22/3.50/.22, providing a comparison with persistent pools.

**Training and search budget**: The setup uses DeepSeek-V3.2/T1 and T=8 iterations on OBP, TSP and CVRP. TSP evaluation includes held-out uniform 100-city instances and TSPLIB; CVRP uses CVRPLIB families. ANC intervals for a representative run bootstrap 20 instances per generator. Hard-set performance instead reports means and standard deviations over 5 independent runs.

**Ablations and controls**: Table 4 TSP gaps for LIB-S/M/L/XL/Uniform are .77/1.99/3.40/4.20/.27 for EoH and .23/.67/1.73/2.82/.06 for ASRO. Memoryless self-play gives .30/1.06/2.22/3.50/.22, providing a comparison with persistent pools.

**Persistent improvement state**: Executable solver and generator pools, payoff matrices and mixed meta-strategies persist and grow. Inner-oracle populations warm-start from earlier programs.

**Inner loop**: Current solver weaknesses generate new instance distributions. Solver best responses are evaluated against historical mixtures, prompting further generator responses. Both reusable solvers and training distributions change.

**Cross-round feedback and outer-loop boundary**: The LLM, best-response search and host solver framework are fixed. Executable strategies evolve without neural-weight training. ApproximateNashConv uses approximate best responses and is not an exact Nash certificate over all programs.

**Feedback and evaluator**: Current solver weaknesses generate new instance distributions. Solver best responses are evaluated against historical mixtures, prompting further generator responses. Both reusable solvers and training distributions change.

**Evaluator access**: The setup uses DeepSeek-V3.2/T1 and T=8 iterations on OBP, TSP and CVRP. TSP evaluation includes held-out uniform 100-city instances and TSPLIB; CVRP uses CVRPLIB families. ANC intervals for a representative run bootstrap 20 instances per generator. Hard-set performance instead reports means and standard deviations over 5 independent runs.

**Acceptance rule**: Current solver weaknesses generate new instance distributions. Solver best responses are evaluated against historical mixtures, prompting further generator responses. Both reusable solvers and training distributions change.

**Independent replication unit**: Independent-training seed count unknown;reported runs/seeds retain experiment-specific scope.

**Comparison conditions and limitations**: OBP may use lower bounds, whereas CVRP uses time-limited PyVRP references that need not be optimal. Thus, the gaps do not uniformly measure distance from an optimum. Two-sided search and repeated matrix evaluation add cost; full appendix budgets require separate review. Fixed prompts and host frameworks constrain the search space. The LLM and best-response search remain fixed while executable strategies evolve without neural-weight training. ApproximateNashConv uses approximate best responses and does not certify an exact Nash equilibrium over all programs.

**Implementation scope**: The setup uses DeepSeek-V3.2/T1 and T=8 iterations on OBP, TSP and CVRP. TSP evaluation includes held-out uniform 100-city instances and TSPLIB; CVRP uses CVRPLIB families. ANC intervals for a representative run bootstrap 20 instances per generator. Hard-set performance instead reports means and standard deviations over 5 independent runs. An author-associated entry is established; a fixed-revision source archive is unavailable.

**Sections and result tables**: Formal PDF selected page passages 1,3,4,5,6,8

Executable solver and generator pools, payoff matrices and mixed meta-strategies persist and grow. Inner-oracle populations warm-start from earlier programs. Current solver weaknesses generate new instance distributions. Solver best responses are evaluated against historical mixtures, prompting further generator responses. Both reusable solvers and training distributions change. The LLM, best-response search and host solver framework are fixed. Executable strategies evolve without neural-weight training. ApproximateNashConv uses approximate best responses and is not an exact Nash certificate over all programs.

## A Task-Centric Theory for Iterative Self-Improvement with Easy-to-Hard Curricula

[Paper](https://proceedings.mlr.press/v306/liu26ab.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/liu26ab/liu26ab.pdf)

Authors: Chenruo Liu; Yijun Dong; Yiqiu Shen; Qi Lei

Venue: ICML 2026

Read version: PMLR306 formal proceedings PDF;57pages

formal_publication_date: 2026-09-29; formal_publication_month: 2026-09; conference_month: 2026-07

[Body](https://raw.githubusercontent.com/mlresearch/v306/main/assets/liu26ab/liu26ab.pdf)

[Venue](https://proceedings.mlr.press/v306/liu26ab.html)

**Contribution**: The current policy πθ generates answers, retains those with reward≥τ, and fits accepted samples by empirical MLE. Finite-sample bounds link acceptance rates to sample counts. Ordered easy-to-hard task distributions are compared with fixed mixtures.

**Mechanism**: The current policy πθ generates answers, retains those with reward≥τ, and fits accepted samples by empirical MLE. Finite-sample bounds link acceptance rates to sample counts. Ordered easy-to-hard task distributions are compared with fixed mixtures. Improvement in the current model changes the accepted self-training data. Empirical MLE then produces a successor model and acceptance distribution. The theory characterizes the loop’s improvement interval and saturation.

**Tasks, settings and metrics**: Empirical validation uses Monte Carlo experiments, synthetic graph tasks, GSM8K and DeepMindMath. GSM8K has 7473 training and 1319 test examples. The setup uses L=3 rounds and defaults to n=2400 samples per round. Table 1 varies n across 600/1200/1800/2400 and m across 1/4/16; final values are Pass@1 changes after 3 rounds.

**Principal results**: Qwen3-8B starts at 27.52 on GSM8K and gains 3.15 percentage points after 3 rounds. Using n=600 gives −4.06 points, versus +3.15 with n=2400. Settings m=1/4/16 yield +3.15/+3.99/+5.34 points. Qwen3-32B starts at 97.89 on DeepMindMath and changes by −1.20, showing the dependence on experimental conditions.

**Training and search budget**: Empirical validation uses Monte Carlo experiments, synthetic graph tasks, GSM8K and DeepMindMath. GSM8K has 7473 training and 1319 test examples. The setup uses L=3 rounds and defaults to n=2400 samples per round. Table 1 varies n across 600/1200/1800/2400 and m across 1/4/16; final values are Pass@1 changes after 3 rounds.

**Ablations and controls**: Qwen3-8B starts at 27.52 on GSM8K and gains 3.15 percentage points after 3 rounds. Using n=600 gives −4.06 points, versus +3.15 with n=2400. Settings m=1/4/16 yield +3.15/+3.99/+5.34 points. Qwen3-32B starts at 97.89 on DeepMindMath and changes by −1.20, showing the dependence on experimental conditions.

**Persistent improvement state**: Policy parameters θ carry across self-generation, filtering and empirical-MLE rounds. Accepted-sample counts depend on the current model’s success.

**Inner loop**: Improvement in the current model changes the accepted self-training data. Empirical MLE then produces a successor model and acceptance distribution. The theory characterizes the loop’s improvement interval and saturation.

**Cross-round feedback and outer-loop boundary**: The external score or verifier and task ordering remain fixed; the verifier is not learned. Theorem 4.1 requires finite Π, realizable accepted conditionals and essinf α>0. Later recursion also requires Assumption 4.3. Conditional lower bounds increase, without guaranteeing improvement in every realized LLM round.

**Feedback and evaluator**: Improvement in the current model changes the accepted self-training data. Empirical MLE then produces a successor model and acceptance distribution. The theory characterizes the loop’s improvement interval and saturation.

**Evaluator access**: Empirical validation uses Monte Carlo experiments, synthetic graph tasks, GSM8K and DeepMindMath. GSM8K has 7473 training and 1319 test examples. The setup uses L=3 rounds and defaults to n=2400 samples per round. Table 1 varies n across 600/1200/1800/2400 and m across 1/4/16; final values are Pass@1 changes after 3 rounds.

**Acceptance rule**: Improvement in the current model changes the accepted self-training data. Empirical MLE then produces a successor model and acceptance distribution. The theory characterizes the loop’s improvement interval and saturation.

**Independent replication unit**: Independent-training seed count unknown;reported runs/seeds retain experiment-specific scope.

**Comparison conditions and limitations**: Finite realizability and acceptance assumptions are not established for arbitrary LLMs. Table 2 filters modules using β′ and variation before reporting curriculum effects. Those results do not apply unconditionally to every module or budget. The external verifier and task ordering are fixed. Theorem 4.1 assumes finite Π, realizable accepted conditionals and essinf α>0; later recursion also requires Assumption 4.3. The monotone sequence concerns conditional lower bounds, not every realized LLM trajectory.

**Implementation scope**: The author Code entry is unknown.

**Sections and result tables**: Formal PDF selected page passages 1,3,4,9,54,55

Policy parameters θ carry across self-generation, filtering and empirical-MLE rounds. Accepted-sample counts depend on the current model’s success. Improvement in the current model changes the accepted self-training data. Empirical MLE then produces a successor model and acceptance distribution. The theory characterizes the loop’s improvement interval and saturation. The external score or verifier and task ordering remain fixed; the verifier is not learned. Theorem 4.1 requires finite Π, realizable accepted conditionals and essinf α>0. Later recursion also requires Assumption 4.3. Conditional lower bounds increase, without guaranteeing improvement in every realized LLM round.

## Agent0-VL: Exploring Self-Evolving Agent for Tool-Integrated Vision-Language Reasoning

[Paper](https://proceedings.mlr.press/v306/liu26fa.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/liu26fa/liu26fa.pdf)

Authors: Jiaqi Liu; Kaiwen Xiong; Peng Xia; Yiyang Zhou; Haonian Ji; Lu Feng; Siwei Han; Mingyu Ding; Huaxiu Yao

Venue: ICML 2026

Read version: PMLR306 formal proceedings PDF;18pages

formal_publication_date: 2026-09-29; formal_publication_month: 2026-09; conference_month: 2026-07

[Body](https://raw.githubusercontent.com/mlresearch/v306/main/assets/liu26fa/liu26fa.pdf)

[Venue](https://proceedings.mlr.press/v306/liu26fa.html)

**Contribution**: The Solver reasons with tools. The Verifier emits a score in [−1,1], confidence in [0,1] and a critique, and may recheck tools. Low confidence triggers repair. Process rewards combine tool evidence, score×confidence and cross-role KL; outcome rewards and repair costs enter GRPO updates of the unified policy.

**Mechanism**: The Solver reasons with tools. The Verifier emits a score in [−1,1], confidence in [0,1] and a critique, and may recheck tools. Low confidence triggers repair. Process rewards combine tool evidence, score×confidence and cross-role KL; outcome rewards and repair costs enter GRPO updates of the unified policy. The current policy generates reasoning and its own evaluation and repair. Self-generated rewards update shared parameters, changing both the next Solver and the feedback-producing Verifier. Algorithm 1 explicitly repeats the outer policy update.

**Tasks, settings and metrics**: Training uses 200K SFT tool trajectories plus 40K in the RL data. Backbones are Qwen2.5-VL7B and Qwen3-VL8B. The setup names 7 benchmarks, whereas Table 2 contains 8 columns including MME-Real. Total GPU-hours, independent training seeds, overlap checks and complete call counts remain unspecified.

**Principal results**: Table 2 averages progress from 57.3 to 60.5, 63.6 and 65.5 over 3 iterations. These values should remain distinct from the abstract’s 12.5% headline. In Table 3, MathAvg 59.4 falls to 57.5 without repair, 53.1 without tools and 51.8 with SFT only. Table 4/Figure 3 evaluates PRM with Best-of-8 rather than single decoding.

**Training and search budget**: Training uses 200K SFT tool trajectories plus 40K in the RL data. Backbones are Qwen2.5-VL7B and Qwen3-VL8B. The setup names 7 benchmarks, whereas Table 2 contains 8 columns including MME-Real. Total GPU-hours, independent training seeds, overlap checks and complete call counts remain unspecified.

**Ablations and controls**: Table 2 averages progress from 57.3 to 60.5, 63.6 and 65.5 over 3 iterations. These values should remain distinct from the abstract’s 12.5% headline. In Table 3, MathAvg 59.4 falls to 57.5 without repair, 53.1 without tools and 51.8 with SFT only. Table 4/Figure 3 evaluates PRM with Best-of-8 rather than single decoding.

**Persistent improvement state**: Unified Solver/Verifier parameters persist across SERC iterations. Tool trajectories are initialized separately for each task.

**Inner loop**: The current policy generates reasoning and its own evaluation and repair. Self-generated rewards update shared parameters, changing both the next Solver and the feedback-producing Verifier. Algorithm 1 explicitly repeats the outer policy update.

**Cross-round feedback and outer-loop boundary**: Tools, reward composition and GRPO remain fixed. Shared self-evaluation can retain correlated bias, and tool use does not make every reward ground truth. SFT uses GPT-5/Qwen2.5-VL-72B, so no external reward during RL does not imply no external supervision across the pipeline.

**Feedback and evaluator**: The current policy generates reasoning and its own evaluation and repair. Self-generated rewards update shared parameters, changing both the next Solver and the feedback-producing Verifier. Algorithm 1 explicitly repeats the outer policy update.

**Evaluator access**: Training uses 200K SFT tool trajectories plus 40K in the RL data. Backbones are Qwen2.5-VL7B and Qwen3-VL8B. The setup names 7 benchmarks, whereas Table 2 contains 8 columns including MME-Real. Total GPU-hours, independent training seeds, overlap checks and complete call counts remain unspecified.

**Acceptance rule**: The current policy generates reasoning and its own evaluation and repair. Self-generated rewards update shared parameters, changing both the next Solver and the feedback-producing Verifier. Algorithm 1 explicitly repeats the outer policy update.

**Independent replication unit**: Independent-training seed count unknown;reported runs/seeds retain experiment-specific scope.

**Comparison conditions and limitations**: The 7/8 benchmark counts and headline averaging remain unresolved. Figure 4’s high-confidence error and repair example is not reconciled with Algorithm 1’s low-confidence gate. Role notation and exact reward versus ground-truth sources require further checking; diagrams do not reproduce an implementation. Tools, reward composition and GRPO remain fixed. Shared self-evaluation can retain correlated bias, and tool use does not make every reward ground truth. SFT uses GPT-5/Qwen2.5-VL-72B, so no external reward during RL does not imply no external supervision across the pipeline.

**Implementation scope**: The author Code entry is unknown.

**Sections and result tables**: Formal PDF selected page passages 1,3,4,5,6,7,8

Unified Solver/Verifier parameters persist across SERC iterations. Tool trajectories are initialized separately for each task. The current policy generates reasoning and its own evaluation and repair. Self-generated rewards update shared parameters, changing both the next Solver and the feedback-producing Verifier. Algorithm 1 explicitly repeats the outer policy update. Tools, reward composition and GRPO remain fixed. Shared self-evaluation can retain correlated bias, and tool use does not make every reward ground truth. SFT uses GPT-5/Qwen2.5-VL-72B, so no external reward during RL does not imply no external supervision across the pipeline.

## Conversation for Non-verifiable Learning: Self-Evolving Large Language Models through Meta-Evaluation

[Paper](https://proceedings.mlr.press/v306/sui26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/sui26a/sui26a.pdf) · [Code](https://github.com/Y-Sui/CoNL)

Authors: Yuan Sui; Bryan Hooi

Venue: ICML 2026

Read version: PMLR306 formal proceedings PDF;27pages

formal_publication_date: 2026-09-29; formal_publication_month: 2026-09; conference_month: 2026-07

[Body](https://raw.githubusercontent.com/mlresearch/v306/main/assets/sui26a/sui26a.pdf)

[Venue](https://proceedings.mlr.press/v306/sui26a.html)

**Contribution**: Four agents perform four rounds: proposal, blind pairwise ranking and critique, revision, then final ranking. BT aggregates scores before and after revision. The diagnostic reward rdiag measures positive peer-score changes in critique targets, alongside solution quality and majority alignment. Initial-ranking tokens receive zero reward; segment-level credit trains the unified policy.

**Mechanism**: Four agents perform four rounds: proposal, blind pairwise ranking and critique, revision, then final ranking. BT aggregates scores before and after revision. The diagnostic reward rdiag measures positive peer-score changes in critique targets, alongside solution quality and majority alignment. Initial-ranking tokens receive zero reward; segment-level credit trains the unified policy. Agents using the current shared policy generate critique-impact rewards. Updates to shared generator and evaluator parameters change later solutions and feedback. Peer-rated improvement is a meta-evaluation proxy, not proof of objectively correct critiques.

**Tasks, settings and metrics**: The setup samples 3500 DeepMath-103K questions at difficulty 6–10 and mixes AIME24/25, GPQA, FrontierScience and USACO. It uses 4 agents, learning rate 3e-5, weights 1/2/1, a 32K context and 16000 tokens per response. Tables report means±standard deviations over 3 independent runs; full training steps and GPU-hours remain unknown.

**Principal results**: Qwen3-8B CoNL/SRT-M scores are 76.5/69.8 on AIME24 and 87.1/78.8 on DeepMath. Removing the diagnostic term changes Table 4 DeepMath from 87.1 to 83.5 and AIME25 from 73.5 to 68.2. Non-verifiable HealthBench scores are 59.2±1.1 versus 55.1±1.3; plan-generation scores are 27.9±.9 versus 22.7±1.2.

**Training and search budget**: The setup samples 3500 DeepMath-103K questions at difficulty 6–10 and mixes AIME24/25, GPQA, FrontierScience and USACO. It uses 4 agents, learning rate 3e-5, weights 1/2/1, a 32K context and 16000 tokens per response. Tables report means±standard deviations over 3 independent runs; full training steps and GPU-hours remain unknown.

**Ablations and controls**: Qwen3-8B CoNL/SRT-M scores are 76.5/69.8 on AIME24 and 87.1/78.8 on DeepMath. Removing the diagnostic term changes Table 4 DeepMath from 87.1 to 83.5 and AIME25 from 73.5 to 68.2. Non-verifiable HealthBench scores are 59.2±1.1 versus 55.1±1.3; plan-generation scores are 27.9±.9 versus 22.7±1.2.

**Persistent improvement state**: Shared πθ retains generation, evaluation and revision capabilities across training batches. The 32K memory buffer compresses within-conversation history, rather than storing cross-task experience.

**Inner loop**: Agents using the current shared policy generate critique-impact rewards. Updates to shared generator and evaluator parameters change later solutions and feedback. Peer-rated improvement is a meta-evaluation proxy, not proof of objectively correct critiques.

**Cross-round feedback and outer-loop boundary**: BT, personas and reward weights are fixed. Training omits gold labels but includes benchmark test-time training, so it does not establish clean unseen-task generalization. Blind rankings reduce within-round copying without eliminating shared bias or collusion.

**Feedback and evaluator**: Agents using the current shared policy generate critique-impact rewards. Updates to shared generator and evaluator parameters change later solutions and feedback. Peer-rated improvement is a meta-evaluation proxy, not proof of objectively correct critiques.

**Evaluator access**: The setup samples 3500 DeepMath-103K questions at difficulty 6–10 and mixes AIME24/25, GPQA, FrontierScience and USACO. It uses 4 agents, learning rate 3e-5, weights 1/2/1, a 32K context and 16000 tokens per response. Tables report means±standard deviations over 3 independent runs; full training steps and GPU-hours remain unknown.

**Acceptance rule**: Agents using the current shared policy generate critique-impact rewards. Updates to shared generator and evaluator parameters change later solutions and feedback. Peer-rated improvement is a meta-evaluation proxy, not proof of objectively correct critiques.

**Independent replication unit**: Independent-training seed count unknown;reported runs/seeds retain experiment-specific scope.

**Comparison conditions and limitations**: Higher peer scores are not independent causal ground truth. Task and tuning access, including external-rubric evaluation, must retain their TTT conditions. Table 3 reports Llama3.1-8B USACO at 7.0; the prose value 8.0±.9 belongs to the 3B row. BT, personas and reward weights are fixed. Training omits gold labels but includes benchmark test-time training, so it does not establish clean unseen-task generalization. Blind rankings reduce within-round copying without eliminating shared bias or collusion.

**Implementation scope**: The setup samples 3500 DeepMath-103K questions at difficulty 6–10 and mixes AIME24/25, GPQA, FrontierScience and USACO. It uses 4 agents, learning rate 3e-5, weights 1/2/1, a 32K context and 16000 tokens per response. Tables report means±standard deviations over 3 independent runs; full training steps and GPU-hours remain unknown. An author-associated entry is established; a fixed-revision source archive is unavailable.

**Sections and result tables**: Formal PDF selected page passages 1,3,4,5,6,7,8

Shared πθ retains generation, evaluation and revision capabilities across training batches. The 32K memory buffer compresses within-conversation history, rather than storing cross-task experience. Agents using the current shared policy generate critique-impact rewards. Updates to shared generator and evaluator parameters change later solutions and feedback. Peer-rated improvement is a meta-evaluation proxy, not proof of objectively correct critiques. BT, personas and reward weights are fixed. Training omits gold labels but includes benchmark test-time training, so it does not establish clean unseen-task generalization. Blind rankings reduce within-round copying without eliminating shared bias or collusion.

## SEAgent: Self-Evolving Computer Use Agent with Autonomous Learning from Experience

[Paper](https://proceedings.mlr.press/v306/sun26w.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/sun26w/sun26w.pdf) · [Code](https://github.com/SunzeY/SEAgent)

Authors: Zeyi Sun; Ziyu Liu; Yuhang Zang; Yuhang Cao; Xiaoyi Dong; Tong Wu; Dahua Lin; Jiaqi Wang

Venue: ICML 2026

Read version: PMLR306 formal proceedings PDF;27pages

formal_publication_date: 2026-09-29; formal_publication_month: 2026-09; conference_month: 2026-07

[Body](https://raw.githubusercontent.com/mlresearch/v306/main/assets/sun26w/sun26w.pdf)

[Venue](https://proceedings.mlr.press/v306/sun26w.html)

**Contribution**: WSM judges actions from complete screenshot trajectories and describes their changes. The Qwen2.5-72B curriculum generator uses Up/Ip, outcomes Jp and changes Cp to produce Up+1 and new tasks. Before the next phase, the actor trains with correct-step GRPO and the reported failure-action imitation term.

**Mechanism**: WSM judges actions from complete screenshot trajectories and describes their changes. The Qwen2.5-72B curriculum generator uses Up/Ip, outcomes Jp and changes Cp to produce Up+1 and new tasks. Before the next phase, the actor trains with correct-step GRPO and the reported failure-action imitation term. Execution feedback updates the guidebook and challenging-task set. Policy training then changes exploration and curricula in the next phase. Successful specialist trajectories also train a generalist through SFT, followed by multi-software RL.

**Tasks, settings and metrics**: The actor is UI-TARS-7B-DPO. WSM is distilled from 860 Chrome trajectories, and Qwen2.5-72B generates tasks. Initial means are 150.2 instructions and 1361.5 multi-turn pairs. Training uses 3 phases of 1K iterations, 8 A100 80GB GPUs, batch 16 and learning rate 2e-5. Table 2 covers 5 software applications and reports 5-run means. A generalist is trained on 3.5K successful trajectories.

**Principal results**: OSWorld overall scores are 21.5 for the base, 36.4 for specialists, 32.6 for direct general RL, 33.3 for general SFT and 40.0 for specialist-to-generalist training. Without further fine-tuning, ScienceBoard/AndroidWorld change from 3.4/33.0 to 11.3/35.5. These conditions differ from continued software evolution in Table 3.

**Training and search budget**: The actor is UI-TARS-7B-DPO. WSM is distilled from 860 Chrome trajectories, and Qwen2.5-72B generates tasks. Initial means are 150.2 instructions and 1361.5 multi-turn pairs. Training uses 3 phases of 1K iterations, 8 A100 80GB GPUs, batch 16 and learning rate 2e-5. Table 2 covers 5 software applications and reports 5-run means. A generalist is trained on 3.5K successful trajectories.

**Ablations and controls**: OSWorld overall scores are 21.5 for the base, 36.4 for specialists, 32.6 for direct general RL, 33.3 for general SFT and 40.0 for specialist-to-generalist training. Without further fine-tuning, ScienceBoard/AndroidWorld change from 3.4/33.0 to 11.3/35.5. These conditions differ from continued software evolution in Table 3.

**Persistent improvement state**: Software guidebook Up, task set Ip and actor policy πp persist across phases. WSM and the curriculum generator remain fixed.

**Inner loop**: Execution feedback updates the guidebook and challenging-task set. Policy training then changes exploration and curricula in the next phase. Successful specialist trajectories also train a generalist through SFT, followed by multi-software RL.

**Cross-round feedback and outer-loop boundary**: A fixed external curriculum generator still permits execution-driven feedback. Equation 2 is a log-ratio with a fixed πref(aF) denominator. The negative-KL description alone does not establish an explicit repulsive gradient on failure actions; formula and implementation require reconciliation.

**Feedback and evaluator**: Execution feedback updates the guidebook and challenging-task set. Policy training then changes exploration and curricula in the next phase. Successful specialist trajectories also train a generalist through SFT, followed by multi-software RL.

**Evaluator access**: The actor is UI-TARS-7B-DPO. WSM is distilled from 860 Chrome trajectories, and Qwen2.5-72B generates tasks. Initial means are 150.2 instructions and 1361.5 multi-turn pairs. Training uses 3 phases of 1K iterations, 8 A100 80GB GPUs, batch 16 and learning rate 2e-5. Table 2 covers 5 software applications and reports 5-run means. A generalist is trained on 3.5K successful trajectories.

**Acceptance rule**: Execution feedback updates the guidebook and challenging-task set. Policy training then changes exploration and curricula in the next phase. Successful specialist trajectories also train a generalist through SFT, followed by multi-software RL.

**Independent replication unit**: Independent-training seed count unknown;reported runs/seeds retain experiment-specific scope.

**Comparison conditions and limitations**: WSM training uses GPT-4o or Gemini3Pro labels, so the full pipeline is not free of external supervision. Preserve precision/NPV trade-offs, penalties caused by incorrect failure labels and action diversity. Total GPU-hours, all seed scopes and the Equation 2 implementation remain unverified. The external curriculum generator is fixed while execution feedback drives later tasks. Equation 2 is a log-ratio with a fixed πref(aF) denominator. Its negative-KL description alone does not establish an explicit repulsive gradient on failure actions; formula and implementation still require reconciliation.

**Implementation scope**: The actor is UI-TARS-7B-DPO. WSM is distilled from 860 Chrome trajectories, and Qwen2.5-72B generates tasks. Initial means are 150.2 instructions and 1361.5 multi-turn pairs. Training uses 3 phases of 1K iterations, 8 A100 80GB GPUs, batch 16 and learning rate 2e-5. Table 2 covers 5 software applications and reports 5-run means. A generalist is trained on 3.5K successful trajectories. An author-associated entry is established; a fixed-revision source archive is unavailable.

**Sections and result tables**: Formal PDF selected page passages 1,4,5,6,7,8

Software guidebook Up, task set Ip and actor policy πp persist across phases. WSM and the curriculum generator remain fixed. Execution feedback updates the guidebook and challenging-task set. Policy training then changes exploration and curricula in the next phase. Successful specialist trajectories also train a generalist through SFT, followed by multi-software RL. A fixed external curriculum generator still permits execution-driven feedback. Equation 2 is a log-ratio with a fixed πref(aF) denominator. The negative-KL description alone does not establish an explicit repulsive gradient on failure actions; formula and implementation require reconciliation.

## Propose, Solve, Verify: Self-Play Through Formal Verification

[Paper](https://proceedings.mlr.press/v306/wilf26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/wilf26a/wilf26a.pdf) · [Code](https://github.com/abwilf/psv)

Authors: Alex Wilf; Pranjal Aggarwal; Bryan Parno; Daniel Fried; Louis-Philippe Morency; Paul Pu Liang; Sean Welleck

Venue: ICML 2026

Read version: PMLR306 formal proceedings PDF;18pages

formal_publication_date: 2026-09-29; formal_publication_month: 2026-09; conference_month: 2026-07

[Body](https://raw.githubusercontent.com/mlresearch/v306/main/assets/wilf26a/wilf26a.pdf)

[Venue](https://proceedings.mlr.press/v306/wilf26a.html)

**Contribution**: The solver samples 10 solutions per specification, and Verus checks each implementation and proof. At most 1 verified solution per problem is retained for RFT. Current pass rates assign easy, medium, hard or impossible labels; 12 examples refresh the proposer context, which generates new specifications for the expanding pool.

**Mechanism**: The solver samples 10 solutions per specification, and Verus checks each implementation and proof. At most 1 verified solution per problem is retained for RFT. Current pass rates assign easy, medium, hard or impossible labels; 12 examples refresh the proposer context, which generates new specifications for the expanding pool. Updated solver capabilities change difficulty labels, refresh the proposer’s in-context examples, and expand the curriculum and verified training-data pool. A new solver is trained from the base model. Restarting parameters preserves the cross-round data and curriculum state.

**Tasks, settings and metrics**: The Qwen2.5-Coder-3B setup uses one machine with 8 L40s GPUs for approximately 24 h. Settings are temperature .8,τ_M=.2,τ_E=.8,k_trn=10,k_prop=12 and B=10000. Dafny2Verus has 271 problems, MBPP78, and HumanEval 85 functions derived from 49 programs. Evaluation uses n=100, Pass@1/5/10, and means and standard deviations over 5 seeds.

**Principal results**: Training on Dafny2Verus transfers to MBPP/HumanEval with Pass@1 of 25.25/16.18, compared with 10.99/10.99 for RFT. TTT instead uses each dataset’s questions directly as X0, and obtains 65.63 on Dafny, 36.78 on MBPP and 19.07 on HumanEval. The average metric falls from 43.31 to 27.90 without verification, to 40.87 without difficulty control, and to 38.71 without diversity control.

**Training and search budget**: The Qwen2.5-Coder-3B setup uses one machine with 8 L40s GPUs for approximately 24 h. Settings are temperature .8,τ_M=.2,τ_E=.8,k_trn=10,k_prop=12 and B=10000. Dafny2Verus has 271 problems, MBPP78, and HumanEval 85 functions derived from 49 programs. Evaluation uses n=100, Pass@1/5/10, and means and standard deviations over 5 seeds.

**Ablations and controls**: Training on Dafny2Verus transfers to MBPP/HumanEval with Pass@1 of 25.25/16.18, compared with 10.99/10.99 for RFT. TTT instead uses each dataset’s questions directly as X0, and obtains 65.63 on Dafny, 36.78 on MBPP and 19.07 on HumanEval. The average metric falls from 43.31 to 27.90 without verification, to 40.87 without difficulty control, and to 38.71 without diversity control.

**Persistent improvement state**: The expanding specification pool Xt and the verified-solution/difficulty data persist across rounds. Each solver round restarts from θ0 instead of continuing θt; the proposer updates through refreshed in-context examples rather than trained weights.

**Inner loop**: Updated solver capabilities change difficulty labels, refresh the proposer’s in-context examples, and expand the curriculum and verified training-data pool. A new solver is trained from the base model. Restarting parameters preserves the cross-round data and curriculum state.

**Cross-round feedback and outer-loop boundary**: Verus and RFT are fixed. Verification soundness is relative to the specification, trusted computing base and language subset; it does not guarantee correct or non-vacuous intended requirements. The proposer and solver are not jointly gradient-trained. Keep TTT separate from held-out transfer.

**Feedback and evaluator**: Updated solver capabilities change difficulty labels, refresh the proposer’s in-context examples, and expand the curriculum and verified training-data pool. A new solver is trained from the base model. Restarting parameters preserves the cross-round data and curriculum state.

**Evaluator access**: The Qwen2.5-Coder-3B setup uses one machine with 8 L40s GPUs for approximately 24 h. Settings are temperature .8,τ_M=.2,τ_E=.8,k_trn=10,k_prop=12 and B=10000. Dafny2Verus has 271 problems, MBPP78, and HumanEval 85 functions derived from 49 programs. Evaluation uses n=100, Pass@1/5/10, and means and standard deviations over 5 seeds.

**Acceptance rule**: Updated solver capabilities change difficulty labels, refresh the proposer’s in-context examples, and expand the curriculum and verified training-data pool. A new solver is trained from the base model. Restarting parameters preserves the cross-round data and curriculum state.

**Independent replication unit**: Independent-training seed count unknown;reported runs/seeds retain experiment-specific scope.

**Comparison conditions and limitations**: The 85 HumanEval functions are not 85 independent original programs. Statistics over 5 seeds do not establish 5 independent training runs. Only 47.7% of unique proposed specifications are valid, and target difficulty distributions overlap substantially. The non-hackable-verification claim does not establish a fully audited trusted computing base or absence of vacuity. Verus and RFT are fixed. Soundness is relative to the specification, trusted computing base and language subset; it does not guarantee that intended requirements are correct or non-vacuous. The proposer and solver are not jointly gradient-trained. Keep TTT separate from held-out transfer.

**Implementation scope**: The Qwen2.5-Coder-3B setup uses one machine with 8 L40s GPUs for approximately 24 h. Settings are temperature .8,τ_M=.2,τ_E=.8,k_trn=10,k_prop=12 and B=10000. Dafny2Verus has 271 problems, MBPP78, and HumanEval 85 functions derived from 49 programs. Evaluation uses n=100, Pass@1/5/10, and means and standard deviations over 5 seeds. An author-associated entry is established; a fixed-revision source archive is unavailable.

**Sections and result tables**: Formal PDF selected page passages 1,3,4,5,6,7,8,16

The expanding specification pool Xt and the verified-solution/difficulty data persist across rounds. Each solver round restarts from θ0 instead of continuing θt; the proposer updates through refreshed in-context examples rather than trained weights. Updated solver capabilities change difficulty labels, refresh the proposer’s in-context examples, and expand the curriculum and verified training-data pool. A new solver is trained from the base model. Restarting parameters preserves the cross-round data and curriculum state. Verus and RFT are fixed. Verification soundness is relative to the specification, trusted computing base and language subset; it does not guarantee correct or non-vacuous intended requirements. The proposer and solver are not jointly gradient-trained. Keep TTT separate from held-out transfer.

## D2Evo: Dual Difficulty-Aware Self-Evolution for Data-Efficient Reinforcement Learning

[Paper](https://proceedings.mlr.press/v306/zhang26cm.html) · [PDF](https://arxiv.org/pdf/2605.17037)

Authors: Ru Zhang; Renda Li; Ziyu Ma; Weijie Qiu; Chongyang Tao; Yong Wang; Xiangxiang Chu

Venue: ICML 2026

Read version: 2605.17037v1;16pages

first_arxiv_date: 2026-05-16; updated_date: 2026-05-16; first_public_date: 2026-05-16; formal_publication_date: 2026-09-29; formal_publication_month: 2026-09; conference_month: 2026-07

[Body](https://arxiv.org/pdf/2605.17037)

[Venue](https://proceedings.mlr.press/v306/zhang26cm.html)

**Contribution**: A frozen previous-Solver snapshot estimates difficulty and identifies real anchors. GRPO trains the question generator; the Solver then trains on real anchors and filtered pseudo-labeled questions. The updated Solver recalibrates the next round. Algorithm 1 sequentially transfers weights between roles.

**Mechanism**: A frozen previous-Solver snapshot estimates difficulty and identifies real anchors. GRPO trains the question generator; the Solver then trains on real anchors and filtered pseudo-labeled questions. The updated Solver recalibrates the next round. Algorithm 1 sequentially transfers weights between roles. Current-Solver voting rates control generation rewards and filtering. Policy updates therefore change the next training distribution.

**Tasks, settings and metrics**: Backbones are Qwen3-4B/8B Base and Llama3.1-8B-Instruct. GPT-5.2 filters 3180 anchors from OpenRs-7K. Real-question difficulty uses N=32 and [.4,.8]; generated-question difficulty uses Nv=10 and [.4,.6], with a=2 and Solver α=.9. Both roles use learning rate 1e-6, batch 32, accumulation 4, length 4096, one epoch and G=8. Temperatures are .7/1.0.

**Principal results**: Seven-mathematics benchmark averages rise from 43.87 to 51.35 for 4B and from 47.24 to 55.32 for 8B. Reported real-data totals across three rounds are 1.4K/1.7K. General-reasoning averages of 32.16/36.13 remain below SPICE at 33.53/38.53.

**Training and search budget**: Backbones are Qwen3-4B/8B Base and Llama3.1-8B-Instruct. GPT-5.2 filters 3180 anchors from OpenRs-7K. Real-question difficulty uses N=32 and [.4,.8]; generated-question difficulty uses Nv=10 and [.4,.6], with a=2 and Solver α=.9. Both roles use learning rate 1e-6, batch 32, accumulation 4, length 4096, one epoch and G=8. Temperatures are .7/1.0.

**Ablations and controls**: For 4B, MathAvg is 51.35 for the full method, 47.94 without the Questioner, 49.99 without shared weights, 48.71 without synthesis and 49.22 with random anchors. The corresponding 8B values are 55.32 versus 51.40/53.14/53.55/53.11.

**Persistent improvement state**: Policy weights, refreshed anchors and synthetic training buffers persist across rounds.

**Inner loop**: Current-Solver voting rates control generation rewards and filtering. Policy updates therefore change the next training distribution.

**Cross-round feedback and outer-loop boundary**: GRPO, reward shaping and filters are prescribed. The generator and Solver evolve and change subsequent training data.

**Feedback and evaluator**: Current-Solver voting rates control generation rewards and filtering. Policy updates therefore change the next training distribution.

**Evaluator access**: Backbones are Qwen3-4B/8B Base and Llama3.1-8B-Instruct. GPT-5.2 filters 3180 anchors from OpenRs-7K. Real-question difficulty uses N=32 and [.4,.8]; generated-question difficulty uses Nv=10 and [.4,.6], with a=2 and Solver α=.9. Both roles use learning rate 1e-6, batch 32, accumulation 4, length 4096, one epoch and G=8. Temperatures are .7/1.0.

**Acceptance rule**: Current-Solver voting rates control generation rewards and filtering. Policy updates therefore change the next training distribution.

**Independent replication unit**: Independent-training seed count unknown;reported runs/seeds retain experiment-specific scope.

**Comparison conditions and limitations**: Real-data counts do not include all generation, scoring or GPU costs. GPT-5.2 supplies initial solutions and label checks; voting is not independent truth. Hardware, total GPU-hours, independent training seeds and semantic deduplication remain unknown.

**Implementation scope**: The author Code entry is unknown.

**Sections and result tables**: PDF pages 1,3,4,5,6,12

Policy weights, refreshed anchors and synthetic training buffers persist across rounds. Current-Solver voting rates control generation rewards and filtering. Policy updates therefore change the next training distribution. GRPO, reward shaping and filters are prescribed. The generator and Solver evolve and change subsequent training data.

## Can Recommender Systems Teach Themselves? A Recursive Self-Improving Framework with Fidelity Control

[Paper](https://proceedings.mlr.press/v306/zhang26gf.html) · [PDF](https://arxiv.org/pdf/2602.15659v2) · [Code](https://github.com/USTC-StarTeam/RSIR)

Authors: Luankang Zhang; Hao Wang; Zhongzhou Liu; Mingjia Yin; Yonghao Huang; Jiaqi Li; Wei Guo; Yong Liu; Huifeng Guo; Defu Lian; Enhong Chen

Venue: ICML 2026

Read version: 2602.15659v2;26pages

updated_date: 2026-05-09; formal_publication_date: 2026-09-29; formal_publication_month: 2026-09; conference_month: 2026-07

[Body](https://arxiv.org/pdf/2602.15659v2)

[Venue](https://proceedings.mlr.press/v306/zhang26gf.html)

**Contribution**: The current recommender extends logged-history prefixes through hybrid historical and global top-k exploration. A rank≤τ fidelity check on target-tail items stops divergent sequences. Deduplicated sequences of sufficient length augment D_k before successor training.

**Mechanism**: The current recommender extends logged-history prefixes through hybrid historical and global top-k exploration. A rank≤τ fidelity check on target-tail items stops divergent sequences. Deduplicated sequences of sufficient length augment D_k before successor training. Model θ_k generates data and applies fidelity filtering, producing the expanded dataset D_k+1. Training yields θ_k+1, which generates the next data. This is a continuing loop rather than one-time static-teacher distillation.

**Tasks, settings and metrics**: The four 5-core datasets are Toys, Beauty, Sports and Yelp, evaluated with SASRec, CL4SRec and HSTU. The last item is held out for testing and the penultimate for validation. Metrics are NDCG/Recall@10/20. Training uses at most 1000 epochs, patience 20 and one GPU. User counts are 19412/22363/35598/30431; item counts are 11876/12066/18281/20014; interaction counts are 106254/127598/187694/216733.

**Principal results**: For SASRec on Sports, three-round Recall@10 without fidelity is .0472/.0384/.0210, versus .0512/.0517/.0528 with fidelity. Table 1 improvements relative to the best baseline differ from gains relative to the base model.

**Training and search budget**: The four 5-core datasets are Toys, Beauty, Sports and Yelp, evaluated with SASRec, CL4SRec and HSTU. The last item is held out for testing and the penultimate for validation. Metrics are NDCG/Recall@10/20. Training uses at most 1000 epochs, patience 20 and one GPU. User counts are 19412/22363/35598/30431; item counts are 11876/12066/18281/20014; interaction counts are 106254/127598/187694/216733.

**Ablations and controls**: For SASRec on Sports, fidelity versus no-fidelity Recall@10 is .0512/.0517/.0528 versus .0472/.0384/.0210 over 3 rounds. NDCG@10 is .0293/.0294/.0298 versus .0273/.0209/.0119.

**Persistent improvement state**: The growing interaction dataset D_k and its generating models persist. Default RSIR trains each successor from fresh random initialization; RSIR-FT continues fine-tuning.

**Inner loop**: Model θ_k generates data and applies fidelity filtering, producing the expanded dataset D_k+1. Training yields θ_k+1, which generates the next data. This is a continuing loop rather than one-time static-teacher distillation.

**Cross-round feedback and outer-loop boundary**: Exploration rules, rank thresholds and the trainer remain fixed. Updated models change subsequent data, while finite-round gains may saturate.

**Feedback and evaluator**: Model θ_k generates data and applies fidelity filtering, producing the expanded dataset D_k+1. Training yields θ_k+1, which generates the next data. This is a continuing loop rather than one-time static-teacher distillation.

**Evaluator access**: The four 5-core datasets are Toys, Beauty, Sports and Yelp, evaluated with SASRec, CL4SRec and HSTU. The last item is held out for testing and the penultimate for validation. Metrics are NDCG/Recall@10/20. Training uses at most 1000 epochs, patience 20 and one GPU. User counts are 19412/22363/35598/30431; item counts are 11876/12066/18281/20014; interaction counts are 106254/127598/187694/216733.

**Acceptance rule**: Model θ_k generates data and applies fidelity filtering, producing the expanded dataset D_k+1. Training yields θ_k+1, which generates the next data. This is a continuing loop rather than one-time static-teacher distillation.

**Independent replication unit**: Independent-training seed count unknown;reported runs/seeds retain experiment-specific scope.

**Comparison conditions and limitations**: Rank fidelity is a proxy for the current model’s preferences. The target tail is a held-out segment of an existing log. Its isolation from the last two validation/test items requires further checking; neither leakage nor its absence is established. The full statistical testing procedure for p<0.05 and the seed count remain unknown. The exact GPU model and GPU-hours also remain unknown.

**Implementation scope**: The four 5-core datasets are Toys, Beauty, Sports and Yelp, evaluated with SASRec, CL4SRec and HSTU. The last item is held out for testing and the penultimate for validation. Metrics are NDCG/Recall@10/20. Training uses at most 1000 epochs, patience 20 and one GPU. User counts are 19412/22363/35598/30431; item counts are 11876/12066/18281/20014; interaction counts are 106254/127598/187694/216733. An author-associated entry is established; a fixed-revision source archive is unavailable.

**Sections and result tables**: PDF pages 1,3,4,5,6,7,14

The growing interaction dataset D_k and its generating models persist. Default RSIR trains each successor from fresh random initialization; RSIR-FT continues fine-tuning. Model θ_k generates data and applies fidelity filtering, producing the expanded dataset D_k+1. Training yields θ_k+1, which generates the next data. This is a continuing loop rather than one-time static-teacher distillation. Exploration rules, rank thresholds and the trainer remain fixed. Updated models change subsequent data, while finite-round gains may saturate.

## Large Language Model Agents Are Not Always Faithful Self-Evolvers

[Paper](https://proceedings.mlr.press/v306/zhao26aw.html) · [PDF](https://arxiv.org/pdf/2601.22436) · [Code](https://github.com/Dreamcatcher0622/Faithfulness)

Authors: Weixiang Zhao; Yingshuo Wang; Yichen Zhang; Yang Deng; Yanyan Zhao; Wanxiang Che; Bing Qin; Ting Liu

Venue: ICML 2026

Read version: 2601.22436v3;26pages

updated_date: 2026-06-12; formal_publication_date: 2026-09-29; formal_publication_month: 2026-09; conference_month: 2026-07

[Body](https://arxiv.org/pdf/2601.22436)

[Venue](https://proceedings.mlr.press/v306/zhao26aw.html)

**Contribution**: Controlled interventions on raw and condensed experience distinguish section removal from removal of meaning while preserving formatting. Raw-memory interventions are Empty, Shuffle and Irrelevant. Condensed-memory interventions are Empty, Corrupt, Irrelevant and Filler.

**Mechanism**: Controlled interventions on raw and condensed experience distinguish section removal from removal of meaning while preserving formatting. Raw-memory interventions are Empty, Shuffle and Irrelevant. Condensed-memory interventions are Empty, Corrupt, Irrelevant and Filler. The evaluation includes actual online memory loops and tests whether behavior depends on retrieved experience. It does not introduce another training algorithm.

**Tasks, settings and metrics**: The study covers four frameworks and nine benchmarks across four domains: HotpotQA, FEVER, GPQA-Diamond, MMLU-Pro Eng, AIME2024, Game24, ALFWorld, WebArena and WebShop. The abstract reports 13 backbones, whereas Section 3.1 reports 10. API execution and local vLLM/A800 deployments have different access conditions.

**Principal results**: Perturbing raw experience often causes substantial performance degradation. Semantic changes to condensed memory have weaker or inconsistent effects. In condensed-only ReasoningBank, section removal differs from keeping irrelevant or corrupted text. Benefits from having a section do not establish semantic faithfulness.

**Training and search budget**: The study introduces no new policy-training algorithm. API and local vLLM/A800 settings are execution conditions; agent backbones remain frozen.

**Ablations and controls**: Whole-section removal is distinct from format-preserving Empty. Raw memory also uses Shuffle/Irrelevant; condensed memory uses Corrupt/Irrelevant/Filler. On ExpeL ALFWorld, the baseline is 75, without raw memory 0, and raw Empty 2.2. Without condensed memory it is 72.4, versus 76.9 with condensed Corrupt. These are separate conditions, not universal effects across frameworks.

**Persistent improvement state**: The evaluated state includes offline ExpeL experience and memory accumulated and reused online by Dynamic Cheatsheet, ReasoningBank and G-Memory. Backbones remain frozen.

**Inner loop**: The evaluation includes actual online memory loops and tests whether behavior depends on retrieved experience. It does not introduce another training algorithm.

**Cross-round feedback and outer-loop boundary**: Persistent memory can evolve with frozen backbones. Conditional intervention effects do not identify every source of overall performance gains.

**Feedback and evaluator**: The evaluation includes actual online memory loops and tests whether behavior depends on retrieved experience. It does not introduce another training algorithm.

**Evaluator access**: The study covers four frameworks and nine benchmarks across four domains: HotpotQA, FEVER, GPQA-Diamond, MMLU-Pro Eng, AIME2024, Game24, ALFWorld, WebArena and WebShop. The abstract reports 13 backbones, whereas Section 3.1 reports 10. API execution and local vLLM/A800 deployments have different access conditions.

**Acceptance rule**: The evaluation includes actual online memory loops and tests whether behavior depends on retrieved experience. It does not introduce another training algorithm.

**Independent replication unit**: Independent-training seed count unknown;reported runs/seeds retain experiment-specific scope.

**Comparison conditions and limitations**: The 13/10 model-count discrepancy remains unresolved. Instance counts, independent seeds, confidence intervals and complete budgets remain unknown.

**Implementation scope**: The study covers four frameworks and nine benchmarks across four domains: HotpotQA, FEVER, GPQA-Diamond, MMLU-Pro Eng, AIME2024, Game24, ALFWorld, WebArena and WebShop. The abstract reports 13 backbones, whereas Section 3.1 reports 10. API execution and local vLLM/A800 deployments have different access conditions. An author-associated entry is established; a fixed-revision source archive is unavailable.

**Sections and result tables**: PDF pages 1,3,4,5

The study evaluates offline ExpeL experience and cross-task memory accumulated by Dynamic Cheatsheet, ReasoningBank and G-Memory. Removal, format-preserving and semantic interventions test downstream dependence on retrieved experience. Backbones remain frozen; the contribution evaluates faithfulness in persistent-feedback systems.

## Auto-Dreamer: Learning Offline Memory Consolidation for Language Agents

[Paper](https://neurips.cc/virtual/2026/poster/152534) · [PDF](https://arxiv.org/pdf/2605.20616)

Authors: Chongrui Ye; Yuxiang Liu; Yu Wang; Haofei Yu; Yining Zhao; Ge Liu; Julian McAuley; Jiaxuan You

Venue: NeurIPS 2026

Read version: 2605.20616v1;33pages

first_arxiv_date: 2026-05-20; updated_date: 2026-05-20; first_public_date: 2026-05-20; conference_month: 2026-12

[Body](https://arxiv.org/pdf/2605.20616)

[Venue](https://neurips.cc/virtual/2026/poster/152534)

**Contribution**: An append-only writer rapidly adds semantic and procedural entries. A learned offline consolidator reads a memory region and provenance traces, then replaces R with S. GRPO trains the updater using frozen-agent utility on disjoint V and utility differences from random set masks.

**Mechanism**: An append-only writer rapidly adds semantic and procedural entries. A learned offline consolidator reads a memory region and provenance traces, then replaces R with S. GRPO trains the updater using frozen-agent utility on disjoint V and utility differences from random set masks. New trajectories produce new or recently retrieved working-region entries. Consolidation replaces memory content, affecting later retrieval and trajectories.

**Tasks, settings and metrics**: Empty-bank streams contain 274 ALFWorld, 660 ScienceWorld and 117 WebArena tasks. Retrieval uses top 3 entries within 1500 tokens, with top-1 refresh every 8 steps. The Qwen3-14B consolidator trains for 200 steps with batch 16, G=8 and eight H100 GPUs. ScienceWorld training transfers to ALFWorld/WebArena. Consumers are Qwen3.5-9B or Gemini3-flash-preview.

**Principal results**: Online success rates are 60.2/41.1/52.3; final active-bank sizes are 10954/6947/927 tokens. Single consolidation from the same B0 gives success rates of 72.7/44.3, a separate condition.

**Training and search budget**: Empty-bank streams contain 274 ALFWorld, 660 ScienceWorld and 117 WebArena tasks. Retrieval uses top 3 entries within 1500 tokens, with top-1 refresh every 8 steps. The Qwen3-14B consolidator trains for 200 steps with batch 16, G=8 and eight H100 GPUs. ScienceWorld training transfers to ALFWorld/WebArena. Consumers are Qwen3.5-9B or Gemini3-flash-preview.

**Ablations and controls**: Single consolidation from the same B0 gives ALFWorld 72.7 and ScienceWorld 44.3 under a separate protocol. Keep untrained rewriting distinct from learned consolidation. Random-set-mask differences do not provide exact per-entry credit. Final-bank token counts exclude retained provenance traces.

**Persistent improvement state**: Memory bank B and raw trajectory log T persist across deployment sessions. Consolidator parameters θ persist during training.

**Inner loop**: New trajectories produce new or recently retrieved working-region entries. Consolidation replaces memory content, affecting later retrieval and trajectories.

**Cross-round feedback and outer-loop boundary**: The agent, retriever, writer, schema and token budget remain fixed. The update operator is learned, and memory content continues changing beyond a single static offline bank.

**Feedback and evaluator**: New trajectories produce new or recently retrieved working-region entries. Consolidation replaces memory content, affecting later retrieval and trajectories.

**Evaluator access**: Empty-bank streams contain 274 ALFWorld, 660 ScienceWorld and 117 WebArena tasks. Retrieval uses top 3 entries within 1500 tokens, with top-1 refresh every 8 steps. The Qwen3-14B consolidator trains for 200 steps with batch 16, G=8 and eight H100 GPUs. ScienceWorld training transfers to ALFWorld/WebArena. Consumers are Qwen3.5-9B or Gemini3-flash-preview.

**Acceptance rule**: New trajectories produce new or recently retrieved working-region entries. Consolidation replaces memory content, affecting later retrieval and trajectories.

**Independent replication unit**: Independent-training seed count unknown;reported runs/seeds retain experiment-specific scope.

**Comparison conditions and limitations**: Random-set masking does not give independent causal credit to each entry. Training uses a local bank=S, whereas deployment uses the whole bank. Final-bank token counts omit trace storage and complete call costs. Point estimates omit seed and order variation. Preserve untrained-consolidator controls and task-family exclusions.

**Implementation scope**: The author Code entry is unknown.

**Sections and result tables**: PDF pages 1,3,4,5,6,7

Memory bank B and raw trajectory log T persist across deployment sessions. Consolidator parameters θ persist during training. New trajectories produce new or recently retrieved working-region entries. Consolidation replaces memory content, affecting later retrieval and trajectories. The agent, retriever, writer, schema and token budget remain fixed. The update operator is learned, and memory content continues changing beyond a single static offline bank.

## Evolving Agent Teams

[Paper](https://neurips.cc/virtual/2026/poster/153181) · [PDF](https://arxiv.org/pdf/2610.36848) · [Code](https://github.com/caoshiyi/EAT)

Authors: Shiyi Cao; Ziming Mao; Dacheng Li; Joseph E. Gonzalez; Ion Stoica

Venue: NeurIPS 2026

Read version: 2610.36848v1;17pages

first_arxiv_date: 2026-10-27; updated_date: 2026-10-27; first_public_date: 2026-10-27; conference_month: 2026-12

[Body](https://arxiv.org/pdf/2610.36848)

[Venue](https://neurips.cc/virtual/2026/poster/153181)

**Contribution**: A supervisor diagnoses failures, successes and stagnation, then redesigns T=(roles, coordination, knowledge management). It introduces roles, isolated branches and knowledge integration. Team execution supplies evidence for the next meta-optimization step.

**Mechanism**: A supervisor diagnoses failures, successes and stagnation, then redesigns T=(roles, coordination, knowledge management). It introduces roles, isolated branches and knowledge integration. Team execution supplies evidence for the next meta-optimization step. Execution produces outcomes and failure patterns that modify the search procedure T before the next team executes. Thus, the improvement procedure changes, not only the final static kernel.

**Tasks, settings and metrics**: Four kernel tasks are FA4/GDN/MLA/G+AR, with 24/100/47/5 workloads, evaluated on H100/B200. Metrics are geometric-mean latency speedup and token-priced API cost. Main settings report the best of two runs. Fixed-team/Codex ablations use one run, and the extended Section 4.7 setting also uses one run.

**Principal results**: At controlled budget, MLA achieves approximately .74–.75×, versus 1.21× with extended budget. Baseline planning overhead on small shapes affects GDN. In its best run, 43/100 workloads still trail the baseline. Extended-budget gains are not universal equal-budget wins.

**Training and search budget**: Four kernel tasks are FA4/GDN/MLA/G+AR, with 24/100/47/5 workloads, evaluated on H100/B200. Metrics are geometric-mean latency speedup and token-priced API cost. Main settings report the best of two runs. Fixed-team/Codex ablations use one run, and the extended Section 4.7 setting also uses one run.

**Ablations and controls**: Main settings select the best of 2 runs; fixed-team/Codex ablations use 1 run. MLA is approximately .74–.75× at controlled budget and 1.21× after extension. The best GDN run still trails the baseline on 43/100 workloads.

**Persistent improvement state**: Shared K persists across team versions, retaining lessons, evolution history, code and per-role artifacts, and updated T.

**Inner loop**: Execution produces outcomes and failure patterns that modify the search procedure T before the next team executes. Thus, the improvement procedure changes, not only the final static kernel.

**Cross-round feedback and outer-loop boundary**: The supervisor model and tools remain fixed while T evolves. Evidence mainly concerns successive teams for one optimization target. Transfer of a learned improver across independent targets remains unknown.

**Feedback and evaluator**: Execution produces outcomes and failure patterns that modify the search procedure T before the next team executes. Thus, the improvement procedure changes, not only the final static kernel.

**Evaluator access**: Four kernel tasks are FA4/GDN/MLA/G+AR, with 24/100/47/5 workloads, evaluated on H100/B200. Metrics are geometric-mean latency speedup and token-priced API cost. Main settings report the best of two runs. Fixed-team/Codex ablations use one run, and the extended Section 4.7 setting also uses one run.

**Acceptance rule**: Execution produces outcomes and failure patterns that modify the search procedure T before the next team executes. Thus, the improvement procedure changes, not only the final static kernel.

**Independent replication unit**: Independent-training seed count unknown;reported runs/seeds retain experiment-specific scope.

**Comparison conditions and limitations**: The study does not establish general cross-query policy learning, parameter self-modification or unbounded recursion. Best-of-two-run selection limits statistical interpretation. Keep tasks, GPUs, model choices and extended costs separate.

**Implementation scope**: Four kernel tasks are FA4/GDN/MLA/G+AR, with 24/100/47/5 workloads, evaluated on H100/B200. Metrics are geometric-mean latency speedup and token-priced API cost. Main settings report the best of two runs. Fixed-team/Codex ablations use one run, and the extended Section 4.7 setting also uses one run. An author-associated entry is established; a fixed-revision source archive is unavailable.

**Sections and result tables**: PDF pages 1,3,4,5,6,7,10

Shared K persists across team versions, retaining lessons, evolution history, code and per-role artifacts, and updated T. Execution produces outcomes and failure patterns that modify the search procedure T before the next team executes. Thus, the improvement procedure changes, not only the final static kernel. The supervisor model and tools remain fixed while T evolves. Evidence mainly concerns successive teams for one optimization target. Transfer of a learned improver across independent targets remains unknown.

## GenEnv: Difficulty-Aligned Co-Evolution Between LLM Agents and Environment Simulators

[Paper](https://neurips.cc/virtual/2026/poster/152039) · [PDF](https://arxiv.org/pdf/2512.19682) · [Code](https://github.com/Gen-Verse/GenEnv)

Authors: Jiacheng Guo; Ling Yang; Peter Chen; Qixin Xiao; Yinjie Wang; Xinzhe Juan; Jiahao Qiu; Ke Shen; Mengdi Wang

Venue: NeurIPS 2026

Read version: 2512.19682v2;23pages

updated_date: 2025-12-23; conference_month: 2026-12

[Body](https://arxiv.org/pdf/2512.19682)

[Venue](https://neurips.cc/virtual/2026/poster/152039)

**Contribution**: GRPO trains the agent on tasks from the current simulator. RWR trains the environment policy to favor success rates near α=.5, changing the next task distribution.

**Mechanism**: GRPO trains the agent on tasks from the current simulator. RWR trains the environment policy to favor success rates near α=.5, changing the next task distribution. Simulator task, checker and reference generation lead to agent execution. Task and difficulty rewards then drive co-training and pool expansion before new generation.

**Tasks, settings and metrics**: Both agent and environment use Qwen2.5-7B. Training uses 10 epochs, batch 64 and a maximum combined prompt/response length of 9000. Environment RWR follows the matched epoch frequency with λ=1 and α=.5; environment updates are skipped when |p−α|>.1. ALFWorld official validation tasks are decomposed into steps. BFCL long-context turns are treated independently, and TravelPlanner averages four metrics.

**Principal results**: The five-benchmark mean rises from 33.0 to 53.6. ALFWorld rises from 14.2 to 54.5, a 40.3-point gain; API rises from 61.6 to 79.1, a 17.5-point gain. A separate BFCL data-efficiency comparison gives 45.8 versus Gemini at 43.8 with 3.3× data. This is not a total-cost ratio.

**Training and search budget**: Both agent and environment use Qwen2.5-7B. Training uses 10 epochs, batch 64 and a maximum combined prompt/response length of 9000. Environment RWR follows the matched epoch frequency with λ=1 and α=.5; environment updates are skipped when |p−α|>.1. ALFWorld official validation tasks are decomposed into steps. BFCL long-context turns are treated independently, and TravelPlanner averages four metrics.

**Ablations and controls**: The five-benchmark mean rises from 33.0 to 53.6. ALFWorld changes 14.2→54.5, or 40.3 percentage points, and API changes 61.6→79.1, or 17.5 points. The separate BFCL comparison is 45.8 versus Gemini 43.8 with 3.3× data. It does not establish 3.3× total-compute savings.

**Persistent improvement state**: Agent and environment parameters persist, along with growing Dtrain trace pools and Denv generation-pair pools.

**Inner loop**: Simulator task, checker and reference generation lead to agent execution. Task and difficulty rewards then drive co-training and pool expansion before new generation.

**Cross-round feedback and outer-loop boundary**: Rewards, validity checks and optimizers remain fixed. The simulator is a learned curriculum policy, not a one-time static expert augmentation.

**Feedback and evaluator**: Simulator task, checker and reference generation lead to agent execution. Task and difficulty rewards then drive co-training and pool expansion before new generation.

**Evaluator access**: Both agent and environment use Qwen2.5-7B. Training uses 10 epochs, batch 64 and a maximum combined prompt/response length of 9000. Environment RWR follows the matched epoch frequency with λ=1 and α=.5; environment updates are skipped when |p−α|>.1. ALFWorld official validation tasks are decomposed into steps. BFCL long-context turns are treated independently, and TravelPlanner averages four metrics.

**Acceptance rule**: Simulator task, checker and reference generation lead to agent execution. Task and difficulty rewards then drive co-training and pool expansion before new generation.

**Independent replication unit**: Independent-training seed count unknown;reported runs/seeds retain experiment-specific scope.

**Comparison conditions and limitations**: Simulator checker and reference reliability are distinct from generalization in real environments. Ranking consistency assumes a fixed policy and independent Bernoulli samples; it does not guarantee convergence of full co-training. Hardware, GPU-hours, complete task counts and independent seeds remain unknown. Keep the arXiv marker of 23 Dec 2025 distinct from the displayed date of 24 Dec 2025.

**Implementation scope**: Both agent and environment use Qwen2.5-7B. Training uses 10 epochs, batch 64 and a maximum combined prompt/response length of 9000. Environment RWR follows the matched epoch frequency with λ=1 and α=.5; environment updates are skipped when |p−α|>.1. ALFWorld official validation tasks are decomposed into steps. BFCL long-context turns are treated independently, and TravelPlanner averages four metrics. An author-associated entry is established; a fixed-revision source archive is unavailable.

**Sections and result tables**: PDF pages 1,3,4,5,8,9,10

Agent and environment parameters persist, along with growing Dtrain trace pools and Denv generation-pair pools. Simulator task, checker and reference generation lead to agent execution. Task and difficulty rewards then drive co-training and pool expansion before new generation. Rewards, validity checks and optimizers remain fixed. The simulator is a learned curriculum policy, not a one-time static expert augmentation.

