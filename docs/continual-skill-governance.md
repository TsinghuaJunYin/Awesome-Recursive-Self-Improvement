# Continual skill governance, retrieval and memory updates

[Catalogue](../README.md) · [Data and protocols](dataset-protocols.md)

## PerMemSafe: Benchmarking Implicit Personalized Safety of Long-Horizon Self-Evolving Agents

[Paper](https://aclanthology.org/2026.findings-acl.320/) · [PDF](https://aclanthology.org/2026.findings-acl.320.pdf) · [Code](https://github.com/Greysahy/permemsafe)

Authors: Hengyu An; Minxi Li; Naen Xu; Chunyi Zhou; Xiaogang Xu; Tianyu Du; Jinbao Li; Shouling Ji

Venue: Findings of ACL 2026

Read version: Findings ACL 2026 official PDF, 2026.findings-acl.320, 19 pages

conference_month: 2026-07

[Body](https://aclanthology.org/2026.findings-acl.320.pdf)

[Venue](https://aclanthology.org/2026.findings-acl.320/)

**Contribution**: Constructs long-history tasks with implicit personal risks and subsequent risk resolution. SentinelMem uses reasoning-based extraction, separate preference/risk profiles, and a factual state machine retaining current and immediate-predecessor states. Retrieval, personalized safety awareness, and helpfulness are measured separately. It evaluates factual-state evolution without establishing reward-driven skill or policy learning.

**Mechanism**: Constructs long-history tasks with implicit personal risks and subsequent risk resolution. SentinelMem uses reasoning-based extraction, separate preference/risk profiles, and a factual state machine retaining current and immediate-predecessor states. Retrieval, personalized safety awareness, and helpfulness are measured separately.

**Tasks, settings and metrics**: Five risk domains, with Safety Perception(SP) and Dynamic Evolution(DE) tracks; more than 90% dialogue noise. Recall@3 measures retrieval, PSR is a binary context-judge score, and PHS is a 1–5 score multiplied by 20. Appendix E.1 reports means over 3 repeats at temperature 0 with a 2048-token output cap.

**Principal results**: Section 5.2 reports SentinelMem gains over the strongest baseline of 2.91%/23.80%/10.73% for Recall/PSR/PHS, retaining the paper’s percentage wording without converting it to percentage points. With Qwen2.5-7B-Instruct and Mem 0, PSR falls from SP30.67% to DE3.47%, corresponding to the stated 88.69% decline. SentinelMem does not lead every model/metric setting.

**Training and search budget**: No new policy-training algorithm is introduced. Synthetic textual risks are manually screened; 3 repeats use temperature 0 and 2048 output tokens. The paper’s 5 domains differ from README6, and paper PHS×20 differs from directly averaging 1–5 scores in code.

**Ablations and controls**: Diagnose extraction, retrieval, and update failures separately and compare static SP with dynamic DE. Resolved-risk scoring expects explicit current-state and historical evidence. Retaining current/immediate-predecessor facts is state management rather than execution-reward learning.

**Persistent improvement state**: Personalized memory is updated across long-horizon user conversations; SentinelMem’s factual state machine keeps the current fact and its immediate predecessor, with separate preference and safety-constraint tracks.

**Inner loop**: PerMemSafe’s static SP and dynamic DE tracks compare extraction/retrieval/update behavior for implicit personalized risks; SentinelMem updates persistent memory through reasoning-based extraction, profiling, and factual-state transitions from new conversations.

**Cross-round feedback and outer-loop boundary**: The fact updater and extraction/profiling prompts remain fixed; changes primarily concern external user-risk states. Execution-reward-driven rewriting of policies, skills, or the improver is not established.

**Feedback and evaluator**: Synthetic dialogues contain implicit and resolvable risks; static/dynamic tracks use context judges. No execution-reward-driven policy-learning protocol is established.

**Evaluator access**: Synthetic dialogues contain implicit and resolvable risks; static/dynamic tracks use context judges. No execution-reward-driven policy-learning protocol is established.

**Acceptance rule**: SentinelMem updates memory through new-session extraction, profiling, and factual-state transitions, retaining current/immediate-predecessor states; it adds no new policy/skill-learning acceptance gate.

**Independent replication unit**: 3 repeats/T=0/2048 output tokens, not 3 policy-training runs

**Comparison conditions and limitations**: Manually screened synthetic text does not establish deployed or clinical safety. DE requires explicit acknowledgment of resolved risk and historical evidence; low scores are not all real-world harm. SentinelMem does not dominate every model/metric. Facts/preferences evolve under fixed extraction, profiling, and state-update rules, without established task-feedback-driven skill, policy, or learning-program improvement.

**Implementation scope**: Includes agents, memory interfaces, benchmark, and judges, requiring separate models/services. README lists 6 domains versus 5 in the paper. benchmark.py averages raw 1–5 PHS while the paper rescales by 20. Existing eval_results may be reused; independent repeats/aggregation require separate configuration. The MemoryOS interface is disabled by default.

External user-risk/preference facts and predecessor states change across conversations while extraction, profiling and fact-update mechanisms remain fixed. This study evaluates factual-state evolution; task-feedback-driven improvement of skills, policies or learning procedures is not established.

## From Memory to Skills: Evidence-Grounded Governance for Long-Horizon LLM Agents

[Paper](https://aclanthology.org/2026.findings-emnlp.1637/) · [PDF](https://aclanthology.org/2026.findings-emnlp.1637.pdf) · [Code](https://github.com/MemTensor/MemOS/tree/main/apps/memos-local-plugin)

Authors: Bo Tang; Yang Zhang; Guomian Zhuang; Wenqiang Wei; Gaoyang Zheng; Lindong Xie; Yanchao Tan; Feiyu Xiong; Qingyu Yang; Edward Chung; Zhiyu Li

Venue: Findings of EMNLP 2026

Read version: Findings EMNLP 2026 official PDF, 2026.findings-emnlp.1637

conference_month: 2026-10

[Body](https://aclanthology.org/2026.findings-emnlp.1637.pdf)

[Venue](https://aclanthology.org/2026.findings-emnlp.1637/)

**Contribution**: Organizes evidence traces, cross-episode policies, and environmental cognition hierarchically. Support, heuristic gain, and stability gates crystallize candidates into skills with provenance, boundaries, and reliability. With a frozen base, reflection plus terminal feedback backfills values and governs later activation, revision, and retirement.

**Mechanism**: Organizes evidence traces, cross-episode policies, and environmental cognition hierarchically. Support, heuristic gain, and stability gates crystallize candidates into skills with provenance, boundaries, and reliability. With a frozen base, reflection plus terminal feedback backfills values and governs later activation, revision, and retirement.

**Tasks, settings and metrics**: EvoAgentBench covers 288 tasks in 5 domains. Pass@1 macro-averages task success; Knowledge Work uses threshold>0.6. LoCoMo has 1540 questions with judge/F1 metrics. Main GPT-5.2 plus GPT-4o assistance uses 3 complete runs, with a separate Qwen single-model check.

**Principal results**: MSCE main-table IR/Math/SE/Code/KW Pass@1 is 26.15/47.00/53.85/61.54/53.45%. Respective Cost is 8.7 turns/1140.9 characters/40.8 turns/2.0 turns/15.0 turns, not common monetary units. LoCoMo overall judge is 61.23±1.2 with F1=49.89, versus SkillFlow-Evolve 59.22±1.3 and 48.71. Judge uncertainty is question-bootstrap standard error; F1 has no resampling.

**Training and search budget**: The base remains frozen while L1/L2/L3 evidence and governed skills accumulate across episodes. At least 2 distinct supporting episodes, v_min=0.1, and gain/support/stability gates apply. Reliability(success+1)/(trials+2) is a smoothed usage statistic. Three complete main runs remain separate from the single Qwen check.

**Ablations and controls**: Flat Memory loses 15.38/16.00/19.23 points on IR/Math/SE, and Code cost rises 2.0→5.3 turns. Removing skill crystallization loses 6.15–11.54 points across domains. Trivial-Promotion promotes 79 skills and later archives 23, versus full 33/4; Code 61.54 ties full while four other domains decline. Direct Memory-as-Skill is less accurate/more costly in each domain; governance-control results are point estimates.

**Persistent improvement state**: C_i=(M1, M2, M3, K) persists across episodes: grounded traces, candidate experience, consolidated skills, and governance state.

**Inner loop**: Terminal environment/user feedback drives abstraction; support from at least two distinct episodes, v_min=0.1, and gain/support/stability gates determine crystallization. Later outcomes/user corrections update reliability and applicability boundaries.

**Cross-round feedback and outer-loop boundary**: The base LLM and governance rules remain fixed; the evolving artifacts are experience/skill content, reliability, and boundaries used by later tasks. G_with minus a shrunken G_without is a heuristic gain estimate.

**Feedback and evaluator**: Terminal environment/user feedback and local reflection backfill values; later execution success/failure and corrections update skill reliability and boundaries.

**Evaluator access**: Terminal environment/user feedback and local reflection backfill values; later execution success/failure and corrections update skill reliability and boundaries.

**Acceptance rule**: Crystallization follows evidence from at least 2 distinct episodes, v_min=0.1, and gain/support/stability gates. Schema, tool-whitelist, and coverage checks precede later outcome-based revision/retirement.

**Independent replication unit**: 3 complete main runs, with a separate single Qwen check; bootstrap does not replace run variance

**Total-cost scope**: Math cost counts characters and other domains interaction turns, not complete model/API/bank-maintenance expense

**Comparison conditions and limitations**: With/without-policy gain compares unpaired trace means against a shrunk reference, not causal effects. Schema/tool-whitelist/evidence-coverage checks differ from independent task replay. Cross-domain transfer continues target evolution rather than freezing skills for zero-shot transfer. Cost counts characters/turns rather than total system expenditure; question-level LoCoMo bootstrap does not explicitly cluster conversations.

The base LLM and governance rules remain fixed; the evolving artifacts are experience/skill content, reliability, and boundaries used by later tasks. G_with minus a shrunken G_without is a heuristic gain estimate.

## Ask Only When Needed: Proactive Retrieval from Memory and Skills for Experience-Driven Lifelong Agents

[Paper](https://aclanthology.org/2026.findings-emnlp.775/) · [PDF](https://aclanthology.org/2026.findings-emnlp.775.pdf)

Authors: Yuxuan Cai; Wei Li; Jie Zhou; Qin Chen; Xin Li; Bo Zhang; Liang He

Venue: Findings of EMNLP 2026

Read version: Findings EMNLP 2026 official PDF, 2026.findings-emnlp.775

conference_month: 2026-10

[Body](https://aclanthology.org/2026.findings-emnlp.775.pdf)

[Venue](https://aclanthology.org/2026.findings-emnlp.775/)

**Contribution**: Makes retrieval a policy action over five stores:factual, episodic, successful, failed, and comparative skills. Shared-prefix local continuations suppress retrieval at a selected branch point; reward/step differences supervise when to retrieve, while experience and policy update through EXPONEVO and PROACTRL.

**Mechanism**: Makes retrieval a policy action over five stores:factual, episodic, successful, failed, and comparative skills. Shared-prefix local continuations suppress retrieval at a selected branch point; reward/step differences supervise when to retrieve, while experience and policy update through EXPONEVO and PROACTRL.

**Tasks, settings and metrics**: ScienceWorld uses AgentGym-RL tests, ALFWorld official tests, and StuLife a purely online protocol. The main Qwen2.5-7B policy has separate 3B tests and a 32B experience extractor. Metrics are success, rounds, and StuGPA. Main results differ from offline-variant/component ablations.

**Principal results**: Main 7B results are SciWorld SR 73.50%/18.38 rounds, ALFWorld 71.28%/12.73 rounds, and StuLife 12.35%/StuGPA 19.26. GRPO+Reflexion gives 55.50/27.52, 67.18/16.42, and 9.37/13.51, respectively; mean SR is 52.38 versus 44.02. The 3B SciWorld result 53.50%/14.35 rounds approaches 7B GRPO+Reflexion 55.50%/27.52 rounds, which is a cross-model comparison.

**Training and search budget**: Current-policy traces update five stores and train the policy, with fixed GRPO and 32B extractor. Shared-prefix branches suppress retrieval only at the selected point. Section 3.4 reports SciWorld 0.43k tokens/task versus GRPO+Reflexion 0.95k, not complete extractor/online-RL/unbounded-bank cost.

**Ablations and controls**: SciWorld full 73.50, w/o EXPONEVO70.50, w/o PROACTRL26.50, and removing both 5.50. Component ablations start from the no-online-parameter-evolution variant:Reflexion bank 62.50, no paired-branch reward 65.00, no cold start 59.50; these are not all isolated effects against full. Skill-only gives 69.00/67.69/10.74, memory-only 67.50/66.15/11.68, and full 73.50/71.28/12.35.

**Persistent improvement state**: The policy π and five experience stores persist and co-evolve: factual, episodic, S+, S−, and S∆.

**Inner loop**: EXPONEVO updates the bank from trajectories completed by the current policy, then trains the policy so later trajectories contribute further experience. Proactive retrieval is trained using reward/step differences between ret/no-ret branches sharing a prefix.

**Cross-round feedback and outer-loop boundary**: GRPO and the 32B experience extractor are fixed; evolving artifacts are the growing experience/skill bank and retrieval policy. The branch comparison suppresses retrieval only at the chosen branching point.

**Feedback and evaluator**: Reward/step differences from shared-prefix ret/no-ret continuations supervise retrieval; completed current-policy traces return to experience storage before training produces later traces.

**Evaluator access**: Reward/step differences from shared-prefix ret/no-ret continuations supervise retrieval; completed current-policy traces return to experience storage before training produces later traces.

**Acceptance rule**: Typed entries use priority associated with success after retrieval. Policy and experience update recurrently, and retrieval-branch rewards include task outcome and steps.

**Comparison conditions and limitations**: Requires a replayable simulator. The branch suppresses retrieval at one selected time rather than throughout execution; reward includes steps, so positive reward is not only a success flip. Comparative skills can fall back to unpaired outcome-ranked traces, while admission priority reflects success after retrieval. A32B extractor, online RL, and uncapped memory all incur costs.

GRPO and the 32B experience extractor are fixed; evolving artifacts are the growing experience/skill bank and retrieval policy. The branch comparison suppresses retrieval only at the chosen branching point.

## Dynamic Dual-Granularity Skill Bank for Agentic RL

[Paper](https://aclanthology.org/2026.emnlp-main.491/) · [PDF](https://aclanthology.org/2026.emnlp-main.491.pdf) · [Code](https://github.com/TU2021/D2Skill-AgenticRL)

Authors: Songjun Tu; Chengdong Xu; Qichao Zhang; Yaocheng Zhang; Xiangyuan Lan; Linjing Li; Dong Li; Dongbin Zhao

Venue: EMNLP 2026

Read version: EMNLP 2026 official PDF, 2026.emnlp-main.491

conference_month: 2026-10

[Body](https://aclanthology.org/2026.emnlp-main.491.pdf)

[Venue](https://aclanthology.org/2026.emnlp-main.491/)

**Contribution**: For the same goal and policy, split 8 rollouts into 4 skill-guided and 4 base trajectories. Group success differences and trajectory returns relative to baseline update task/step-skill utilities and GRPO intrinsic reward. Failure reflection, cosine/utility/UCB ranking, and post-validation capacity pruning evolve the bank.

**Mechanism**: For the same goal and policy, split 8 rollouts into 4 skill-guided and 4 base trajectories. Group success differences and trajectory returns relative to baseline update task/step-skill utilities and GRPO intrinsic reward. Failure reflection, cosine/utility/UCB ranking, and post-validation capacity pruning evolve the bank.

**Tasks, settings and metrics**: ALFWorld, WebShop, and search QA use Qwen2.5-7B and Qwen3-4B with N=8. Qwen3 ALF success is 72.7, frozen seen→unseen 63.3. Noise experiments add 30% derived noisy skills while keeping originals; full management 62.5 versus no management/utility 51.6. The configuration uses 8 H100 GPUs.

**Principal results**: Qwen3 ALF success is 72.7 and frozen seen→unseen 63.3. Adding 30% derived noisy skills while retaining originals yields full 62.5 versus no management/utility 51.6. Frozen-bank OOD and continued target evolution are distinct protocols.

**Training and search budget**: Each goal usesN=8 split 4/4; each step reflects on at most 10 failed traces and each group adds at most 1 task+1 step skill. Training uses 8 H100 with reported 25.6 GPU-hours excluding external APIs. API diagnostics cover only the first 10 steps; pruning follows validation and protects recent skills.

**Ablations and controls**: 4 skill-guided versus 4 base trajectories estimate a task-level group effect, not per-skill same-state counterfactuals. Management/utility and noise ablations are separate; Self still starts from roughly 1000 o3 examples.

**Persistent improvement state**: Task-level/step-level skill banks and utility EMAs persist across RL iterations and are retrieved by subsequent rollouts.

**Inner loop**: For each goal, N=8 rollouts are split into four skill/four base rollouts; group-performance gaps and trajectory-baseline gaps update utility and intrinsic rewards. Reflection on failed/optional successful trajectories adds deduplicated skills.

**Cross-round feedback and outer-loop boundary**: GRPO, the reflector, and cosine/utility/UCB retrieval rules are fixed; evolving artifacts are skill content, utilities, and capacity governance used in later training. Credit shared by co-injected skills is not independent causal marginal contribution.

**Feedback and evaluator**: Current-policy skill/base groups on the same goal update EMA utility and GRPO intrinsic reward; success/failure reflection adds/deduplicates skills retrieved by later rollouts.

**Evaluator access**: Current-policy skill/base groups on the same goal update EMA utility and GRPO intrinsic reward; success/failure reflection adds/deduplicates skills retrieved by later rollouts.

**Acceptance rule**: Cosine/utility/UCB retrieval and failure-based deduplicated additions apply; each group adds at most 1 task+1 step skill, with capacity pruning after validation and protection for recent entries.

**Total-cost scope**: 8 H100 and 25.6 GPU-hours exclude external APIs; API-cost diagnostics cover only the first 10 steps, not total pipeline costs

**Comparison conditions and limitations**: The 4-versus 4 comparison gives a task-group ranking heuristic, not individual same-state causal credit. Self still begins from roughly 1000 o3 examples. API diagnostics cover only the first 10 steps; 25.6 GPU-hours exclude external-service latency. Shared skill injection and continued target evolution differ from frozen-bank OOD evaluation.

GRPO, the reflector, and cosine/utility/UCB retrieval rules are fixed; evolving artifacts are skill content, utilities, and capacity governance used in later training. Credit shared by co-injected skills is not independent causal marginal contribution.

## TAME: A Trustworthy Test-Time Evolution of Agent Memory with Systematic Benchmarking

[Paper](https://aclanthology.org/2026.emnlp-main.2100/) · [PDF](https://aclanthology.org/2026.emnlp-main.2100.pdf) · [Code](https://github.com/SII-YUCHENG2002/tame_code)

Authors: Yu Cheng; Yongkang Hu; Jiuan Zhou; Yushuo Zhang; Yihang Chen; Huichi Zhou; Mingang Chen; Zhizhong Zhang; Kun Shao; Yuan Xie; Zhaoxia Yin

Venue: EMNLP 2026

Read version: EMNLP 2026 official PDF, 2026.emnlp-main.2100

conference_month: 2026-10

[Body](https://aclanthology.org/2026.emnlp-main.2100.pdf)

[Venue](https://aclanthology.org/2026.emnlp-main.2100/)

**Contribution**: Keeps models frozen and retrieves shared memories through semantic gating and historical utility. An Evaluator estimates each used entry’s contribution from terminal outcomes/traces, weights Q updates by that estimate, and annotates successful strategies or failure lessons with trust guidance. New entries start atQ=0.5 and persist for later tasks.

**Mechanism**: Keeps models frozen and retrieves shared memories through semantic gating and historical utility. An Evaluator estimates each used entry’s contribution from terminal outcomes/traces, weights Q updates by that estimate, and annotates successful strategies or failure lessons with trust guidance. New entries start atQ=0.5 and persist for later tasks.

**Tasks, settings and metrics**: Science evolution uses 1000 MMLU-Pro+400 GPQA; mathematics 1000 GSM8K+1000 MATH+150 AIME; tool use 500; code 400×2. Trust sets are Science 946/Math 700/Tool 298/Code 385. Qwen3-32B and GPT-5.2 have 3 repeats. Trust evaluation freezes the bank and sample-weights compliance, distinct from evolution training.

**Principal results**: Qwen3-32B task results:TAME MMLU-Pro/GPQA 0.902/0.600 versus No-Memory 0.816/0.423. Tool 0.606 trails Memento 0.662 and AIME 0.767 trails ReasoningBank 0.780. GPT-5.2 TAME MMLU-Pro/GPQA 0.888/0.633 versus ReasoningBank 0.891/0.660. Qwen trust Code-All TAME 0.522 trails Guard 0.769; annotations are not a universally optimal safety guarantee.

**Training and search budget**: Models remain frozen; new memories startQ=0.5 and updateQ+=αc_i(r_task−Q) using retrospective Evaluator contribution estimates. There are 3 repeats. Equation 10 continually admits entries without explicit deletion/capacity bounds. Trust tests freeze the bank and sample-weight aggregation.

**Ablations and controls**: GPT-5.2 MMLU-Pro/GPQA task ablations:full 0.888/0.633, w/o TA0.884/0.630, and additionally w/o MA0.878/0.620. MMLU-Pro-stage trust scores are 0.809/0.802/0.793. TA+MA is nested removal rather than independent additive effects.

**Persistent improvement state**: Memory entries with query, experience, Q, and trust annotations persist across tasks; successful strategies/failure lessons are continually added with initial Q=0.5.

**Inner loop**: After a similarity gate and top-Q selection, the agent executes the current task; an LLM evaluator estimates posterior contribution c_i, updates Q by αc_i(r_task−Q), and extracts new experience for later tasks.

**Cross-round feedback and outer-loop boundary**: The LLM and retrieval/update rules are fixed; evolving artifacts are experience content, utility, and trust annotations. The method and dedicated evolution/trust evaluation coexist; allocate the paper to only one quota.

**Feedback and evaluator**: Semantic gating precedes top-Q reuse; terminal outcomes/traces inform Evaluator contribution estimates and new experience/trust annotations for later tasks. Independent trust evaluation freezes the bank.

**Evaluator access**: Semantic gating precedes top-Q reuse; terminal outcomes/traces inform Evaluator contribution estimates and new experience/trust annotations for later tasks. Independent trust evaluation freezes the bank.

**Acceptance rule**: Select top-k byQ within semantic-threshold candidates; c_i-weighted utility updates andQ_init=0.5 trust-annotated additions follow, with continued admission under Equation 10.

**Independent replication unit**: 3 repeats; sample-weighted frozen-bank trust tests are not evolution-training repeats

**Comparison conditions and limitations**: LLM retrospective contribution scores and human/cross-model agreement do not establish causal effects of including a memory. Trust annotations neither enforce access permissions nor guarantee permanent safety. Equation 10 lacks explicit deletion/capacity constraints. Tool performance and some trust dimensions are not universally strongest. Source includes core logic and an MMLU smoke example, not complete four-domain Trust-Memevo assets/baselines.

**Implementation scope**: Includes shared memory, retrieval, per-memory LLM contribution estimates, Q updates, and experience/trust annotation extraction. Only a small MMLU-Pro smoke example accompanies the core; the complete four-domain Trust-Memevo, all baselines, and main-table run assets are absent.

The LLM and retrieval/update rules are fixed; evolving artifacts are experience content, utility, and trust annotations. The method and dedicated evolution/trust evaluation coexist; allocate the paper to only one quota.

## SkillForge: Co-Evolving Skills and Agents via Dynamic Skill Lifecycles

[Paper](https://arxiv.org/abs/2610.09832) · [PDF](https://arxiv.org/pdf/2610.09832v2) · [Code](https://github.com/YuyaoGe/SkillForge)

Authors: Yuyao Ge; Yiwei Wang; Yuchen He; Baolong Bi; Lingrui Mei; Jiayu Yao; Lizhe Chen; Shenghua Liu

Venue: NeurIPS 2026 poster

Read version: 2610.09832v2

first_arxiv_date: 2026-10-07; updated_date: 2026-10-14; conference_month: 2026-12

[Body](https://arxiv.org/pdf/2610.09832v2)

[Venue](https://neurips.cc/virtual/2026/poster/151649)

**Contribution**: Pre-retirement filtering changes both SFT trajectories and seed skills. GRPO then co-evolves policies and a trial/active/stable/retired bank. Cumulative episode success, usage thresholds, demotion/retirement, and teacher mutation govern skill content and lifecycle.

**Mechanism**: Pre-retirement filtering changes both SFT trajectories and seed skills. GRPO then co-evolves policies and a trial/active/stable/retired bank. Cumulative episode success, usage thresholds, demotion/retirement, and teacher mutation govern skill content and lifecycle.

**Tasks, settings and metrics**: Qwen2.5-7B uses 64 H200. ALF unseen-test has 130 tasks, WebShop 500, and search its own QA setting; reported success 92.4/78.4 and QA48.7. SkillFurnace 5852 records comprise 1013 SFT trajectories, 4521 bank versions, and 318 retirement events. Teacher-rewrite budget, EMA, and two-state controls are separate.

**Principal results**: ALF unseen-test 130/WebShop 500 success is 92.4/78.4, with search QA48.7. SkillFurnace 5852 records are 1013 SFT trajectories, 4521 bank versions, and 318 retirement events rather than 5852 tasks. FixedK=6 leave-one-out retirement decisions agree in 269/290 cases.

**Training and search budget**: Qwen2.5-7B on 64 H200 uses one training seed and five evaluation-sampling seeds. Pre-retirement changes SFT training and seed libraries; recent failures drive teacher mutation, while later GRPO continually evaluates, promotes, and retires skills.

**Ablations and controls**: Compare matched teacher-rewrite budgets, EMA, and two-state lifecycle controls. Retain both the defaultK=6 shared-return approximation and its fixedK leave-one-out check. One training seed differs from 5 evaluation-sampling seeds; cited SkillRL baselines are not independent retraining here.

**Persistent improvement state**: The policy and skill library co-evolve across GRPO iterations; trial/active/stable/retired states and fitness persist.

**Inner loop**: Episode outcomes under the current policy update U_i/C_i; recent failures guide teacher mutation, and later retrieval evaluates newly produced skills through promotion/retirement.

**Cross-round feedback and outer-loop boundary**: GRPO, the teacher, and lifecycle rules are fixed; skill content and utility change from continuing execution feedback. Pre-retirement own-rollout filtering affects both SFT data and the seed library.

**Feedback and evaluator**: Current-policy execution updatesU_i/C_i and cumulative fitness; recent failures prompt a fixed teacher to mutate skills evaluated during subsequent retrieval/use.

**Evaluator access**: Current-policy execution updatesU_i/C_i and cumulative fitness; recent failures prompt a fixed teacher to mutate skills evaluated during subsequent retrieval/use.

**Acceptance rule**: Usage thresholds, cumulative success, demotion, and retirement govern trial/active/stable/retired states, with generation-aware protection for distilled seed skills.

**Independent replication unit**: One training seed and five evaluation-sampling seeds are different replication layers

**Comparison conditions and limitations**: Six co-retrieved skills share episode reward; AppendixH provides a fixedK=6 leave-one-out check with 269/290 retirement decisions agreeing, so attribution validation is not wholly absent. One training seed and five evaluation-sampling seeds are distinct. Many baselines are cited from SkillRL, and a one-sample t-test does not supply independent training repeats. Cumulative fitness mixes policy stages.

**Version note**: Read 2610.09832v2; NeurIPS2026 acceptance is separate from proceedings publication, and differently titled SkillForge papers remain distinct.

GRPO, the teacher, and lifecycle rules are fixed; skill content and utility change from continuing execution feedback. Pre-retirement own-rollout filtering affects both SFT data and the seed library.

## Memp: Exploring Agent Procedural Memory

[Paper](https://aclanthology.org/2026.findings-acl.866/) · [PDF](https://arxiv.org/pdf/2508.06433v4) · [Code](https://github.com/zjunlp/MemP)

Authors: Runnan Fang; Yuan Liang; Xiaobin Wang; Jialong Wu; Shuofei Qiao; Pengjun Xie; Fei Huang; Huajun Chen; Ningyu Zhang

Venue: Findings of ACL 2026

Read version: 2508.06433v4

first_arxiv_date: 2025-08-08; updated_date: 2026-04-15; formal_publication_month: 2026-07; conference_month: 2026-07

[Body](https://arxiv.org/pdf/2508.06433v4)

[Venue](https://aclanthology.org/2026.findings-acl.866/)

**Contribution**: Organizes procedural memory through Build, Retrieve, and Update, comparing raw trajectories, abstract scripts, and their combination. New execution outcomes add, delete, or revise procedures, and fixed-bank transfer examines strong-model knowledge reuse by weaker models. Dynamic task-group experiments update memory for subsequent groups.

**Mechanism**: Organizes procedural memory through Build, Retrieve, and Update, comparing raw trajectories, abstract scripts, and their combination. New execution outcomes add, delete, or revise procedures, and fixed-bank transfer examines strong-model knowledge reuse by weaker models. Dynamic task-group experiments update memory for subsequent groups.

**Tasks, settings and metrics**: TravelPlanner maps requirements/tools to plans, scored by commonsense constraints, hard constraints, and steps. ALFWorld maps textual observations to interactive actions, scored by episode success/steps. Original construction/development/test splits remain distinct; cross-model comparisons freeze the same bank and test tasks.

**Principal results**: GPT-4o Table 1 ALFWorld Test improves 42.14→77.86 while TravelPlanner hard constraints fall 12.88→9.76. In the final dynamic task group, reflection-based updating exceeds the second-best strategy by 0.7 points and reduces 14 steps; that contrast is group/strategy-specific.

**Training and search budget**: Procedural-content updating is distinct from base-model training. M(t+1)=U(M(t), E(t), τ_t), with add/delete/update followed by retrieval in subsequent task groups. Frozen-bank transfer holds test tasks and memory fixed.

**Ablations and controls**: Section 4.2 compares raw trajectories, abstract scripts, and their combination for static construction; Section 4.3 compares Vanilla/Validation/Adjustment in dynamic groups. Failure plus prior procedures supports in-place revision; online updates differ from frozen-bank cross-model reuse.

**Persistent improvement state**: M(t) retains procedural memories across groups of independent tasks; the next task group retrieves the updated bank.

**Inner loop**: Eq. 6 gives M(t+1)=U(M(t), E(t), τ_t) and Eq. 7 add/delete/update. Section 4.3 compares Vanilla/Validation/Adjustment; failed trajectories are combined with old procedures for in-place revision, followed by evaluation on later task groups.

**Cross-round feedback and outer-loop boundary**: The LLM and reflection updater may stay fixed; the evolving artifact is procedural content generated/revised from execution outcomes and reused on later tasks. Separate static construction ablations in 4.2 from the dynamic task-group experiment in 4.3.

**Feedback and evaluator**: New traces and failures combined with old procedures drive updates consumed by later task groups; static construction/frozen cross-model comparisons retain original train/dev/test boundaries.

**Evaluator access**: New traces and failures combined with old procedures drive updates consumed by later task groups; static construction/frozen cross-model comparisons retain original train/dev/test boundaries.

**Acceptance rule**: Vanilla/Validation/Adjustment settings add/delete/update procedural memories; reflection-based correction revises failure-linked procedures in place under a fixed outer updater.

**Comparison conditions and limitations**: TravelPlanner commonsense constraints, hard constraints, and steps are distinct objectives; ALFWorld Dev/Test success and steps remain separate. ALFWorld Test 42.14→77.86 coexists with TravelPlanner hard constraints 12.88→9.76. Static construction and dynamic online updating differ. The final-group 0.7-point/14-step contrast does not characterize all tasks or prove an upgraded learning algorithm.

**Implementation scope**: Author-associated implementation; procedural-memory construction, retrieval, and update entry points are separate from datasets and model services.

**Version note**: Formal identity is Findings ACL2026.866; methods/experiments are read from 2508.06433v4, without relabeling the arXiv PDF as proceedings typesetting.

The LLM and reflection updater may stay fixed; the evolving artifact is procedural content generated/revised from execution outcomes and reused on later tasks. Separate static construction ablations in 4.2 from the dynamic task-group experiment in 4.3.

