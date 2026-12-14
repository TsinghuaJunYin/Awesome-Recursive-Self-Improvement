# Learning improvement procedures:parameters,experience and validation

[Catalogue](../README.md) · [Data and protocols](dataset-protocols.md) · [Mechanism comparison](mechanism-comparison.md)

## What the improvement procedure retains

[MoH](https://proceedings.iclr.cc/paper_files/paper/2026/hash/c1e67cde895c3c91edb43569ad0df260-Abstract-Conference.html) updates the meta-optimizer used in subsequent calls. [SISL](https://proceedings.iclr.cc/paper_files/paper/2026/hash/b03289925195cbdb80970003cd1c168a-Abstract-Conference.html) retains feedback between an improvement policy,online data and skill retraining. [Agentic Proposing](https://proceedings.mlr.press/v306/jiao26f.html) uses skill-mastery state to alter subsequent proposal curricula. Reset the improver,skill bank and curriculum state separately while fixing targets,tasks and total evaluation budgets. Agentic Proposing keeps its probers frozen,updates the proposer and external mastery state,and separately trains a downstream solver on the resulting QA pairs. Record each role's learning access.

## Learned memory maintenance and retained facts

[Memory-R2](https://neurips.cc/virtual/2026/poster/152449) uses QA feedback to train shared extractor/manager parameters. Memory M survives sessions within a global trajectory;local rerollouts restart from the memory preceding an anchor. [Learning to Share](https://proceedings.mlr.press/v306/fioresi26a.html) learns an admission controller for frozen agent teams. Its bank is rebuilt for every input,while controller parameters persist across independent inputs. Freeze the learned maintenance function,empty the bank and replace previous experience separately to distinguish parameter learning,current context and retained experience. Memory-R2's8/16/32-session schedule is predefined. L2S's33 dev training tasks,181 held-out test tasks and165 GAIA validation tasks are separate units.

## Graph states,skill optimization and executable specifications

[MAGE](https://neurips.cc/virtual/2026/poster/150998) links evolving graph state to task/skill bandit feedback so a frozen backbone can use changing retrieval experience. [PACE](https://neurips.cc/virtual/2026/poster/149670) coordinates prompt and control-logic changes;[SkillOpt](https://neurips.cc/virtual/2026/poster/151264) also retains an optimizer-side meta-skill;[SpecForge](https://neurips.cc/virtual/2026/poster/148372) uses execution failures to improve reusable code specifications. Fix sampling and validation budgets and record rollback,retention and selection rules. Preserve MAGE's1.91%/2.12% call-rate discrepancy,PACE's validation-pool/seed descriptions,and SkillOpt's4:1:5/2:1:7 split discrepancy. SpecForge initially sees the full code,including later target implementations;transfer interpretation retains this exposure condition.

## Use reference confidence as an explicit optimization control

[OWPO](https://proceedings.mlr.press/v306/yang26ay.html) changes token weights using reference probabilities and advantage signs,while pi_old separately supplies importance ratios. A checkpoint selected by AIME24 performance becomes the next stage's reference and changes which token regions receive larger or smaller weights. This provides a policy-optimization control. Separate reference refresh,checkpoint-selection access and complete-stage budgets when evaluating changes in experience banks,skill programs or improver state.

## Paper-level mechanisms,protocols and resources

## Experience-Evolving Multi-Turn Tool-Use Agent with Hybrid Episodic–Procedural Memory

[Paper](https://proceedings.mlr.press/v306/li26bn.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/li26bn/li26bn.pdf) · [Code](https://github.com/LISijia-dev/H-EPM)

Authors: Sijia Li; Yuchen Huang; Zifan Liu; Zijian Li; Jingjing Fu; Lei Song; Jiang Bian; Jun Zhang; Rui Wang

Venue: ICML 2026

Read version: pmlr-v306-li26bn

formal_publication_date: 2026-09-29; formal_publication_month: 2026-09; conference_month: 2026-07

[Body](https://raw.githubusercontent.com/mlresearch/v306/main/assets/li26bn/li26bn.pdf)

[Venue](https://proceedings.mlr.press/v306/li26bn.html)

**Contribution**: H-EPM writes successful tool transitions into a directed graph. Edges retain procedural transition weights and optional episodic state summaries; multiple summaries can accumulate on one transition instead of retrieving entire trajectories.

**Mechanism**: When the agent invokes summarization, current-summary similarity selects top-2 successor tools; otherwise edge weights select them. RL rollouts randomly skip procedural suggestions with a skip rate, and newly successful trajectories update the graph online. The persistent graph and policy therefore evolve with feedback.

**Tasks, settings and metrics**: Benchmarks are τ-Bench Telecom, τ²-Bench Retail, ToolSandbox and ACEBench. The first two have separate training/test sets; approximately 1000 ToolSandbox tasks are split approximately 800/200. ACEBench uses online test interactions when no training set exists. RL uses 500 τ-bench Retail training tasks and Qwen3-4B-Instruct-2507, matching GRPO outside rollouts. Success criteria differ by benchmark despite the common task-accuracy reporting label.

**Principal results**: Qwen3-4B inference accuracy on τ²-Bench increases 0.158→0.232. For RL, standard GRPO scores 0.178 and H-EPM with pskip=1.0 scores 0.223. On τ-Bench GRPO scores 0.510 versus 0.558 with pskip=0.9; on ToolSandbox 0.503 versus 0.522 with pskip=0.8. Table 4 compares top-k=1/2/3 and supports k=2; removing states or weights degrades performance.

**Training and search budget**: Benchmarks are τ-Bench Telecom, τ²-Bench Retail, ToolSandbox and ACEBench. The first two have separate training/test sets; approximately 1000 ToolSandbox tasks are split approximately 800/200. ACEBench uses online test interactions when no training set exists. RL uses 500 τ-bench Retail training tasks and Qwen3-4B-Instruct-2507, matching GRPO outside rollouts. Success criteria differ by benchmark despite the common task-accuracy reporting label.

**Ablations and controls**: Qwen3-4B inference accuracy on τ²-Bench increases 0.158→0.232. For RL, standard GRPO scores 0.178 and H-EPM with pskip=1.0 scores 0.223. On τ-Bench GRPO scores 0.510 versus 0.558 with pskip=0.9; on ToolSandbox 0.503 versus 0.522 with pskip=0.8. Table 4 compares top-k=1/2/3 and supports k=2; removing states or weights degrades performance.

**Persistent improvement state**: Tool calls and user interaction form the inner loop. Task-success feedback changes the graph and GRPO policy across rounds. The summarizer, tool interface, outer GRPO driver and graph-update rule remain fixed while their retained graph and policy change.

**Inner loop**: When the agent invokes summarization, current-summary similarity selects top-2 successor tools; otherwise edge weights select them. RL rollouts randomly skip procedural suggestions with a skip rate, and newly successful trajectories update the graph online. The persistent graph and policy therefore evolve with feedback.

**Cross-round feedback and outer-loop boundary**: Tool calls and user interaction form the inner loop. Task-success feedback changes the graph and GRPO policy across rounds. The summarizer, tool interface, outer GRPO driver and graph-update rule remain fixed while their retained graph and policy change.

**Feedback and evaluator**: Tool calls and user interaction form the inner loop. Task-success feedback changes the graph and GRPO policy across rounds. The summarizer, tool interface, outer GRPO driver and graph-update rule remain fixed while their retained graph and policy change.

**Evaluator access**: Benchmarks are τ-Bench Telecom, τ²-Bench Retail, ToolSandbox and ACEBench. The first two have separate training/test sets; approximately 1000 ToolSandbox tasks are split approximately 800/200. ACEBench uses online test interactions when no training set exists. RL uses 500 τ-bench Retail training tasks and Qwen3-4B-Instruct-2507, matching GRPO outside rollouts. Success criteria differ by benchmark despite the common task-accuracy reporting label.

**Acceptance rule**: When the agent invokes summarization, current-summary similarity selects top-2 successor tools; otherwise edge weights select them. RL rollouts randomly skip procedural suggestions with a skip rate, and newly successful trajectories update the graph online. The persistent graph and policy therefore evolve with feedback.

**Total-cost scope**: Benchmarks are τ-Bench Telecom, τ²-Bench Retail, ToolSandbox and ACEBench. The first two have separate training/test sets; approximately 1000 ToolSandbox tasks are split approximately 800/200. ACEBench uses online test interactions when no training set exists. RL uses 500 τ-bench Retail training tasks and Qwen3-4B-Instruct-2507, matching GRPO outside rollouts. Success criteria differ by benchmark despite the common task-accuracy reporting label.

**Comparison conditions and limitations**: Online ACEBench and offline graph construction use different learning conditions; online test gains do not establish fully frozen zero-shot transfer. Table 2 says five benchmarks in its caption but displays three benchmark columns. ToolNet is an author reimplementation. The first page supplies a code entry, without establishing source completeness or environment reproducibility.

**Implementation scope**: Author entries and fixed-commit resource scope are recorded separately; execution environments and independent reproduction are unverified. An author-associated entry is established; a fixed-revision source archive is unavailable.

**Version note**: Read version pmlr-v306-li26bn. Formal metadata and body bylines are separate; no rename is inferred.

**Sections and result tables**: PDF pp. 1,3,4,5,6,7,8

Tool calls and user interaction form the inner loop. Task-success feedback changes the graph and GRPO policy across rounds. The summarizer, tool interface, outer GRPO driver and graph-update rule remain fixed while their retained graph and policy change.

## Skill-Pro: Learning Reusable Skills from Experience via Non-Parametric PPO for LLM Agents

[Paper](https://proceedings.mlr.press/v306/mi26d.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/mi26d/mi26d.pdf) · [Code](https://github.com/Miracle1207/Skill-Pro)

Authors: Qirui Mi; Zhijian Ma; Mengyue Yang; Haoxuan Li; Yisen Wang; Haifeng Zhang; Jun Wang

Venue: ICML 2026

Read version: pmlr-v306-mi26d

formal_publication_date: 2026-09-29; formal_publication_month: 2026-09; conference_month: 2026-07

[Body](https://raw.githubusercontent.com/mlresearch/v306/main/assets/mi26d/mi26d.pdf)

[Venue](https://proceedings.mlr.press/v306/mi26d.html)

**Contribution**: Skill-Pro learns a persistent natural-language skill pool. Each skill specifies activation, execution and termination; the LLM parameters and skill selector remain fixed.

**Mechanism**: Fresh trajectories under the current skills produce component-wise semantic gradients through hindsight attribution. Batch aggregation revises candidates. A PPO-style clipped gate uses historical-action likelihood ratios under new/old skills and return-to-go advantages; the best-of-N candidate is admitted only with a score>0.

**Tasks, settings and metrics**: ALFWorld and TextArena Mastermind-v0/Hard/Extreme use matched frozen backbones. TextArena skills learned with Gemma-2-9B transfer to Gemma-3-4B, Qwen3-32B and Llama-3.3-70B; ALFWorld uses Qwen3-32B. Each setting averages 50 episodes. Reuse rate, episodic return, stored/prompt tokens and retrieval ratio have distinct units.

**Principal results**: Table 1 reports 816 stored tokens, 102 tokens/skill, 273±5 additional prompt tokens/step and retrieval ratio 0.591±0.016. Table 2 reports ALFWorld Train 0.900±0.105/OOD 0.909±0.287. Mastermind return is 0.606, versus 0.482 without NP-PPO, 0.453 without the gate and 0.439 with FIFO. Table 3 gives FIFO online score=-0.0064.

**Training and search budget**: ALFWorld and TextArena Mastermind-v0/Hard/Extreme use matched frozen backbones. TextArena skills learned with Gemma-2-9B transfer to Gemma-3-4B, Qwen3-32B and Llama-3.3-70B; ALFWorld uses Qwen3-32B. Each setting averages 50 episodes. Reuse rate, episodic return, stored/prompt tokens and retrieval ratio have distinct units.

**Ablations and controls**: Table 1 reports 816 stored tokens, 102 tokens/skill, 273±5 additional prompt tokens/step and retrieval ratio 0.591±0.016. Table 2 reports ALFWorld Train 0.900±0.105/OOD 0.909±0.287. Mastermind return is 0.606, versus 0.482 without NP-PPO, 0.453 without the gate and 0.439 with FIFO. Table 3 gives FIFO online score=-0.0064.

**Persistent improvement state**: Skill versions, cumulative advantage and invocation counts persist across batches. Scores divide cumulative gain by invocation count; non-positive and duplicate skills are removed, then capacity is enforced by score. New experience→candidate→gate→pool update→later execution forms the loop under fixed selection and rewriting drivers.

**Inner loop**: Fresh trajectories under the current skills produce component-wise semantic gradients through hindsight attribution. Batch aggregation revises candidates. A PPO-style clipped gate uses historical-action likelihood ratios under new/old skills and return-to-go advantages; the best-of-N candidate is admitted only with a score>0.

**Cross-round feedback and outer-loop boundary**: Skill versions, cumulative advantage and invocation counts persist across batches. Scores divide cumulative gain by invocation count; non-positive and duplicate skills are removed, then capacity is enforced by score. New experience→candidate→gate→pool update→later execution forms the loop under fixed selection and rewriting drivers.

**Feedback and evaluator**: Skill versions, cumulative advantage and invocation counts persist across batches. Scores divide cumulative gain by invocation count; non-positive and duplicate skills are removed, then capacity is enforced by score. New experience→candidate→gate→pool update→later execution forms the loop under fixed selection and rewriting drivers.

**Evaluator access**: ALFWorld and TextArena Mastermind-v0/Hard/Extreme use matched frozen backbones. TextArena skills learned with Gemma-2-9B transfer to Gemma-3-4B, Qwen3-32B and Llama-3.3-70B; ALFWorld uses Qwen3-32B. Each setting averages 50 episodes. Reuse rate, episodic return, stored/prompt tokens and retrieval ratio have distinct units.

**Acceptance rule**: Fresh trajectories under the current skills produce component-wise semantic gradients through hindsight attribution. Batch aggregation revises candidates. A PPO-style clipped gate uses historical-action likelihood ratios under new/old skills and return-to-go advantages; the best-of-N candidate is admitted only with a score>0.

**Total-cost scope**: ALFWorld and TextArena Mastermind-v0/Hard/Extreme use matched frozen backbones. TextArena skills learned with Gemma-2-9B transfer to Gemma-3-4B, Qwen3-32B and Llama-3.3-70B; ALFWorld uses Qwen3-32B. Each setting averages 50 episodes. Reuse rate, episodic return, stored/prompt tokens and retrieval ratio have distinct units.

**Comparison conditions and limitations**: The PPO-style gate is a historical-sample surrogate; a positive score does not guarantee monotonic improvement on a new distribution. The fixed semantic updater and retrieval design remain explicit. The prose gives FIFO score-0.0018 while Table 3 gives-0.0064. Extreme return 0.333 is below G-Memory 0.356, so the method does not win every column.

**Implementation scope**: Author entries and fixed-commit resource scope are recorded separately; execution environments and independent reproduction are unverified. An author-associated entry is established; a fixed-revision source archive is unavailable.

**Version note**: Read version pmlr-v306-mi26d. Formal metadata and body bylines are separate; no rename is inferred.

**Sections and result tables**: PDF pp. 1,3,4,5,6,7,8

Skill versions, cumulative advantage and invocation counts persist across batches. Scores divide cumulative gain by invocation count; non-positive and duplicate skills are removed, then capacity is enforced by score. New experience→candidate→gate→pool update→later execution forms the loop under fixed selection and rewriting drivers.

## Anchored Self-Play for Code Repair

[Paper](https://proceedings.mlr.press/v306/choi26f.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/choi26f/choi26f.pdf) · [Code](https://github.com/cchoi1/anchored_self_play)

Authors: Caroline Choi; Zeyneb Kaya; Shirley Wu; Tengyu Ma; Tatsunori Hashimoto; Ludwig Schmidt

Venue: ICML 2026

Read version: pmlr-v306-choi26f

formal_publication_date: 2026-09-29; formal_publication_month: 2026-09; conference_month: 2026-07

[Body](https://raw.githubusercontent.com/mlresearch/v306/main/assets/choi26f/choi26f.pdf)

[Venue](https://proceedings.mlr.press/v306/choi26f.html)

**Contribution**: Anchored Self-Play jointly trains a bug generator and fixer with shared parameters. The current fixer success rate drives subsequent bug difficulty, while anchoring constrains synthetic bug distribution drift.

**Mechanism**: Each task samples G=4 bugs and K=4 repairs per bug, verified by unit tests. The generator is rewarded for executable moderately difficult bugs; the fixer for passing all tests. Reference bugs mix into fixer training, with no generator update on mixed episodes. A running-baseline-centered voyage-code-3 kNN similarity over edit diffs shapes generator reward.

**Tasks, settings and metrics**: BigCodeBench uses 900 training tasks, 81 validation tasks and 127 test tasks with disjoint tasks. Four bug-source test splits share the same underlying tasks/tests and differ in buggy programs. The reference pool contains 900 bugs equally divided across four sources. Two annotators are a CS graduate student and undergraduate; human bugs use 1–4 localized edits. Testing uses one greedy repair at temperature 0.0, receiving task/bug/tests and outputting a full corrected program.

**Principal results**: Section 6 reports+7.0pp/+24% relative overall versus self-play and+8.2pp/+29% versus fixer-only; Qwen-7B bugs improve+12.6pp/+145%, GPT-OSS-20B+8.7pp/+69%, human-edited+5.5pp/+17.5% and human+1.3pp/+2.0%.

**Training and search budget**: BigCodeBench uses 900 training tasks, 81 validation tasks and 127 test tasks with disjoint tasks. Four bug-source test splits share the same underlying tasks/tests and differ in buggy programs. The reference pool contains 900 bugs equally divided across four sources. Two annotators are a CS graduate student and undergraduate; human bugs use 1–4 localized edits. Testing uses one greedy repair at temperature 0.0, receiving task/bug/tests and outputting a full corrected program.

**Ablations and controls**: Section 6 reports+7.0pp/+24% relative overall versus self-play and+8.2pp/+29% versus fixer-only; Qwen-7B bugs improve+12.6pp/+145%, GPT-OSS-20B+8.7pp/+69%, human-edited+5.5pp/+17.5% and human+1.3pp/+2.0%.

**Persistent improvement state**: Shared policy parameters persist across updates and jointly change future problems and repairs. The reference pool, unit tests, similarity model and GRPO driver remain fixed. This is policy/curriculum co-evolution with finite reference grounding.

**Inner loop**: Each task samples G=4 bugs and K=4 repairs per bug, verified by unit tests. The generator is rewarded for executable moderately difficult bugs; the fixer for passing all tests. Reference bugs mix into fixer training, with no generator update on mixed episodes. A running-baseline-centered voyage-code-3 kNN similarity over edit diffs shapes generator reward.

**Cross-round feedback and outer-loop boundary**: Shared policy parameters persist across updates and jointly change future problems and repairs. The reference pool, unit tests, similarity model and GRPO driver remain fixed. This is policy/curriculum co-evolution with finite reference grounding.

**Feedback and evaluator**: Shared policy parameters persist across updates and jointly change future problems and repairs. The reference pool, unit tests, similarity model and GRPO driver remain fixed. This is policy/curriculum co-evolution with finite reference grounding.

**Evaluator access**: BigCodeBench uses 900 training tasks, 81 validation tasks and 127 test tasks with disjoint tasks. Four bug-source test splits share the same underlying tasks/tests and differ in buggy programs. The reference pool contains 900 bugs equally divided across four sources. Two annotators are a CS graduate student and undergraduate; human bugs use 1–4 localized edits. Testing uses one greedy repair at temperature 0.0, receiving task/bug/tests and outputting a full corrected program.

**Acceptance rule**: Each task samples G=4 bugs and K=4 repairs per bug, verified by unit tests. The generator is rewarded for executable moderately difficult bugs; the fixer for passing all tests. Reference bugs mix into fixer training, with no generator update on mixed episodes. A running-baseline-centered voyage-code-3 kNN similarity over edit diffs shapes generator reward.

**Total-cost scope**: BigCodeBench uses 900 training tasks, 81 validation tasks and 127 test tasks with disjoint tasks. Four bug-source test splits share the same underlying tasks/tests and differ in buggy programs. The reference pool contains 900 bugs equally divided across four sources. Two annotators are a CS graduate student and undergraduate; human bugs use 1–4 localized edits. Testing uses one greedy repair at temperature 0.0, receiving task/bug/tests and outputting a full corrected program.

**Comparison conditions and limitations**: The abstract states+7.2pp/+25%, while Section 6 states+7.0pp/+24%; preserve both with their locations. Reference bugs require human/LM data and test feedback is available. Task-disjoint reference/evaluation conditions are retained; no independent reproduction is claimed. The PDF byline Zeyneb Kaya and primary-cache Zeyneb N. Kaya are stored separately.

**Implementation scope**: Author entries and fixed-commit resource scope are recorded separately; execution environments and independent reproduction are unverified. An author-associated entry is established; a fixed-revision source archive is unavailable.

**Version note**: Read version pmlr-v306-choi26f. Formal metadata and body bylines are separate; no rename is inferred.

**Sections and result tables**: PDF pp. 1,3,4,5,6

Shared policy parameters persist across updates and jointly change future problems and repairs. The reference pool, unit tests, similarity model and GRPO driver remain fixed. This is policy/curriculum co-evolution with finite reference grounding.

## OCNR: Stabilizing Self-Play by Mitigating Iteration-Collapse With One-Class Novelty Rewards

[Paper](https://proceedings.mlr.press/v306/lee26ay.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/lee26ay/lee26ay.pdf)

Authors: Seungyoo Lee; Giung Nam; Hyungi Lee; Juho Lee

Venue: ICML 2026

Read version: pmlr-v306-lee26ay

formal_publication_date: 2026-09-29; formal_publication_month: 2026-09; conference_month: 2026-07

[Body](https://raw.githubusercontent.com/mlresearch/v306/main/assets/lee26ay/lee26ay.pdf)

[Venue](https://proceedings.mlr.press/v306/lee26ay.html)

**Contribution**: OCNR maintains a Seen Detector prototype in the solver representation space as cross-iteration memory of exploited training support, rewarding question generation with 1-SEEN to reduce iteration collapse.

**Mechanism**: SEEN=exp(-||h(q)-ws||²/τ) uses localized distance instead of a sigmoid half-space. The first iteration warm-starts without OCNR. Later filtered candidates split equally into seen/unseen; only seen updates the solver. Updated solver representations train the prototype with BCE and cross-iteration EMA, then base reward+λnov OCNR updates the questioner.

**Tasks, settings and metrics**: The main setting uses Qwen3-4B on seven mathematical benchmarks: AMC, Minerva, MATH, GSM8K, Olympiad, AIME25 and AIME24. R-Zero pseudo-reference and Absolute Zero verifiable-reference protocols remain separate. The per-iteration 1:1 detector split is distinct from final benchmark tests.

**Principal results**: In Table 1 R-Zero peaks at 49.07 in iteration 3 then falls to 45.27 in iteration 5. OCNR initially scores 44.43/46.32 below baseline 46.50/48.10 in iterations 1/2, then reaches 49.63→50.90→52.22. Its iteration 5 AIME25/AIME24 scores are 14.48/15.42.

**Training and search budget**: The main setting uses Qwen3-4B on seven mathematical benchmarks: AMC, Minerva, MATH, GSM8K, Olympiad, AIME25 and AIME24. R-Zero pseudo-reference and Absolute Zero verifiable-reference protocols remain separate. The per-iteration 1:1 detector split is distinct from final benchmark tests.

**Ablations and controls**: In Table 1 R-Zero peaks at 49.07 in iteration 3 then falls to 45.27 in iteration 5. OCNR initially scores 44.43/46.32 below baseline 46.50/48.10 in iterations 1/2, then reaches 49.63→50.90→52.22. Its iteration 5 AIME25/AIME24 scores are 14.48/15.42.

**Persistent improvement state**: Solver/questioner parameters and the EMA prototype persist across iterations. Clean unseen samples calibrate the detector without solver updates, and splitting does not use the detector, avoiding circular definitions. Fixed R-Zero/Absolute Zero reward and training rules drive feedback-dependent curricula and solver policies.

**Inner loop**: SEEN=exp(-||h(q)-ws||²/τ) uses localized distance instead of a sigmoid half-space. The first iteration warm-starts without OCNR. Later filtered candidates split equally into seen/unseen; only seen updates the solver. Updated solver representations train the prototype with BCE and cross-iteration EMA, then base reward+λnov OCNR updates the questioner.

**Cross-round feedback and outer-loop boundary**: Solver/questioner parameters and the EMA prototype persist across iterations. Clean unseen samples calibrate the detector without solver updates, and splitting does not use the detector, avoiding circular definitions. Fixed R-Zero/Absolute Zero reward and training rules drive feedback-dependent curricula and solver policies.

**Feedback and evaluator**: Solver/questioner parameters and the EMA prototype persist across iterations. Clean unseen samples calibrate the detector without solver updates, and splitting does not use the detector, avoiding circular definitions. Fixed R-Zero/Absolute Zero reward and training rules drive feedback-dependent curricula and solver policies.

**Evaluator access**: The main setting uses Qwen3-4B on seven mathematical benchmarks: AMC, Minerva, MATH, GSM8K, Olympiad, AIME25 and AIME24. R-Zero pseudo-reference and Absolute Zero verifiable-reference protocols remain separate. The per-iteration 1:1 detector split is distinct from final benchmark tests.

**Acceptance rule**: SEEN=exp(-||h(q)-ws||²/τ) uses localized distance instead of a sigmoid half-space. The first iteration warm-starts without OCNR. Later filtered candidates split equally into seen/unseen; only seen updates the solver. Updated solver representations train the prototype with BCE and cross-iteration EMA, then base reward+λnov OCNR updates the questioner.

**Total-cost scope**: The main setting uses Qwen3-4B on seven mathematical benchmarks: AMC, Minerva, MATH, GSM8K, Olympiad, AIME25 and AIME24. R-Zero pseudo-reference and Absolute Zero verifiable-reference protocols remain separate. The per-iteration 1:1 detector split is distinct from final benchmark tests.

**Comparison conditions and limitations**: Embedding-distance novelty is a proxy for previously exploited support, not verified semantic novelty or label correctness. Early lower performance and pseudo-label noise remain conditions. Complete appendix hyperparameters and execution environments remain unknown.

**Implementation scope**: The author Code entry is unknown.

**Version note**: Read version pmlr-v306-lee26ay. Formal metadata and body bylines are separate; no rename is inferred.

**Sections and result tables**: PDF pp. 1,3,4,5,6

Solver/questioner parameters and the EMA prototype persist across iterations. Clean unseen samples calibrate the detector without solver updates, and splitting does not use the detector, avoiding circular definitions. Fixed R-Zero/Absolute Zero reward and training rules drive feedback-dependent curricula and solver policies.

## Textual Stochastic Gradient Descent: Discrete Optimization of External Memory for Reasoning Language Agents

[Paper](https://proceedings.mlr.press/v306/li26bo.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/li26bo/li26bo.pdf) · [Code](https://github.com/superlj666/TSGD)

Authors: Jian Li; Hua Huang

Venue: ICML 2026

Read version: pmlr-v306-li26bo

formal_publication_date: 2026-09-29; formal_publication_month: 2026-09; conference_month: 2026-07

[Body](https://raw.githubusercontent.com/mlresearch/v306/main/assets/li26bo/li26bo.pdf)

[Venue](https://proceedings.mlr.press/v306/li26bo.html)

**Contribution**: TSGD treats a capacity-bounded condition–strategy experience libraryΦ as a learnable external variable for a frozen LLM. Failures trigger ADD/EDIT/DELETE textual gradients; subsequent problems retrieve the revised rules.

**Mechanism**: Local verification must repair the current failure. Global verification requires Score(Φ′)-Score(Φ)>-ε on approximately 5–10 semantically relevant validation problems. Clustering, merging and global pruning approximately every 50 samples enforce |Φ|≤B. Read/write locks protect asynchronous library updates.

**Tasks, settings and metrics**: Library construction uses 2097 MATH training samples, 60% of the original split. MATH Level 5 is in-distribution and AIME2024/2025 out-of-distribution. The main table reports Mean@32; Precalculus ablations use Pass@1/2/4/8. Retrieval uses k≤16. A 20-sample cost example uses approximately 120–124 optimization calls excluding seeding, or 162 calls including seeding/regularization.

**Principal results**: Grok-4.1 MATH Level 5 accuracy increases 49.30→68.0, or+18.70pp; AIME24 increases 41.46→55.0 and AIME25 31.77→45.0. Table 2 gives 27 rules, Pass@1=58.33/Pass@8=97.22 for the full system, versus 533 rules/Pass@1=55.67 for initialization. Verification-only has 204 rules and higher Pass@8=98.08. McNemar tests use n=1018, p<10^-4.

**Training and search budget**: Library construction uses 2097 MATH training samples, 60% of the original split. MATH Level 5 is in-distribution and AIME2024/2025 out-of-distribution. The main table reports Mean@32; Precalculus ablations use Pass@1/2/4/8. Retrieval uses k≤16. A 20-sample cost example uses approximately 120–124 optimization calls excluding seeding, or 162 calls including seeding/regularization.

**Ablations and controls**: Grok-4.1 MATH Level 5 accuracy increases 49.30→68.0, or+18.70pp; AIME24 increases 41.46→55.0 and AIME25 31.77→45.0. Table 2 gives 27 rules, Pass@1=58.33/Pass@8=97.22 for the full system, versus 533 rules/Pass@1=55.67 for initialization. Verification-only has 204 rules and higher Pass@8=98.08. McNemar tests use n=1018, p<10^-4.

**Persistent improvement state**: The library persists across samples and changes through success/failure feedback. The solver, retriever, rewriting/verification drivers and labeled training/validation sets remain fixed. The text defines six agents while Figure 2 says five; the validator is separately specified in the text.

**Inner loop**: Local verification must repair the current failure. Global verification requires Score(Φ′)-Score(Φ)>-ε on approximately 5–10 semantically relevant validation problems. Clustering, merging and global pruning approximately every 50 samples enforce |Φ|≤B. Read/write locks protect asynchronous library updates.

**Cross-round feedback and outer-loop boundary**: The library persists across samples and changes through success/failure feedback. The solver, retriever, rewriting/verification drivers and labeled training/validation sets remain fixed. The text defines six agents while Figure 2 says five; the validator is separately specified in the text.

**Feedback and evaluator**: The library persists across samples and changes through success/failure feedback. The solver, retriever, rewriting/verification drivers and labeled training/validation sets remain fixed. The text defines six agents while Figure 2 says five; the validator is separately specified in the text.

**Evaluator access**: Library construction uses 2097 MATH training samples, 60% of the original split. MATH Level 5 is in-distribution and AIME2024/2025 out-of-distribution. The main table reports Mean@32; Precalculus ablations use Pass@1/2/4/8. Retrieval uses k≤16. A 20-sample cost example uses approximately 120–124 optimization calls excluding seeding, or 162 calls including seeding/regularization.

**Acceptance rule**: Local verification must repair the current failure. Global verification requires Score(Φ′)-Score(Φ)>-ε on approximately 5–10 semantically relevant validation problems. Clustering, merging and global pruning approximately every 50 samples enforce |Φ|≤B. Read/write locks protect asynchronous library updates.

**Total-cost scope**: Library construction uses 2097 MATH training samples, 60% of the original split. MATH Level 5 is in-distribution and AIME2024/2025 out-of-distribution. The main table reports Mean@32; Precalculus ablations use Pass@1/2/4/8. Retrieval uses k≤16. A 20-sample cost example uses approximately 120–124 optimization calls excluding seeding, or 162 calls including seeding/regularization.

**Comparison conditions and limitations**: Toleranceε permits small validation regressions; 5–10 sampled problems cannot guarantee population-wide preservation. The monotonic theorem assumes expected gain≥γ>0 per accepted update, beyond an empirical gate guarantee. The B log|V*| bound requires a finite effective string space; without a length limit it is not directly numerical. O(K logK) applies only under idealized atomic-skill assumptions.

**Implementation scope**: Author entries and fixed-commit resource scope are recorded separately; execution environments and independent reproduction are unverified. An author-associated entry is established; a fixed-revision source archive is unavailable.

**Version note**: Read version pmlr-v306-li26bo. Formal metadata and body bylines are separate; no rename is inferred.

**Sections and result tables**: PDF pp. 1,3,4,5,6,7

The library persists across samples and changes through success/failure feedback. The solver, retriever, rewriting/verification drivers and labeled training/validation sets remain fixed. The text defines six agents while Figure 2 says five; the validator is separately specified in the text.

## Lifting Traces to Logic: Programmatic Skill Induction with Neuro-Symbolic Learning for Long-Horizon Agentic Tasks

[Paper](https://proceedings.mlr.press/v306/shao26i.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/shao26i/shao26i.pdf) · [Code](https://sh-jj.github.io/NSI)

Authors: Jie-Jing Shao; Haiyan Yin; Yueming Lyu; Xingrui Yu; Lan-Zhe Guo; Ivor W. Tsang; James T. Kwok; Yu-Feng Li

Venue: ICML 2026

Read version: pmlr-v306-shao26i

formal_publication_date: 2026-09-29; formal_publication_month: 2026-09; conference_month: 2026-07

[Body](https://raw.githubusercontent.com/mlresearch/v306/main/assets/shao26i/shao26i.pdf)

[Venue](https://proceedings.mlr.press/v306/shao26i.html)

**Contribution**: NSI lifts trajectories into persistent neuro-symbolic skill graphs. An LLM grounds observations into predicates; a symbolic interpreter executes variable binding, branching, loops and action nodes. The library supports online repair.

**Mechanism**: Offline induction first revises per-trace consistency, then greedily merges traces, accepting candidates that expand empirical feasibility while retaining existing consistency. Online failure nodes return logical diagnoses. A reflective planner executes a recovery trajectory; success grafts a tentative branch that becomes permanent after repeated successful encounters, while failed recovery restricts docstring feasibility conditions.

**Tasks, settings and metrics**: Experiments use GPT-4o, temperature 0 and mean ± std over 3 runs for skill methods. ALFWorld has 134 test instances and 2 demonstrations for each of six task types. WebShop induction uses 1 successful purchase trajectory. TextCraft uses 3 depth 1 demonstrations and 200 depth 2–4 recursive test tasks. Metrics separate success rate and WebShop reward score.

**Principal results**: Full NSI scores ALFWorld 98.0±1.2%, WebShop score 76.5±1.2%/success 44.5±1.5%, and TextCraft 95.2±0.8%. Without online honing the corresponding values are 93.5±1.9, 58.8±1.8/30.5±1.5 and 78.5±2.5. Approximately 7.4 atomic steps per skill compress high-level planning, without guaranteeing fewer total task steps.

**Training and search budget**: Experiments use GPT-4o, temperature 0 and mean ± std over 3 runs for skill methods. ALFWorld has 134 test instances and 2 demonstrations for each of six task types. WebShop induction uses 1 successful purchase trajectory. TextCraft uses 3 depth 1 demonstrations and 200 depth 2–4 recursive test tasks. Metrics separate success rate and WebShop reward score.

**Ablations and controls**: Full NSI scores ALFWorld 98.0±1.2%, WebShop score 76.5±1.2%/success 44.5±1.5%, and TextCraft 95.2±0.8%. Without online honing the corresponding values are 93.5±1.9, 58.8±1.8/30.5±1.5 and 78.5±2.5. Approximately 7.4 atomic steps per skill compress high-level planning, without guaranteeing fewer total task steps.

**Persistent improvement state**: Skill graphs and feasibility descriptions persist into later encounters; within-task state tracking is not the only change. The LLM, predicate vocabulary/grammar, planner, consolidation operators and interpreter remain fixed while feedback improves executable skills.

**Inner loop**: Offline induction first revises per-trace consistency, then greedily merges traces, accepting candidates that expand empirical feasibility while retaining existing consistency. Online failure nodes return logical diagnoses. A reflective planner executes a recovery trajectory; success grafts a tentative branch that becomes permanent after repeated successful encounters, while failed recovery restricts docstring feasibility conditions.

**Cross-round feedback and outer-loop boundary**: Skill graphs and feasibility descriptions persist into later encounters; within-task state tracking is not the only change. The LLM, predicate vocabulary/grammar, planner, consolidation operators and interpreter remain fixed while feedback improves executable skills.

**Feedback and evaluator**: Skill graphs and feasibility descriptions persist into later encounters; within-task state tracking is not the only change. The LLM, predicate vocabulary/grammar, planner, consolidation operators and interpreter remain fixed while feedback improves executable skills.

**Evaluator access**: Experiments use GPT-4o, temperature 0 and mean ± std over 3 runs for skill methods. ALFWorld has 134 test instances and 2 demonstrations for each of six task types. WebShop induction uses 1 successful purchase trajectory. TextCraft uses 3 depth 1 demonstrations and 200 depth 2–4 recursive test tasks. Metrics separate success rate and WebShop reward score.

**Acceptance rule**: Offline induction first revises per-trace consistency, then greedily merges traces, accepting candidates that expand empirical feasibility while retaining existing consistency. Online failure nodes return logical diagnoses. A reflective planner executes a recovery trajectory; success grafts a tentative branch that becomes permanent after repeated successful encounters, while failed recovery restricts docstring feasibility conditions.

**Independent replication unit**: Skill methods use 3 runs and report mean ± std.

**Total-cost scope**: Experiments use GPT-4o, temperature 0 and mean ± std over 3 runs for skill methods. ALFWorld has 134 test instances and 2 demonstrations for each of six task types. WebShop induction uses 1 successful purchase trajectory. TextCraft uses 3 depth 1 demonstrations and 200 depth 2–4 recursive test tasks. Metrics separate success rate and WebShop reward score.

**Comparison conditions and limitations**: Consistency on historical traces is not formal verification over unseen states. The required number of confirmations before branch permanence remains unknown. Hand-crafted predicate interfaces and perception errors remain limitations. Actual bylines Ivor W. Tsang/James T. Kwok are kept separate from abbreviated cache variants.

**Implementation scope**: Author entries and fixed-commit resource scope are recorded separately; execution environments and independent reproduction are unverified. An author-associated entry is established; a fixed-revision source archive is unavailable.

**Version note**: Read version pmlr-v306-shao26i. Formal metadata and body bylines are separate; no rename is inferred.

**Sections and result tables**: PDF pp. 1,3,4,5,6,7,8,9

Skill graphs and feasibility descriptions persist into later encounters; within-task state tracking is not the only change. The LLM, predicate vocabulary/grammar, planner, consolidation operators and interpreter remain fixed while feedback improves executable skills.

## Just-In-Time Reinforcement Learning: Continual Learning in LLM Agents Without Gradient Updates

[Paper](https://proceedings.mlr.press/v306/li26cv.html) · [PDF](https://arxiv.org/pdf/2601.18510v4) · [Code](https://github.com/liushiliushi/JitRL)

Authors: Yibo Li; Zijie Lin; Ailin Deng; Xuan Zhang; Yufei He; Shuo Ji; Tri Cao; Bryan Hooi

Venue: ICML 2026

Read version: 2601.18510v4

first_arxiv_date: 2026-01-26T14:16:51Z; updated_date: 2026-09-27; first_public_date: 2026-01-26T14:16:51Z; formal_publication_date: 2026-09-29; formal_publication_month: 2026-09; conference_month: 2026-07

[Body](https://arxiv.org/pdf/2601.18510v4)

[Venue](https://proceedings.mlr.press/v306/li26cv.html)

**Contribution**: JitRL stores abstract state/action/discounted-return triplets from completed trajectories, estimates neighbor-based values and advantages, and adjusts frozen-model candidate logits with z′=z+βÂ.

**Mechanism**: After each episode an LLM evaluator produces step-wise rewards and discounted returns, which are written to persistent memory. Current candidates and historical actions support later choices. Token-index log-probability and verbalized-confidence interfaces remain distinct.

**Tasks, settings and metrics**: WebArena repeats each task L=5 times: Avg averages all attempts, Final uses only the fifth. Jericho includes Library/Zork1/Zork3. Other protocols specify 50 episodes, 165 WebArenaLite control tasks and 3 candidates/k10. Main training-free comparisons use Gemini-2.5-flash, while WebRL uses Llama3.1-70B; matched-backbone controls remain essential. WebArena repeats each task five times and reports both the average, 46.98, and the fifth-attempt final score, 51.35. Jericho evaluates three games over 50 episodes with raw game returns. An offline protocol uses 165 WebArenaLite questions with a shared backbone, while another control shares Qwen-32B for Jericho. Default candidate count is three and retrieval depth is ten. Repeated attempts, cross-task memory and offline held-out testing remain separate protocols.

**Principal results**: Reported results include WebArena Avg 46.98/Final 51.35; matched-Llama offline evaluation without test adaptation scores 40.88 < WebRL 46.06. Exact optimality concerns only the fixed-candidate, estimated-advantage KL objective.

**Training and search budget**: WebArena repeats each task L=5 times: Avg averages all attempts, Final uses only the fifth. Jericho includes Library/Zork1/Zork3. Other protocols specify 50 episodes, 165 WebArenaLite control tasks and 3 candidates/k10. Main training-free comparisons use Gemini-2.5-flash, while WebRL uses Llama3.1-70B; matched-backbone controls remain essential.

**Ablations and controls**: Reported results include WebArena Avg 46.98/Final 51.35; matched-Llama offline evaluation without test adaptation scores 40.88 < WebRL 46.06. Exact optimality concerns only the fixed-candidate, estimated-advantage KL objective.

**Persistent improvement state**: Memory persists across episodes and changes later behavior; state abstraction, reward evaluator and policy-improvement formula remain fixed. Repeated same-task attempts, cross-task transfer and frozen offline-bank tests are different protocols.

**Inner loop**: After each episode an LLM evaluator produces step-wise rewards and discounted returns, which are written to persistent memory. Current candidates and historical actions support later choices. Token-index log-probability and verbalized-confidence interfaces remain distinct.

**Cross-round feedback and outer-loop boundary**: Memory persists across episodes and changes later behavior; state abstraction, reward evaluator and policy-improvement formula remain fixed. Repeated same-task attempts, cross-task transfer and frozen offline-bank tests are different protocols.

**Feedback and evaluator**: Memory persists across episodes and changes later behavior; state abstraction, reward evaluator and policy-improvement formula remain fixed. Repeated same-task attempts, cross-task transfer and frozen offline-bank tests are different protocols.

**Evaluator access**: WebArena repeats each task L=5 times: Avg averages all attempts, Final uses only the fifth. Jericho includes Library/Zork1/Zork3. Other protocols specify 50 episodes, 165 WebArenaLite control tasks and 3 candidates/k10. Main training-free comparisons use Gemini-2.5-flash, while WebRL uses Llama3.1-70B; matched-backbone controls remain essential.

**Acceptance rule**: After each episode an LLM evaluator produces step-wise rewards and discounted returns, which are written to persistent memory. Current candidates and historical actions support later choices. Token-index log-probability and verbalized-confidence interfaces remain distinct.

**Total-cost scope**: WebArena repeats each task L=5 times: Avg averages all attempts, Final uses only the fifth. Jericho includes Library/Zork1/Zork3. Other protocols specify 50 episodes, 165 WebArenaLite control tasks and 3 candidates/k10. Main training-free comparisons use Gemini-2.5-flash, while WebRL uses Llama3.1-70B; matched-backbone controls remain essential.

**Comparison conditions and limitations**: Consistency assumes coverage, zero-mean noise, k growing with k/N→0 and slow policy drift. Fixed k10 and LLM rewards do not ensure these conditions. GPU training estimates and API costs stay separate. The closed-form result solves a KL-regularized objective over a fixed candidate set and supplied advantage estimates. Its consistency analysis assumes zero-mean noise, increasing k with k/N tending to zero, action coverage and slowly changing policy. These conditions specify what the mathematical statement establishes. In the same-Llama offline setting without test adaptation, the reported score is 40.88 versus WebRL 46.06.

Candidate generation, memory lookup and confidence estimation supply separate sources of computation. GPU-training estimates and deployment API use also have different units. JitRL provides a concrete bridge from episodic returns to next-action probabilities, with useful controls for candidate quality, neighborhood quality and the timescale over which observed outcomes remain relevant.

**Implementation scope**: Author entries and fixed-commit resource scope are recorded separately; execution environments and independent reproduction are unverified.

**Version note**: Read version 2601.18510v4. Formal metadata and body bylines are separate; no rename is inferred.

**Sections and result tables**: PDF pp. 1,3,4,5

Memory persists across episodes and changes later behavior; state abstraction, reward evaluator and policy-improvement formula remain fixed. Repeated same-task attempts, cross-task transfer and frozen offline-bank tests are different protocols.

## GenEvolve: Self-Evolving Image Generation Agents via Tool-Orchestrated Visual Experience Distillation

[Paper](https://neurips.cc/virtual/2026/poster/155907) · [PDF](https://arxiv.org/pdf/2605.21605v2) · [Code](https://github.com/MeiGen-AI/GenEvolve)

Authors: Sixiang Chen; Zhaohu Xing; Tian Ye; Xinyu Geng; Yunlong Lin; Jianyu Lai; Xuanhua He; Fuxiang Zhai; Jialin Gao; Lei Zhu

Venue: NeurIPS 2026

Read version: 2605.21605v2

first_arxiv_date: 2026-05-20; updated_date: 2026-05-22; first_public_date: 2026-05-20; conference_month: 2026-12

[Body](https://arxiv.org/pdf/2605.21605v2)

[Venue](https://neurips.cc/virtual/2026/poster/155907)

**Contribution**: GenEvolve produces ordered-reference/instruction programs through tool trajectories. Image/text rewards and diagnostics convert best/worst trajectory differences into five-slot experience for a training-only privileged teacher guiding the student.

**Mechanism**: The buffer retrieves an entire source-prompt-embedding-matched bundle of search/knowledge/reference/prompt/failure lessons. Dynamic experience is training-only; deployed agents retain static skill tools. The teacher rescores the same student tokens under experience-enriched context rather than generating another trajectory, and stop-gradient distillation accompanies GRPO.

**Tasks, settings and metrics**: The protocol uses Qwen3-VL-8B, approximately 20K filtered trajectories/3200 generated-GT cases and 6 trajectories per prompt, with separate SFT/evolution/held-out splits. Truncated-importance k3 and the top 10% most-disagreeing tokens are practical optimization conditions.

**Principal results**: KScore with Qwen-Image-Edit-2511 increases 0.3493→0.3663 and visual correctness 0.1050→0.1338; NanoBananaPro transfer increases 0.5481→0.5739. The text dimension regresses from SFT 0.4934 to full 0.4907, so not every metric improves. WISE is 0.82; GRPO without experience scores 0.3548.

**Training and search budget**: The protocol uses Qwen3-VL-8B, approximately 20K filtered trajectories/3200 generated-GT cases and 6 trajectories per prompt, with separate SFT/evolution/held-out splits. Truncated-importance k3 and the top 10% most-disagreeing tokens are practical optimization conditions.

**Ablations and controls**: KScore with Qwen-Image-Edit-2511 increases 0.3493→0.3663 and visual correctness 0.1050→0.1338; NanoBananaPro transfer increases 0.5481→0.5739. The text dimension regresses from SFT 0.4934 to full 0.4907, so not every metric improves.

**Persistent improvement state**: The experience buffer and student parameters persist across training batches, changing future trajectories and experience. Teacher and student are different context views of shared parameters; outer GRPO, judges, tools and image generator remain fixed. The loop does not require deployment-time memory writes.

**Inner loop**: The buffer retrieves an entire source-prompt-embedding-matched bundle of search/knowledge/reference/prompt/failure lessons. Dynamic experience is training-only; deployed agents retain static skill tools. The teacher rescores the same student tokens under experience-enriched context rather than generating another trajectory, and stop-gradient distillation accompanies GRPO.

**Cross-round feedback and outer-loop boundary**: The experience buffer and student parameters persist across training batches, changing future trajectories and experience. Teacher and student are different context views of shared parameters; outer GRPO, judges, tools and image generator remain fixed. The loop does not require deployment-time memory writes.

**Feedback and evaluator**: The experience buffer and student parameters persist across training batches, changing future trajectories and experience. Teacher and student are different context views of shared parameters; outer GRPO, judges, tools and image generator remain fixed. The loop does not require deployment-time memory writes.

**Evaluator access**: The protocol uses Qwen3-VL-8B, approximately 20K filtered trajectories/3200 generated-GT cases and 6 trajectories per prompt, with separate SFT/evolution/held-out splits. Truncated-importance k3 and the top 10% most-disagreeing tokens are practical optimization conditions.

**Acceptance rule**: The buffer retrieves an entire source-prompt-embedding-matched bundle of search/knowledge/reference/prompt/failure lessons. Dynamic experience is training-only; deployed agents retain static skill tools. The teacher rescores the same student tokens under experience-enriched context rather than generating another trajectory, and stop-gradient distillation accompanies GRPO.

**Total-cost scope**: The protocol uses Qwen3-VL-8B, approximately 20K filtered trajectories/3200 generated-GT cases and 6 trajectories per prompt, with separate SFT/evolution/held-out splits. Truncated-importance k3 and the top 10% most-disagreeing tokens are practical optimization conditions.

**Comparison conditions and limitations**: Generated-GT filtering and source-prompt-neighbor retrieval may reflectjudge/template similarity bias; top 10% selection is not full-token exact KL. The actual read body is arXiv 2605.21605v2; formal NeurIPS acceptance and read-version date remain separate.

**Implementation scope**: The verified fixed revision supplies selected inference/runtime files only; SDL/GRPO training implementation is unarchived or unverified.

**Version note**: Read version 2605.21605v2. Formal metadata and body bylines are separate; no rename is inferred.

**Sections and result tables**: PDF pp. 1,6,7,8

The experience buffer and student parameters persist across training batches, changing future trajectories and experience. Teacher and student are different context views of shared parameters; outer GRPO, judges, tools and image generator remain fixed. The loop does not require deployment-time memory writes.

## ExpWeaver: LLM Agents Learn from Experience via Latent RAG

[Paper](https://proceedings.mlr.press/v306/feng26i.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/feng26i/feng26i.pdf) · [Code](https://github.com/ulab-uiuc/ExpWeaver)

Authors: Tao Feng; Tianyang Luo; Jingjun Xu; Zhigang Hua; Yan Xie; Shuang Yang; Ge Liu; Jiaxuan You

Venue: ICML 2026

Read version: pmlr-v306-feng26i

first_public_date: 2026-05-31T06:11:07Z; formal_publication_date: 2026-09-29; formal_publication_month: 2026-09; conference_month: 2026-07

[Body](https://raw.githubusercontent.com/mlresearch/v306/main/assets/feng26i/feng26i.pdf)

[Venue](https://proceedings.mlr.press/v306/feng26i.html)

**Contribution**: ExpWeaver encodes success/failure summaries using the same LLM final-token hidden state, retrieves Top-K experiences at each decoding step, gates them into hidden states, and jointly trains policy/experience modules with GRPO. ExpWeaver encodes experience summaries as final-layer LLM vectors, retrieves at each decoding step and fuses the selected set through aggregation and gated residuals for generation and ranking.

**Mechanism**: Algorithm 1 starts from an empty bank, summarizes current G reward-scored outputs and appends them for later iterations. Same-model embeddings naturally favor recent parameter versions. Equation 9 uses a fixed learned query u to aggregate the selected set; the current state affects TopK and gates, not a further state-query attention within the selected set. The same LLM encodes successful/failed training summaries. FAISS inner-product search over normalized final-layer vectors retrieves K3, using the current hidden state for selection. Printed Equation 9 aggregates the selected set with a learned fixed query u, then matches experience-vector magnitude to the current state before retention/input gating. State dependence enters through TopK, scaling and gates; fixed-set aggregation does not directly condition u on that state. Qwen2.5-3B uses LoRA rank 32/alpha 64, GRPO G4/KL 0.005, 1024-token prompt/completion limits and four A6000 GPUs. LoRA/new modules update jointly; Generic/Sci/Rec train separate models.

**Tasks, settings and metrics**: Settings are Qwen2.5-3B/LoRA r32 α64, G4/K3/KL 0.005, prompt/completion 1024 tokens each and 4 A6000. The 13 tasks comprise 10 Generic+1 Sci+2 Rec with separately trained scenario models. Detailed task splits are listed separately. Thirteen tasks comprise ten generic QA/math/code, one chemistry and two recommendation tasks. Table 25 uses 750/300/450 splits for seven generic sets, 99/39/60 for GPQA, 65/26/39 for HumanEval+ and 132/52/80 for MBPP+; each recommendation set has 329/131/197. Table 2 average 78.25 exceeds HRPO 74.04, while HumanEval+72.00 trails 74.36. Chemistry gives 69.58 versus Search-R1 63.78. Zero-shot 58.67 versus 50.44 is 8.23 points or 16.32%relative; few-shot 62.44 versus 54.20 is 8.24 points or 15.20%relative. Recommendation NDCG/MRR remain distinct from QA hits. Figure 2 QA token counts 412 versus Search-R1 1210 leave full wall-clock costs separate. The author splits cover thirteen tasks. Generic evaluation includes seven 450-example sets plus GPQA 60, HumanEval+ 39 and MBPP+ 80; chemistry has 450 examples. Movie and music each have 197 cases, predicting a twenty-first item from twenty historical interactions with NDCG@10 and MRR. The 3B configuration uses rank-32 LoRA, group size four and four A6000 GPUs. Zero-shot chemistry is 58.67 versus 50.44, an 8.23-point difference. Movie and music recommendation use 20 historical interactions to predict item 21. The reported 6.8% relative gain uses SearchR1 as its comparison baseline; HRPO is reported separately.

**Principal results**: The reported weighted average 78.25 versus HRPO 74.04 includes HumanEval+72<74.36. Zero-shot transfer 58.67 versus 50.44 is 8.23pp; few-shot 62.44 versus 54.20 is 8.24pp. Token counts 412 versus SearchR1 1210 are not wall-clock speed.

**Training and search budget**: Settings are Qwen2.5-3B/LoRA r32 α64, G4/K3/KL 0.005, prompt/completion 1024 tokens each and 4 A6000. The 13 tasks comprise 10 Generic+1 Sci+2 Rec with separately trained scenario models. Detailed task splits are listed separately.

**Ablations and controls**: The reported weighted average 78.25 versus HRPO 74.04 includes HumanEval+72<74.36. Zero-shot transfer 58.67 versus 50.44 is 8.23pp; few-shot 62.44 versus 54.20 is 8.24pp. Token counts 412 versus SearchR1 1210 are not wall-clock speed.

**Persistent improvement state**: The persistent FIFO bank and policy co-evolve across training batches under fixed reward/summarization interfaces and outer GRPO. Algorithm 1 inserts all G outputs while implementation reports one random output; test-bank freezing and historical-key re-encoding remain unknown.

**Inner loop**: Algorithm 1 starts from an empty bank, summarizes current G reward-scored outputs and appends them for later iterations. Same-model embeddings naturally favor recent parameter versions. Equation 9 uses a fixed learned query u to aggregate the selected set; the current state affects TopK and gates, not a further state-query attention within the selected set.

**Cross-round feedback and outer-loop boundary**: The persistent FIFO bank and policy co-evolve across training batches under fixed reward/summarization interfaces and outer GRPO. Algorithm 1 inserts all G outputs while implementation reports one random output; test-bank freezing and historical-key re-encoding remain unknown.

**Feedback and evaluator**: The persistent FIFO bank and policy co-evolve across training batches under fixed reward/summarization interfaces and outer GRPO. Algorithm 1 inserts all G outputs while implementation reports one random output; test-bank freezing and historical-key re-encoding remain unknown.

**Evaluator access**: Settings are Qwen2.5-3B/LoRA r32 α64, G4/K3/KL 0.005, prompt/completion 1024 tokens each and 4 A6000. The 13 tasks comprise 10 Generic+1 Sci+2 Rec with separately trained scenario models. Detailed task splits are listed separately.

**Acceptance rule**: Algorithm 1 starts from an empty bank, summarizes current G reward-scored outputs and appends them for later iterations. Same-model embeddings naturally favor recent parameter versions. Equation 9 uses a fixed learned query u to aggregate the selected set; the current state affects TopK and gates, not a further state-query attention within the selected set.

**Total-cost scope**: Settings are Qwen2.5-3B/LoRA r32 α64, G4/K3/KL 0.005, prompt/completion 1024 tokens each and 4 A6000. The 13 tasks comprise 10 Generic+1 Sci+2 Rec with separately trained scenario models. Detailed task splits are listed separately.

**Comparison conditions and limitations**: Equation 12 rescaling does not ensure exact final norm preservation. Capacity/Mmin values, repeated-query isolation, seeds and test freezing remain unknown. The main Chem-TDC/Table 26PharmaBench naming difference is preserved; 150K compound labels are not a QA sample count. Algorithm 1 inserts all G experiences, while implementation prose randomly inserts one. Capacity/Mmin, old-key re-encoding, test-write freezing, seeds and duplicate isolation are incompletely specified. Tables 25–27 qualify the 1500-per-dataset summary; Table 26 says PharmaBench while the main text says Chem-TDC, requiring dataset provenance. Roughly 150000 compound-property labels retain their original unit. Printed Equation 12 generally lacks exact norm preservation: one-dimensional h=e=1, input gate 0.5, a 0.99 gives norm 1.06053368. Report scale matching and gated retrieval without adopting that invariant. Discrete TopK and differentiability through historical representations need separate evidence. Token savings omit per-step retrieval, summary/encoding and training costs. Few-shot includes domain fine-tuning; pretraining overlap and long-term adaptation remain separate tests. The few-shot chemistry setting includes target-domain parameter adaptation and reports 62.44 versus 54.20. Generic 78.25 uses sample-weighted aggregation; the ten-dataset macro mean is 73.91. The memory representation still relies on textual summaries and reference-answer supervision, while FIFO supplies a capacity rule. Reported query-token curves cover a particular inference interface. Reencoding under parameter drift, memory-admission schedules and total latency are additional variables for understanding latent experience reuse.

**Implementation scope**: Author entries and fixed-commit resource scope are recorded separately; execution environments and independent reproduction are unverified. An author-associated entry is established; a fixed-revision source archive is unavailable.

**Version note**: Read version pmlr-v306-feng26i. Formal metadata and body bylines are separate; no rename is inferred.

**Sections and result tables**: PDF pp. 1,3,4,5

The persistent FIFO bank and policy co-evolve across training batches under fixed reward/summarization interfaces and outer GRPO. Algorithm 1 inserts all G outputs while implementation reports one random output; test-bank freezing and historical-key re-encoding remain unknown.

## Structurally Aligned Subtask-Level Memory for Software Engineering Agents

[Paper](https://proceedings.mlr.press/v306/shen26ad.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/shen26ad/shen26ad.pdf)

Authors: Kangning Shen; Jingyuan Zhang; Chenxi Sun; Wencong Zeng; Yang Yue

Venue: ICML 2026

Read version: pmlr-v306-shen26ad

first_public_date: 2026-02-25T06:13:25Z; formal_publication_date: 2026-09-29; formal_publication_month: 2026-09; conference_month: 2026-07

[Body](https://raw.githubusercontent.com/mlresearch/v306/main/assets/shen26ad/shen26ad.pdf)

[Venue](https://proceedings.mlr.press/v306/shen26ad.html)

**Contribution**: Subtask memory indexes transferable experience by functional category and local intent. Category filtering precedes Top1 retrieval, avoiding stage-misaligned memories despite global task similarity.

**Mechanism**: After each subtask, a same-backbone extractor evaluates execution, distills successful patterns/failure avoidance and appends (z, d, e) to a persistent bank for later tasks. ANALYZE/REPRODUCE/EDIT/VERIFY instantiate bug fixing and can change for another task.

**Tasks, settings and metrics**: SWE-bench Verified contains 500 issues streamed from an empty bank. Three independent runs shuffle order with different seeds at temperature 0. MiniSWE scaffolds match and step limits include extraction. Pass@1 is mean±sample std; Best@3 is the maximum whole-stream Pass@1 across three runs, not three attempts per question. SWE-bench Verified evaluation has 500 tasks, an initially empty bank, three shuffled complete streams and temperature zero. Four backbones average a 4.7-point improvement. Claude-3.7 scores 56.1 full, 53.2 with structured prompting, 53.8 without categories and 53.4 with raw trajectories. FEA-Bench Lite has 183 runnable cases out of 200 and three-run mean 28 versus 34. A repository-disjoint split uses 296 construction and 204 fixed-bank test cases, with solved counts 110 versus 118. The static quality audit samples 200 memory entries: category alignment, transferability and actionability each exceed 95%. The dynamic audit covers 187 retrieved memories: 63.6% directly relevant, 19.8% partially relevant, 16.6% irrelevant and 4.8% judged likely misleading. These memory-entry units differ from benchmark issues and complete evaluation streams.

**Principal results**: Gemini Flash improves 36.3±0.76→41.9±1.17; Gemini Pro 53.5±1.21→60.3±1.29; Claude3.7 52.2±0.72→56.1±1.33; Claude4 63.5±0.81→65.8±0.92. Claude3.7 structure-only 53.2/no-category 53.8/raw 53.4 trail full 56.1.

**Training and search budget**: SWE-bench Verified contains 500 issues streamed from an empty bank. Three independent runs shuffle order with different seeds at temperature 0. MiniSWE scaffolds match and step limits include extraction. Pass@1 is mean±sample std; Best@3 is the maximum whole-stream Pass@1 across three runs, not three attempts per question.

**Ablations and controls**: Gemini Flash improves 36.3±0.76→41.9±1.17; Gemini Pro 53.5±1.21→60.3±1.29; Claude3.7 52.2±0.72→56.1±1.33; Claude4 63.5±0.81→65.8±0.92. Claude3.7 structure-only 53.2/no-category 53.8/raw 53.4 trail full 56.1.

**Persistent improvement state**: Experience persists across subtasks/problems while tools, prompts, embedding and extractor roles remain fixed. Actual online appends implement feedback learning beyond structured prompting.

**Inner loop**: After each subtask, a same-backbone extractor evaluates execution, distills successful patterns/failure avoidance and appends (z, d, e) to a persistent bank for later tasks. ANALYZE/REPRODUCE/EDIT/VERIFY instantiate bug fixing and can change for another task.

**Cross-round feedback and outer-loop boundary**: Experience persists across subtasks/problems while tools, prompts, embedding and extractor roles remain fixed. Actual online appends implement feedback learning beyond structured prompting.

**Feedback and evaluator**: Experience persists across subtasks/problems while tools, prompts, embedding and extractor roles remain fixed. Actual online appends implement feedback learning beyond structured prompting.

**Evaluator access**: SWE-bench Verified contains 500 issues streamed from an empty bank. Three independent runs shuffle order with different seeds at temperature 0. MiniSWE scaffolds match and step limits include extraction. Pass@1 is mean±sample std; Best@3 is the maximum whole-stream Pass@1 across three runs, not three attempts per question.

**Acceptance rule**: After each subtask, a same-backbone extractor evaluates execution, distills successful patterns/failure avoidance and appends (z, d, e) to a persistent bank for later tasks. ANALYZE/REPRODUCE/EDIT/VERIFY instantiate bug fixing and can change for another task.

**Independent replication unit**: 3 independent complete streams with different task-order seeds.

**Total-cost scope**: SWE-bench Verified contains 500 issues streamed from an empty bank. Three independent runs shuffle order with different seeds at temperature 0. MiniSWE scaffolds match and step limits include extraction. Pass@1 is mean±sample std; Best@3 is the maximum whole-stream Pass@1 across three runs, not three attempts per question.

**Comparison conditions and limitations**: The mean absolute gain is(5.6+6.8+3.9+2.3)/4=4.65pp, rounded to 4.7pp in the paper. Step budgets are not token/API-cost parity. Self-judged extraction and append-only storage do not establish trusted retirement. Additional protocols evaluate a repository-held-out fixed bank and feature tasks. Best@3 selects the best pass-at-one result across three complete streams. Three/five-category and noncanonical workflow checks further probe the representation. Action steps include lesson extraction but carry a different unit from total tokens or service cost. Append-only updates and quality sampling provide concrete maintenance behavior. The repository-disjoint fixed-bank test helps separate within-stream accumulation from reuse of an already constructed experience asset.

**Implementation scope**: The author Code entry is unknown.

**Version note**: Read version pmlr-v306-shen26ad. Formal metadata and body bylines are separate; no rename is inferred.

**Sections and result tables**: PDF pp. 1,3,4,5,6; PDF p. 9 memory-quality paragraph

Experience persists across subtasks/problems while tools, prompts, embedding and extractor roles remain fixed. Actual online appends implement feedback learning beyond structured prompting.

## Memory-R2: Fair Credit Assignment for Long-Horizon Memory-Augmented LLM Agents

[Paper](https://neurips.cc/virtual/2026/poster/152449) · [PDF](https://arxiv.org/pdf/2605.21768v1) · [Code](https://github.com/ahmedehabb/Memory-R2)

Authors: Sikuan Yan; Ahmed Bahloul; Ercong Nie; Susanna Schwarzmann; Riccardo Trivisonno; Volker Tresp; Yunpu Ma

Venue: NeurIPS 2026

Read version: 2605.21768v1

first_arxiv_date: 2026-05-20T22:02:00Z; updated_date: 2026-05-20; first_public_date: 2026-05-20T22:02:00Z; conference_month: 2026-12

[Body](https://arxiv.org/pdf/2605.21768v1)

[Venue](https://neurips.cc/virtual/2026/poster/152449)

**Contribution**: Memory-R2 learns a shared-parameter fact extractor/manager operating INSERT/UPDATE/DELETE per chunk. Factual memory persists across sessions; QA quality and compression penalties train an actually changing memory-update policy.

**Mechanism**: LoGo-GRPO assigns global terminal-bank reward by evidence session, while local rerollouts restart the current session from a shared predecessor bank, comparing identical starting states. Invocation-level length normalization accompanies a predetermined 8→16→32-session curriculum initialized from the best validation checkpoint at each stage. Memory-R2 shares parameters between extraction and management policies that build memory in alternating chunks. Local groups resample a session's operation trajectory from the same intermediate bank, while a global reward evaluates the final library. Length normalization and an 8→16→32-session curriculum shape training. This makes the pre-session memory anchor and reward horizon explicit intervention variables.

**Tasks, settings and metrics**: LoCoMo uses conversation-level 2:1:7 train/validation/test; the training annotations contain 328 gold QA/evidence labels within 2 training conversations. Extractor/manager use Qwen2.5-7B and the training answerer is fixed GPT-OSS120B. The main table additionally trains a 7B answerer for backbone control; ablation/analysis retain 120B. OOD tests include LongMemEval, MSC-Self-Instruct and MemBench. Appendix A.2 uses 16 global trajectories/prompt, local fraction 0.5 and Nlocal 4 resampled turns; PPO 2 epochs/batch, minibatch 16, microbatch 1/GPU, learning rate 2×10^-6, clip 0.2, entropy 0.001 and KL 10^-3 outside the reward. Each turn allows 28672 prompt/4096 response tokens, at most 4 memory turns/session, TP 1, vLLM memory 0.5 and 2(28672+4096) maximum batched tokens. The 8-session stage runs 10 epochs and 16/32-session stages 5 epochs each. GPU count and total GPU hours are not specified in this passage. LoCoMo uses a 2/1/7 conversation split; the two training conversations contain 328 gold QA pairs. Evaluation also includes LongMemEval-oracle/-s, MSC-Self-Instruct, and MemBench. The main Qwen2.5-7B setting reports F1/BLEU-1/judge values of 50.60/44.01/80.99. The fixed GPT-OSS answerer ablation reports 49.67/43.77/87.10 and M-Fail 6.72%, with its own training/evaluation conditions. LoCoMo uses a 2/1/7 conversation split; the two training conversations contain 328 gold QA pairs. Evaluation also includes LongMemEval-oracle/-s, MSC-Self-Instruct, and MemBench. The main Qwen2.5-7B setting reports F1/BLEU-1/judge values of 50.60/44.01/80.99. The fixed GPT-OSS answerer ablation reports 49.67/43.77/87.10 and M-Fail 6.72%, with its own training/evaluation conditions.

**Principal results**: Three-run main-table all 7B F1/B1/J scores are 50.60/44.01/80.99; the 120B-answerer variant scores 49.67/43.77/87.10; Memory-R1 scores 43.14/36.44/61.51. F1, BLEU1 and LLM judge remain separate; M-Fail counts only missing required source-location IDs.

**Training and search budget**: LoCoMo uses conversation-level 2:1:7 train/validation/test; the training annotations contain 328 gold QA/evidence labels within 2 training conversations. Extractor/manager use Qwen2.5-7B and the training answerer is fixed GPT-OSS120B. The main table additionally trains a 7B answerer for backbone control; ablation/analysis retain 120B. OOD tests include LongMemEval, MSC-Self-Instruct and MemBench. Appendix A.2 uses 16 global trajectories/prompt, local fraction 0.5 and Nlocal 4 resampled turns; PPO 2 epochs/batch, minibatch 16, microbatch 1/GPU, learning rate 2×10^-6, clip 0.2, entropy 0.001 and KL 10^-3 outside the reward. Each turn allows 28672 prompt/4096 response tokens, at most 4 memory turns/session, TP 1, vLLM memory 0.5 and 2(28672+4096) maximum batched tokens. The 8-session stage runs 10 epochs and 16/32-session stages 5 epochs each. GPU count and total GPU hours are not specified in this passage.

**Ablations and controls**: Three-run main-table all 7B F1/B1/J scores are 50.60/44.01/80.99; the 120B-answerer variant scores 49.67/43.77/87.10; Memory-R1 scores 43.14/36.44/61.51. F1, BLEU1 and LLM judge remain separate; M-Fail counts only missing required source-location IDs.

**Persistent improvement state**: Shared updater parameters change across optimization rounds through QA feedback, with a fixed answerer supplying rewards. Deployment-time factual-state changes alone do not establish skill improvement; the relevant mechanism is learned updater improvement. Sections 3.1–3.3 optimizeθ rather than only editing M; the learned writing function is evaluated on seven held-out conversations and OOD tasks. Memory accumulates across sessions inside each global trajectory and diverges between global rollouts. Local branches restart only from a selected anchor's cached predecessor memory for the current session. Factual-bank sharing across independent conversations/training episodes is not specified and is not inferred.

**Inner loop**: LoGo-GRPO assigns global terminal-bank reward by evidence session, while local rerollouts restart the current session from a shared predecessor bank, comparing identical starting states. Invocation-level length normalization accompanies a predetermined 8→16→32-session curriculum initialized from the best validation checkpoint at each stage.

**Cross-round feedback and outer-loop boundary**: Shared updater parameters change across optimization rounds through QA feedback, with a fixed answerer supplying rewards. Deployment-time factual-state changes alone do not establish skill improvement; the relevant mechanism is learned updater improvement. Sections 3.1–3.3 optimizeθ rather than only editing M; the learned writing function is evaluated on seven held-out conversations and OOD tasks. Memory accumulates across sessions inside each global trajectory and diverges between global rollouts. Local branches restart only from a selected anchor's cached predecessor memory for the current session. Factual-bank sharing across independent conversations/training episodes is not specified and is not inferred.

**Feedback and evaluator**: Shared updater parameters change across optimization rounds through QA feedback, with a fixed answerer supplying rewards. Deployment-time factual-state changes alone do not establish skill improvement; the relevant mechanism is learned updater improvement. Sections 3.1–3.3 optimizeθ rather than only editing M; the learned writing function is evaluated on seven held-out conversations and OOD tasks. Memory accumulates across sessions inside each global trajectory and diverges between global rollouts. Local branches restart only from a selected anchor's cached predecessor memory for the current session. Factual-bank sharing across independent conversations/training episodes is not specified and is not inferred.

**Evaluator access**: LoCoMo uses conversation-level 2:1:7 train/validation/test; the training annotations contain 328 gold QA/evidence labels within 2 training conversations. Extractor/manager use Qwen2.5-7B and the training answerer is fixed GPT-OSS120B. The main table additionally trains a 7B answerer for backbone control; ablation/analysis retain 120B. OOD tests include LongMemEval, MSC-Self-Instruct and MemBench. Appendix A.2 uses 16 global trajectories/prompt, local fraction 0.5 and Nlocal 4 resampled turns; PPO 2 epochs/batch, minibatch 16, microbatch 1/GPU, learning rate 2×10^-6, clip 0.2, entropy 0.001 and KL 10^-3 outside the reward. Each turn allows 28672 prompt/4096 response tokens, at most 4 memory turns/session, TP 1, vLLM memory 0.5 and 2(28672+4096) maximum batched tokens. The 8-session stage runs 10 epochs and 16/32-session stages 5 epochs each. GPU count and total GPU hours are not specified in this passage.

**Acceptance rule**: LoGo-GRPO assigns global terminal-bank reward by evidence session, while local rerollouts restart the current session from a shared predecessor bank, comparing identical starting states. Invocation-level length normalization accompanies a predetermined 8→16→32-session curriculum initialized from the best validation checkpoint at each stage.

**Independent replication unit**: Three reported runs; independent training seeds are unspecified.

**Total-cost scope**: LoCoMo uses conversation-level 2:1:7 train/validation/test; the training annotations contain 328 gold QA/evidence labels within 2 training conversations. Extractor/manager use Qwen2.5-7B and the training answerer is fixed GPT-OSS120B. The main table additionally trains a 7B answerer for backbone control; ablation/analysis retain 120B. OOD tests include LongMemEval, MSC-Self-Instruct and MemBench. Appendix A.2 uses 16 global trajectories/prompt, local fraction 0.5 and Nlocal 4 resampled turns; PPO 2 epochs/batch, minibatch 16, microbatch 1/GPU, learning rate 2×10^-6, clip 0.2, entropy 0.001 and KL 10^-3 outside the reward. Each turn allows 28672 prompt/4096 response tokens, at most 4 memory turns/session, TP 1, vLLM memory 0.5 and 2(28672+4096) maximum batched tokens. The 8-session stage runs 10 epochs and 16/32-session stages 5 epochs each. GPU count and total GPU hours are not specified in this passage.

**Comparison conditions and limitations**: Local rerollouts compare operation trajectories, not the causal effect of deleting an individual stored memory. Fixed training data and a predetermined curriculum do not establish unrestricted self-modification of the learning program. Some † baselines from Memory-R1 use different splits. The actual read body is 2605.21768v1; formal acceptance is separately recorded. Equation 16 is a step-importance-ratio dual-clipped surrogate, addingc>1 clipping for negative advantages. Equation 17 averages valid global/local calls, subtracts token entropy and adds token KL. Local terminal memory uses Qt and the compression budget at t; global final MT uses Qt and the budget at T, rather than assigning one all-QA aggregate reward to every session. Training can access QA answers and evidence attribution. Preserve those supervision sources and the fixed 120B reward answerer separately from the 7B main comparison. Several cited baselines originate from Memory-R1's different split. Report the three-run aggregates with the conversation split, fixed answerer, and learned-policy condition; task resampling and new model training provide additional replication layers.

Local branching compares session-level operation trajectories; entry deletion provides a different intervention unit. M-Fail measures coverage of source identifiers, while retrieval quality, answer correctness, and future task gains supply additional outcome layers. The author implementation provides shared extraction/management training, session-anchor inner sampling, curriculum launchers, and answer-training/test entry points through its ReMA/verl integration. Training can access QA answers and evidence attribution. Preserve those supervision sources and the fixed 120B reward answerer separately from the 7B main comparison. Several cited baselines originate from Memory-R1's different split. Report the three-run aggregates with the conversation split, fixed answerer, and learned-policy condition; task resampling and new model training provide additional replication layers.

Local branching compares session-level operation trajectories; entry deletion provides a different intervention unit. M-Fail measures coverage of source identifiers, while retrieval quality, answer correctness, and future task gains supply additional outcome layers. The author implementation provides shared extraction/management training, session-anchor inner sampling, curriculum launchers, and answer-training/test entry points through its ReMA/verl integration.

**Implementation scope**: Author entries and fixed-commit resource scope are recorded separately; execution environments and independent reproduction are unverified.

**Version note**: Read version 2605.21768v1. Formal metadata and body bylines are separate; no rename is inferred.

**Sections and result tables**: PDF pp. 1,3,4,5,6,7,14

Shared updater parameters change across optimization rounds through QA feedback, with a fixed answerer supplying rewards. Deployment-time factual-state changes alone do not establish skill improvement; the relevant mechanism is learned updater improvement. Sections 3.1–3.3 optimizeθ rather than only editing M; the learned writing function is evaluated on seven held-out conversations and OOD tasks. Memory accumulates across sessions inside each global trajectory and diverges between global rollouts. Local branches restart only from a selected anchor's cached predecessor memory for the current session. Factual-bank sharing across independent conversations/training episodes is not specified and is not inferred.

## MAGE: Multi-Agent Self-Evolution with Co-Evolutionary Knowledge Graphs

[Paper](https://neurips.cc/virtual/2026/poster/150998) · [PDF](https://arxiv.org/pdf/2605.10064) · [Code](https://github.com/RuiyiYang01/mage-alg)

Authors: Ruiyi Yang; Zechen Li; Hao Xue; Imran Razzak; Flora D. Salim

Venue: NeurIPS 2026

Read version: 2605.10064v4

updated_date: 2026-12-03; conference_month: 2026-12

[Body](https://arxiv.org/pdf/2605.10064)

[Venue](https://neurips.cc/virtual/2026/poster/150998)

**Contribution**: The execution model is frozen; cross-iteration learning is written into capability, task, experience and environment subgraphs. Dual experience indices retain teacher-written failure corrections and the learner’s own correct reasoning traces, allowing one iteration’s successes to become demonstrations in the next. Six agent roles share correctness feedback for graph, task-search bandit and skill-routing bandit updates.

**Mechanism**: The execution model is frozen; cross-iteration learning is written into capability, task, experience and environment subgraphs. Dual experience indices retain teacher-written failure corrections and the learner’s own correct reasoning traces, allowing one iteration’s successes to become demonstrations in the next. Six agent roles share correctness feedback for graph, task-search bandit and skill-routing bandit updates. Protected principles, failure memories and success memories are append-only. Mutable mastery, prompts, strategies and the two bandits persist and change. A harmful iteration rolls back mutable slots while keeping newly appended protected memories. Retrieval applies task-type filtering and embedding top-K. The Critic scores evolution-pool executions; successes are harvested and failures trigger guidance-written corrections, principles or tools. The Navigator uses capability frontiers, failure counts and recency to choose subsequent experience. Updated memory changes the inputs to later independent questions: this is a persistent feedback loop. Execution weights remain frozen. The fixed guidance model participates in graph evolution but is absent at deployment. The graph and retrieval/routing statistics adapt; optimizer-code rewriting or teacher-free learning is not established. Task search is optional and has no significant measured gain in the paper, so it should not receive credit for all improvements.

**Tasks, settings and metrics**: A question, task type, context and retrieved graph experience produce an answer or sequential-environment actions. Nine benchmarks are GSM8K, RealMath, HotpotQA, WebQA, STBench (27 task types), FinQA, MedQA-USMLE, Crafter and WebShop. FinQA/MedQA are standardized reasoning evaluations. Evolution examples and the final held-out pool are separate. Graph and bandits are frozen at test time and test questions are never written back. The main reasoning table uses 200 held-out questions per benchmark. A 200-question per-iteration evaluation pool is an evolution-evaluation unit and must not be equated with the final test set. Full nine-benchmark sizes and semantic deduplication remain unspecified. Frozen Qwen3-8B / Llama-3.1-8B-Instruct use vLLM and test temperature 0; guidance uses Opus4.6/Sonnet4.6/Haiku4.5. Same-backbone baselines are 0-shot/8-shot CoT, SC10, ReAct and Reflexion; trained domain systems are references. Settings are α=.6, γ=.1, θ=.5, λ=.3, M=3, K=3; short contexts receive 2 successes+1 failure and long contexts 1 success+2 failures, with a 500-character threshold; δ=.03, catastrophic rollback .05, 20 reasoning iterations/10 Crafter iterations.

**Principal results**: The main semantic-judge table uses the same Sonnet4.6 judge for every method; FinQA uses numeric EM and MedQA letter EM. The five Sonnet reasoning scores are 88.2/88.5/59.6/54.8/85.1, each with 5 seeds and SD; success-memory gains are 7.8/4.2/4.8/6.6/11.5 percentage points. WebShop task score and strict success are distinct. Crafter reports peak achievement-unlock across iterations, not a final-checkpoint mean. In matched A-MEM comparisons, A-MEM WebQA F1 is 69.4 versus MAGE 67.1. RealMath prerequisite traversal costs 2.52 calls/19.15 seconds versus 1 call/12.23 seconds without traversal. Deployment latency is 5.66–28.33 seconds per question on one H100 80GB fp16; guidance calls are 0 at deployment and graph-construction cost is separate. Section 4.3 reports a 1.91% guidance-call share, Table 4 reports 2.12%, and lists totals of 7122 guidance /336272 execution calls. These values are inconsistent and are all retained without selective correction or treating call fractions as monetary cost. Semantic-judge and matched automatic EM/F1 tables remain separate protocols.

**Training and search budget**: Frozen Qwen3-8B / Llama-3.1-8B-Instruct use vLLM and test temperature 0; guidance uses Opus4.6/Sonnet4.6/Haiku4.5. Same-backbone baselines are 0-shot/8-shot CoT, SC10, ReAct and Reflexion; trained domain systems are references. Settings are α=.6, γ=.1, θ=.5, λ=.3, M=3, K=3; short contexts receive 2 successes+1 failure and long contexts 1 success+2 failures, with a 500-character threshold; δ=.03, catastrophic rollback .05, 20 reasoning iterations/10 Crafter iterations. Evolution examples and the final held-out pool are separate. Graph and bandits are frozen at test time and test questions are never written back. The main reasoning table uses 200 held-out questions per benchmark. A 200-question per-iteration evaluation pool is an evolution-evaluation unit and must not be equated with the final test set. Full nine-benchmark sizes and semantic deduplication remain unspecified.

**Ablations and controls**: The main semantic-judge table uses the same Sonnet4.6 judge for every method; FinQA uses numeric EM and MedQA letter EM. The five Sonnet reasoning scores are 88.2/88.5/59.6/54.8/85.1, each with 5 seeds and SD; success-memory gains are 7.8/4.2/4.8/6.6/11.5 percentage points. WebShop task score and strict success are distinct. Crafter reports peak achievement-unlock across iterations, not a final-checkpoint mean.

**Persistent improvement state**: Protected principles, failure memories and success memories are append-only. Mutable mastery, prompts, strategies and the two bandits persist and change. A harmful iteration rolls back mutable slots while keeping newly appended protected memories. Retrieval applies task-type filtering and embedding top-K.

**Inner loop**: The execution model is frozen; cross-iteration learning is written into capability, task, experience and environment subgraphs. Dual experience indices retain teacher-written failure corrections and the learner’s own correct reasoning traces, allowing one iteration’s successes to become demonstrations in the next. Six agent roles share correctness feedback for graph, task-search bandit and skill-routing bandit updates.

**Cross-round feedback and outer-loop boundary**: The Critic scores evolution-pool executions; successes are harvested and failures trigger guidance-written corrections, principles or tools. The Navigator uses capability frontiers, failure counts and recency to choose subsequent experience. Updated memory changes the inputs to later independent questions: this is a persistent feedback loop. Execution weights remain frozen. The fixed guidance model participates in graph evolution but is absent at deployment. The graph and retrieval/routing statistics adapt; optimizer-code rewriting or teacher-free learning is not established. Task search is optional and has no significant measured gain in the paper, so it should not receive credit for all improvements.

**Feedback and evaluator**: The Critic scores evolution-pool executions; successes are harvested and failures trigger guidance-written corrections, principles or tools. The Navigator uses capability frontiers, failure counts and recency to choose subsequent experience. Updated memory changes the inputs to later independent questions: this is a persistent feedback loop. Execution weights remain frozen. The fixed guidance model participates in graph evolution but is absent at deployment. The graph and retrieval/routing statistics adapt; optimizer-code rewriting or teacher-free learning is not established. Task search is optional and has no significant measured gain in the paper, so it should not receive credit for all improvements.

**Evaluator access**: Evolution examples and the final held-out pool are separate. Graph and bandits are frozen at test time and test questions are never written back. The main reasoning table uses 200 held-out questions per benchmark. A 200-question per-iteration evaluation pool is an evolution-evaluation unit and must not be equated with the final test set. Full nine-benchmark sizes and semantic deduplication remain unspecified.

**Acceptance rule**: The Critic scores evolution-pool executions; successes are harvested and failures trigger guidance-written corrections, principles or tools. The Navigator uses capability frontiers, failure counts and recency to choose subsequent experience. Updated memory changes the inputs to later independent questions: this is a persistent feedback loop.

**Independent replication unit**: The main reasoning table reports 5 seeds and SD.

**Total-cost scope**: Frozen Qwen3-8B / Llama-3.1-8B-Instruct use vLLM and test temperature 0; guidance uses Opus4.6/Sonnet4.6/Haiku4.5. Same-backbone baselines are 0-shot/8-shot CoT, SC10, ReAct and Reflexion; trained domain systems are references. Settings are α=.6, γ=.1, θ=.5, λ=.3, M=3, K=3; short contexts receive 2 successes+1 failure and long contexts 1 success+2 failures, with a 500-character threshold; δ=.03, catastrophic rollback .05, 20 reasoning iterations/10 Crafter iterations. Evolution examples and the final held-out pool are separate. Graph and bandits are frozen at test time and test questions are never written back. The main reasoning table uses 200 held-out questions per benchmark. A 200-question per-iteration evaluation pool is an evolution-evaluation unit and must not be equated with the final test set. Full nine-benchmark sizes and semantic deduplication remain unspecified.

**Comparison conditions and limitations**: Execution weights remain frozen. The fixed guidance model participates in graph evolution but is absent at deployment. The graph and retrieval/routing statistics adapt; optimizer-code rewriting or teacher-free learning is not established. Task search is optional and has no significant measured gain in the paper, so it should not receive credit for all improvements. Information monotonicity assumes append-only protected memory. Coverage bounds depend on the observed task set and recency rule. The retrieval-support theorem includes an ideal oracle and εK embedding-retrieval error; it does not guarantee monotonically increasing accuracy for arbitrary LLMs. Structure, teacher quality and recurring task templates affect transfer. Section 4.3 reports a 1.91% guidance-call share, Table 4 reports 2.12%, and lists totals of 7122 guidance /336272 execution calls. These values are inconsistent and are all retained without selective correction or treating call fractions as monetary cost. Semantic-judge and matched automatic EM/F1 tables remain separate protocols.

**Implementation scope**: Author entries and fixed-commit resource scope are recorded separately; execution environments and independent reproduction are unverified. An author-associated entry is established; a fixed-revision source archive is unavailable.

**Version note**: Read version 2605.10064v4. Formal metadata and body bylines are separate; no rename is inferred.

**Sections and result tables**: PDF pp. 1,4,5,6,7,8,9,10,17

Protected principles, failure memories and success memories are append-only. Mutable mastery, prompts, strategies and the two bandits persist and change. A harmful iteration rolls back mutable slots while keeping newly appended protected memories. Retrieval applies task-type filtering and embedding top-K.

## PACE: Two-Timescale Self-Evolution for Small Language Model Agents

[Paper](https://neurips.cc/virtual/2026/poster/149670) · [PDF](https://arxiv.org/pdf/2605.23019)

Authors: Chen Ling; Pei Chen; Albert Guan; Jiaming Qu; Shayan Ali Akbar; Madhu Gopinathan; Erwin Cornejo

Venue: NeurIPS 2026

Read version: 2605.23019v1

first_arxiv_date: 2026-05-21; updated_date: 2026-05-21; first_public_date: 2026-05-21; conference_month: 2026-12

[Body](https://arxiv.org/pdf/2605.23019)

[Venue](https://neurips.cc/virtual/2026/poster/149670)

**Contribution**: The same frozen SLM serves as both execution backbone and proposal controller. State A=(P, C) first evolves prompt candidates through failure reflection and Pareto crossover under fixed control logic C. When prompt gains saturate, bounded solver edits change parsing, validation, retries, sampling or fallback logic; accepted C is followed by renewed prompt optimization.

**Mechanism**: The same frozen SLM serves as both execution backbone and proposal controller. State A=(P, C) first evolves prompt candidates through failure reflection and Pareto crossover under fixed control logic C. When prompt gains saturate, bounded solver edits change parsing, validation, retries, sampling or fallback logic; accepted C is followed by renewed prompt optimization. Prompts P and executable solver C persist across evolution rounds. Updated C executes later samples and changes the evaluation context of subsequent prompt search. Pareto configurations and failure summaries are search state. The reusable agent definition is improved across questions, rather than merely repairing one answer. Default ε=.01 triggers prompt-to-control transition and δ=.02 gates measured acceptance. Old/new variants are compared on the same validation subset; new utility must strictly exceed old utility+δ. Acceptance returns to prompt evolution. Update rules, tool interfaces and SLM weights remain fixed; unrestricted controller rewriting is not established.

**Tasks, settings and metrics**: MMLU questions produce A/B/C/D; MGSM multilingual questions produce numbers; HotpotQA with 10 context paragraphs produces short answers; IFEval instructions produce constrained responses. In τ-bench, hidden user intent plus policy/tool state produces multi-turn API actions and replies. Each static benchmark uses train 200. Table 5 lists dynamic validation and tests of MMLU 800/IFEval 141/HotpotQA 500/MGSM 800. HotpotQA uses official validation examples; MGSM pools 11 languages with seed 0. IFEval locally partitions its 541 official prompts, so these are not standard leaderboard scores. τ-bench has Retail 115/Airline 50 tasks and 4 independent simulated-user trials per task; pass^k measures success in all k trials, unlike pass@k at-least-one success. Qwen3-4B-Instruct-2507, Qwen3.5-9B and Ministral3-14B-Instruct-2512 run locally with vLLM; the same model proposes edits without a stronger teacher. Baselines are Vanilla, PE, CE, GEPA/MIPROv2, Gödel Agent and ACE; DeepSeekV3.2 is a reference. Runs allow at most 20 evolution steps. Implemented B is an evolution budget, with no enforced per-query token cap; the formal Cost≤B constraint does not establish matched per-query compute. MGSM uses max_tokens 8000/temperature .6; other generation uses .2 and reflection 1.0.

**Principal results**: Qwen3.5-9B MMLU rises .818→.889 (+7.1 percentage points), IFEval .697→.761 (+6.4 points). τ-bench 9B Retail pass^4 rises .626→.661 and Airline .320→.360; however 4B Airline pass^4 falls .120→.060, an exception to the prose claim of best results in all configurations. Estimated inference-token multipliers are MMLU 3.6×/IFEval 5.1×/MGSM 5.2×/HotpotQA 1.6×. These are template/output-length estimates; implemented cost uses len(response_text), a character count, not actual metered tokens. Section 4.1 reports 10 independently seeded runs, whereas Appendix A.1 says all experiments use seed 0; unresolved. Appendix A.6 claims +33.1pp from PE to PACE on IFEval, while Table 10 .718→.761 is +4.3pp. Table 10 labels MGSM .872→.909 as +5.1pp and HotpotQA .789→.803 as +4.9pp; source values and arithmetic discrepancies are preserved. Some Table 1 relative-gain cells should not be reused as exact computations.

**Training and search budget**: Qwen3-4B-Instruct-2507, Qwen3.5-9B and Ministral3-14B-Instruct-2512 run locally with vLLM; the same model proposes edits without a stronger teacher. Baselines are Vanilla, PE, CE, GEPA/MIPROv2, Gödel Agent and ACE; DeepSeekV3.2 is a reference. Runs allow at most 20 evolution steps. Implemented B is an evolution budget, with no enforced per-query token cap; the formal Cost≤B constraint does not establish matched per-query compute. MGSM uses max_tokens 8000/temperature .6; other generation uses .2 and reflection 1.0. Each static benchmark uses train 200. Table 5 lists dynamic validation and tests of MMLU 800/IFEval 141/HotpotQA 500/MGSM 800. HotpotQA uses official validation examples; MGSM pools 11 languages with seed 0. IFEval locally partitions its 541 official prompts, so these are not standard leaderboard scores. τ-bench has Retail 115/Airline 50 tasks and 4 independent simulated-user trials per task; pass^k measures success in all k trials, unlike pass@k at-least-one success.

**Ablations and controls**: Qwen3.5-9B MMLU rises .818→.889 (+7.1 percentage points), IFEval .697→.761 (+6.4 points). τ-bench 9B Retail pass^4 rises .626→.661 and Airline .320→.360; however 4B Airline pass^4 falls .120→.060, an exception to the prose claim of best results in all configurations. Estimated inference-token multipliers are MMLU 3.6×/IFEval 5.1×/MGSM 5.2×/HotpotQA 1.6×. These are template/output-length estimates; implemented cost uses len(response_text), a character count, not actual metered tokens.

**Persistent improvement state**: Prompts P and executable solver C persist across evolution rounds. Updated C executes later samples and changes the evaluation context of subsequent prompt search. Pareto configurations and failure summaries are search state. The reusable agent definition is improved across questions, rather than merely repairing one answer.

**Inner loop**: The same frozen SLM serves as both execution backbone and proposal controller. State A=(P, C) first evolves prompt candidates through failure reflection and Pareto crossover under fixed control logic C. When prompt gains saturate, bounded solver edits change parsing, validation, retries, sampling or fallback logic; accepted C is followed by renewed prompt optimization.

**Cross-round feedback and outer-loop boundary**: Default ε=.01 triggers prompt-to-control transition and δ=.02 gates measured acceptance. Old/new variants are compared on the same validation subset; new utility must strictly exceed old utility+δ. Acceptance returns to prompt evolution. Update rules, tool interfaces and SLM weights remain fixed; unrestricted controller rewriting is not established. Final static tests are claimed separate, but validation descriptions conflict: Section 3.3/Table 5 dynamically sample the training pool, Appendix A.1 describes train 200/validation 100 and disjoint sets, and the algorithm uses Dval. τ evolution validates single trials on all tasks and final evaluation reuses those tasks with 4 trials; this does not establish held-out-task generalization. Within-controlled-subset comparisons remain distinct from deployment transfer.

**Feedback and evaluator**: Default ε=.01 triggers prompt-to-control transition and δ=.02 gates measured acceptance. Old/new variants are compared on the same validation subset; new utility must strictly exceed old utility+δ. Acceptance returns to prompt evolution. Update rules, tool interfaces and SLM weights remain fixed; unrestricted controller rewriting is not established. Final static tests are claimed separate, but validation descriptions conflict: Section 3.3/Table 5 dynamically sample the training pool, Appendix A.1 describes train 200/validation 100 and disjoint sets, and the algorithm uses Dval. τ evolution validates single trials on all tasks and final evaluation reuses those tasks with 4 trials; this does not establish held-out-task generalization. Within-controlled-subset comparisons remain distinct from deployment transfer.

**Evaluator access**: Final static tests are claimed separate, but validation descriptions conflict: Section 3.3/Table 5 dynamically sample the training pool, Appendix A.1 describes train 200/validation 100 and disjoint sets, and the algorithm uses Dval. τ evolution validates single trials on all tasks and final evaluation reuses those tasks with 4 trials; this does not establish held-out-task generalization. Within-controlled-subset comparisons remain distinct from deployment transfer.

**Acceptance rule**: Default ε=.01 triggers prompt-to-control transition and δ=.02 gates measured acceptance. Old/new variants are compared on the same validation subset; new utility must strictly exceed old utility+δ. Acceptance returns to prompt evolution. Update rules, tool interfaces and SLM weights remain fixed; unrestricted controller rewriting is not established.

**Independent replication unit**: Section 4.1 reports 10 independent seeds; Appendix A.1 says seed 0 throughout. The discrepancy is unresolved.

**Total-cost scope**: Qwen3-4B-Instruct-2507, Qwen3.5-9B and Ministral3-14B-Instruct-2512 run locally with vLLM; the same model proposes edits without a stronger teacher. Baselines are Vanilla, PE, CE, GEPA/MIPROv2, Gödel Agent and ACE; DeepSeekV3.2 is a reference. Runs allow at most 20 evolution steps. Implemented B is an evolution budget, with no enforced per-query token cap; the formal Cost≤B constraint does not establish matched per-query compute. MGSM uses max_tokens 8000/temperature .6; other generation uses .2 and reflection 1.0. Each static benchmark uses train 200. Table 5 lists dynamic validation and tests of MMLU 800/IFEval 141/HotpotQA 500/MGSM 800. HotpotQA uses official validation examples; MGSM pools 11 languages with seed 0. IFEval locally partitions its 541 official prompts, so these are not standard leaderboard scores. τ-bench has Retail 115/Airline 50 tasks and 4 independent simulated-user trials per task; pass^k measures success in all k trials, unlike pass@k at-least-one success.

**Comparison conditions and limitations**: Final static tests are claimed separate, but validation descriptions conflict: Section 3.3/Table 5 dynamically sample the training pool, Appendix A.1 describes train 200/validation 100 and disjoint sets, and the algorithm uses Dval. τ evolution validates single trials on all tasks and final evaluation reuses those tasks with 4 trials; this does not establish held-out-task generalization. Within-controlled-subset comparisons remain distinct from deployment transfer. Section 4.1 reports 10 independently seeded runs, whereas Appendix A.1 says all experiments use seed 0; unresolved. Appendix A.6 claims +33.1pp from PE to PACE on IFEval, while Table 10 .718→.761 is +4.3pp. Table 10 labels MGSM .872→.909 as +5.1pp and HotpotQA .789→.803 as +4.9pp; source values and arithmetic discrepancies are preserved. Some Table 1 relative-gain cells should not be reused as exact computations. Solver changes remain bounded by fixed interfaces and selected validation samples. Additional sampling/verification compute contributes to accuracy gains. Sonnet4.5 is the τ user simulator, not an evolution teacher. A complete 4-trial evaluation takes approximately 8 hours per domain; 9B uses 2 A100, distinct from the eight-replica infrastructure. Dataset licensing, complete implementation and some statistical details remain unknown.

**Implementation scope**: The author Code entry is unknown.

**Version note**: Read version 2605.23019v1. Formal metadata and body bylines are separate; no rename is inferred.

**Sections and result tables**: PDF pp. 1,3,4,5,6,7,8,11,12,13,17,18,19

Prompts P and executable solver C persist across evolution rounds. Updated C executes later samples and changes the evaluation context of subsequent prompt search. Pareto configurations and failure summaries are search state. The reusable agent definition is improved across questions, rather than merely repairing one answer.

## SkillOpt: Executive Strategy for Self-Evolving Agent Skills

[Paper](https://neurips.cc/virtual/2026/poster/151264) · [PDF](https://arxiv.org/pdf/2605.23904) · [Code](https://aka.ms/SkillOpt)

Authors: Yifan Yang; Ziyang Gong; Weiquan Huang; Qihao Yang; Ziwei Zhou; Zisu Huang; Yan Li; Xuemei Gao; Qi Dai; Bei Liu; Kai Qiu; Yuqing Yang; Dongdong Chen; Xue Yang; Chong Luo

Venue: NeurIPS 2026

Read version: 2605.23904v2

updated_date: 2026-05-25; conference_month: 2026-12

[Body](https://arxiv.org/pdf/2605.23904)

[Venue](https://neurips.cc/virtual/2026/poster/151264)

**Contribution**: A frozen target learns through one portable skill document. Scored rollout batches are reflected on separately for failures/successes; add/delete/replace proposals are merged, ranked and bounded by textual learning rate L. A candidate is accepted only with strictly higher selection score; ties are rejected.

**Mechanism**: A frozen target learns through one portable skill document. Scored rollout batches are reflected on separately for failures/successes; add/delete/replace proposals are merged, ranked and bounded by textual learning rate L. A candidate is accepted only with strictly higher selection score; ties are rejected. State includes current/best skills, hash cache, an epoch-local rejected-edit buffer and cross-epoch slow/meta state. Slow guidance occupies a protected skill region that fast edits cannot change. Optimizer-side meta_skill records helpful/harmful editing patterns and conditions future reflection/merging/ranking; it is not deployed. Task outcomes change both reusable skill and guidance for future improvement calls. Longitudinal comparison of the same 20 training tasks across adjacent epochs revises meta memory. Direct scope rests on reusable procedural memory plus optimizer-meta feedback, not only the final static best_skill.md. The external optimizer may be stronger, but target-matched settings are also tested. Weights, harness/evaluator and interfaces are fixed; code self-rewriting is not claimed.

**Tasks, settings and metrics**: Six main benchmarks are SearchQA, SpreadsheetBench, OfficeQA, DocVQA, LiveMath and ALFWorld. Tasks/documents/spreadsheets/images/environments yield answers or tool actions. Seven targets×six direct-chat tasks give 42 cells, plus two harnesses×five tasks give 10, totaling 52; ALFWorld is absent in Codex/ClaudeCode. Limits are 24 OfficeQA tool calls, 30 spreadsheet turns and 50 ALFWorld environment steps. Default dataset-backed train/selection/test is 2:1:7 with seed 42. Selection repeatedly gates updates; test is claimed reserved for final reporting. LiveMath has 35 training items per epoch and rollout batch 200; ALFWorld has 39 training tasks/140 selection/134 test environments. Environment counts are not all independent questions. Full dataset sizes and semantic deduplication were not established for every benchmark. Defaults are 4 epochs, rollout batch 40, reflection minibatch 8, 16 parallel analysts, merge batch 8, L4 with cosine decay/floor 2, 20 training tasks for slow updates, up to 3 teacher-refinement rounds per minibatch and medium reasoning. GPT5.5 is the strong optimizer, compared with target-matched optimizers. The rejected buffer is epoch-local, not a permanent cross-epoch store.

**Principal results**: Best/tied on 52 cells is the paper’s reported claim. GPT5.5 direct no-skill→SkillOpt scores are 77.7→87.3/41.8→80.7/33.1→72.1/78.8→91.2/37.6→66.9/83.6→95.5. Mean gains are+23.5pp direct,+24.8pp Codex,+19.1pp ClaudeCode. Baselines include Human/one-shot/Trace2Skill/TextGrad/GEPA; EvoSkill is used only for completed matched harness runs. Unmeasured cells are not mixed into averages. Four genuine GPT5.4→mini/nano transfers gain 9.4/3.0/4.5/5.6pp; GPT5.4→itself is an in-domain reference. Spreadsheet Codex→ClaudeCode gives 22.1→81.8 (+59.7pp), reverse 27.5→71.1 (+43.6pp). OlympiadBench→Omni-MATH gains 3.7/1.8/1.3pp across three models establish nearby math transfer, not unrestricted domain generalization. Removing meta+slow reduces Spreadsheet 77.5→55.0 (-22.5pp); removing rejected feedback reduces three scores by 1.6/4.6/2.4pp. Final skills contain 379–1995 tokens and 1–4 accepted bounded updates, not necessarily 1–4 atomic edits. GPT5.5 training tokens are 213.8M/21.4M/20.8M/188.2M/23.2M/59.3M across six tasks. 0 additional deployment optimizer calls does not mean 0 added prompt tokens. Table 2’s train-size caption explicitly uses 4:1:5, whereas Appendix C’s ablation protocol says 2:1:7; both are retained. In Table 2, the 40-sample slow-update LiveMath score 54.8 is 6.5pp below the 20-sample default 61.3, outside the prose assertion that all settings are within ±2.7. Independent seeds and confidence intervals remain unspecified; 52 cells are not 52 replications.

**Training and search budget**: Defaults are 4 epochs, rollout batch 40, reflection minibatch 8, 16 parallel analysts, merge batch 8, L4 with cosine decay/floor 2, 20 training tasks for slow updates, up to 3 teacher-refinement rounds per minibatch and medium reasoning. GPT5.5 is the strong optimizer, compared with target-matched optimizers. The rejected buffer is epoch-local, not a permanent cross-epoch store. Default dataset-backed train/selection/test is 2:1:7 with seed 42. Selection repeatedly gates updates; test is claimed reserved for final reporting. LiveMath has 35 training items per epoch and rollout batch 200; ALFWorld has 39 training tasks/140 selection/134 test environments. Environment counts are not all independent questions. Full dataset sizes and semantic deduplication were not established for every benchmark. Removing meta+slow reduces Spreadsheet 77.5→55.0 (-22.5pp); removing rejected feedback reduces three scores by 1.6/4.6/2.4pp. Final skills contain 379–1995 tokens and 1–4 accepted bounded updates, not necessarily 1–4 atomic edits. GPT5.5 training tokens are 213.8M/21.4M/20.8M/188.2M/23.2M/59.3M across six tasks. 0 additional deployment optimizer calls does not mean 0 added prompt tokens.

**Ablations and controls**: Removing meta+slow reduces Spreadsheet 77.5→55.0 (-22.5pp); removing rejected feedback reduces three scores by 1.6/4.6/2.4pp. Final skills contain 379–1995 tokens and 1–4 accepted bounded updates, not necessarily 1–4 atomic edits. GPT5.5 training tokens are 213.8M/21.4M/20.8M/188.2M/23.2M/59.3M across six tasks. 0 additional deployment optimizer calls does not mean 0 added prompt tokens. Table 2’s train-size caption explicitly uses 4:1:5, whereas Appendix C’s ablation protocol says 2:1:7; both are retained. In Table 2, the 40-sample slow-update LiveMath score 54.8 is 6.5pp below the 20-sample default 61.3, outside the prose assertion that all settings are within ±2.7. Independent seeds and confidence intervals remain unspecified; 52 cells are not 52 replications.

**Persistent improvement state**: State includes current/best skills, hash cache, an epoch-local rejected-edit buffer and cross-epoch slow/meta state. Slow guidance occupies a protected skill region that fast edits cannot change. Optimizer-side meta_skill records helpful/harmful editing patterns and conditions future reflection/merging/ranking; it is not deployed.

**Inner loop**: A frozen target learns through one portable skill document. Scored rollout batches are reflected on separately for failures/successes; add/delete/replace proposals are merged, ranked and bounded by textual learning rate L. A candidate is accepted only with strictly higher selection score; ties are rejected.

**Cross-round feedback and outer-loop boundary**: Task outcomes change both reusable skill and guidance for future improvement calls. Longitudinal comparison of the same 20 training tasks across adjacent epochs revises meta memory. Direct scope rests on reusable procedural memory plus optimizer-meta feedback, not only the final static best_skill.md. The external optimizer may be stronger, but target-matched settings are also tested. Weights, harness/evaluator and interfaces are fixed; code self-rewriting is not claimed. Default dataset-backed train/selection/test is 2:1:7 with seed 42. Selection repeatedly gates updates; test is claimed reserved for final reporting. LiveMath has 35 training items per epoch and rollout batch 200; ALFWorld has 39 training tasks/140 selection/134 test environments. Environment counts are not all independent questions. Full dataset sizes and semantic deduplication were not established for every benchmark.

**Feedback and evaluator**: Task outcomes change both reusable skill and guidance for future improvement calls. Longitudinal comparison of the same 20 training tasks across adjacent epochs revises meta memory. Direct scope rests on reusable procedural memory plus optimizer-meta feedback, not only the final static best_skill.md. The external optimizer may be stronger, but target-matched settings are also tested. Weights, harness/evaluator and interfaces are fixed; code self-rewriting is not claimed. Default dataset-backed train/selection/test is 2:1:7 with seed 42. Selection repeatedly gates updates; test is claimed reserved for final reporting. LiveMath has 35 training items per epoch and rollout batch 200; ALFWorld has 39 training tasks/140 selection/134 test environments. Environment counts are not all independent questions. Full dataset sizes and semantic deduplication were not established for every benchmark.

**Evaluator access**: Default dataset-backed train/selection/test is 2:1:7 with seed 42. Selection repeatedly gates updates; test is claimed reserved for final reporting. LiveMath has 35 training items per epoch and rollout batch 200; ALFWorld has 39 training tasks/140 selection/134 test environments. Environment counts are not all independent questions. Full dataset sizes and semantic deduplication were not established for every benchmark.

**Acceptance rule**: A frozen target learns through one portable skill document. Scored rollout batches are reflected on separately for failures/successes; add/delete/replace proposals are merged, ranked and bounded by textual learning rate L. A candidate is accepted only with strictly higher selection score; ties are rejected.

**Total-cost scope**: Defaults are 4 epochs, rollout batch 40, reflection minibatch 8, 16 parallel analysts, merge batch 8, L4 with cosine decay/floor 2, 20 training tasks for slow updates, up to 3 teacher-refinement rounds per minibatch and medium reasoning. GPT5.5 is the strong optimizer, compared with target-matched optimizers. The rejected buffer is epoch-local, not a permanent cross-epoch store. Default dataset-backed train/selection/test is 2:1:7 with seed 42. Selection repeatedly gates updates; test is claimed reserved for final reporting. LiveMath has 35 training items per epoch and rollout batch 200; ALFWorld has 39 training tasks/140 selection/134 test environments. Environment counts are not all independent questions. Full dataset sizes and semantic deduplication were not established for every benchmark. Removing meta+slow reduces Spreadsheet 77.5→55.0 (-22.5pp); removing rejected feedback reduces three scores by 1.6/4.6/2.4pp. Final skills contain 379–1995 tokens and 1–4 accepted bounded updates, not necessarily 1–4 atomic edits. GPT5.5 training tokens are 213.8M/21.4M/20.8M/188.2M/23.2M/59.3M across six tasks. 0 additional deployment optimizer calls does not mean 0 added prompt tokens.

**Comparison conditions and limitations**: Reliable scores and repeated selection are required; subjective tasks and one-off use may be costly. One skill does not cover arbitrarily heterogeneous domains. Target/optimizer weights stay frozen and meta memory is training-side only; the strong-optimizer regime should not be described as teacher-free. Dataset licensing, complete environments and reproduction remain unknown/unexecuted. Table 2’s train-size caption explicitly uses 4:1:5, whereas Appendix C’s ablation protocol says 2:1:7; both are retained. In Table 2, the 40-sample slow-update LiveMath score 54.8 is 6.5pp below the 20-sample default 61.3, outside the prose assertion that all settings are within ±2.7. Independent seeds and confidence intervals remain unspecified; 52 cells are not 52 replications.

**Implementation scope**: Author entries and fixed-commit resource scope are recorded separately; execution environments and independent reproduction are unverified. An author-associated entry is established; a fixed-revision source archive is unavailable.

**Version note**: Read version 2605.23904v2. Formal metadata and body bylines are separate; no rename is inferred.

**Sections and result tables**: PDF pp. 1,4,5,6,7,8,11,12,13,14,20,21,26,27

Task outcomes change both reusable skill and guidance for future improvement calls. Longitudinal comparison of the same 20 training tasks across adjacent epochs revises meta memory. Direct scope rests on reusable procedural memory plus optimizer-meta feedback, not only the final static best_skill.md. The external optimizer may be stronger, but target-matched settings are also tested. Weights, harness/evaluator and interfaces are fixed; code self-rewriting is not claimed.

## SpecForge: Recursive Self-Improvement for Coding Agents via Behavioral Specifications

[Paper](https://neurips.cc/virtual/2026/poster/148372) · [PDF](https://arxiv.org/pdf/2610.15708) · [Code](https://github.com/ccsnow127/SpecForge)

Authors: Yutong Cheng; Haifeng Chen; Peng Gao; Wei Cheng

Venue: NeurIPS 2026

Read version: 2610.15708v1

first_arxiv_date: 2026-10-11; updated_date: 2026-10-11; first_public_date: 2026-10-11; conference_month: 2026-12

[Body](https://arxiv.org/pdf/2610.15708)

[Venue](https://neurips.cc/virtual/2026/poster/148372)

**Contribution**: A frozen coding model learns through persistent natural-language behavioral specifications D. D generates a full module, execution exposes failures and specifications are revised. A Pareto archive retains complementary solved-entity sets; shared discounted-UCB chooses entities, callees precede callers, and W different failure subsets produce candidate branches.

**Mechanism**: A frozen coding model learns through persistent natural-language behavioral specifications D. D generates a full module, execution exposes failures and specifications are revised. A Pareto archive retains complementary solved-entity sets; shared discounted-UCB chooses entities, callees precede callers, and W different failure subsets produce candidate branches. The specification bundle, non-dominated archive and shared entity bandit persist across search rounds within a code module. Editing one entity triggers full-module regeneration and test execution, acknowledging generation/dependency output coupling. The learned artifact is codebase behavioral semantics; weights and the search procedure remain fixed. Feedback changes both later code-generation specifications and next-round entity selection. Exported specifications also support cross-language reimplementation and feature implementation in the same codebase. Persistent program-semantics reuse supports codebase-conditioned transfer; it does not establish improver rewriting, cumulative learning across independent repositories or wholly unseen feature generalization. A fixed outer loop alone is not exclusionary.

**Tasks, settings and metrics**: DevEval+ contains 20 Python modules/247 entities/760 tests, mean dependency depth 4.2/max 10. 10 modules come from DevEval and 10 from existing open-source libraries; two authors check reference implementations/tests. Solve rate is the proportion of entities passing all tests; pass rate is the proportion of tests passed. |S| denotes set cardinality in the objective but percentages in tables; units must stay distinct. Search sees GPT4o-generated tests validated against the reference implementation, not final ground-truth suites. Test-generation prompts can see reference source. Normalized inputs/assertions are deduplicated and tests must directly exercise their target. Coverage target 90%, temperature .7, and no-progress ε=.01/P2 stopping are used. Hidden final tests do not mean the reference codebase implementation was unseen. Five backbones are Qwen3-235B-A22B, Gemini2.5Flash, GPT4o, Gemini3.1Pro and Claude4.5Sonnet. Main tables use 50 rollouts, branch width W3, discountγ.95 (approximately 20-step effective window) and C=2√2. Mutual-recursion SCCs are joint meta-entities; self-recursion does not wait on itself. 50 rollouts are not 50 independent training replications or matched token cost. The Java subset has 16 modules/208 entities/680 tests semantically mapped from Python; 4 modules without library equivalents are excluded. Source-only solve 39.7 becomes spec-only 65.7 (+26.0pp), while spec+source reaches 76.2. SWE-DEV has 10 packages/27 instances (15 easy/12 hard). Easy/hard Pass@1 is 74.5/51.7 versus PRD 55.7/44.6, gains 18.8/7.1pp.

**Principal results**: Solve rates across five models are 88.9/89.6/90.9/91.0/94.9%. Gains over strongest DOCSEARCH are 3.8–7.4pp, averaging 5.7pp. On a 10-module GPT4o ablation subset, removing Topo/D-UCB/error diversity/Pareto reduces solve rate 18.6/10.4/9.5/5.2pp. Ground-truth curves are measured every 10 rollouts for display; the reported separation of search selection from GT has not been verified against an executable implementation. The Java subset has 16 modules/208 entities/680 tests semantically mapped from Python; 4 modules without library equivalents are excluded. Source-only solve 39.7 becomes spec-only 65.7 (+26.0pp), while spec+source reaches 76.2. SWE-DEV has 10 packages/27 instances (15 easy/12 hard). Easy/hard Pass@1 is 74.5/51.7 versus PRD 55.7/44.6, gains 18.8/7.1pp. GPT4o default LLM-test pass rate 93.2 compares with GT-oracle 94.8 and LLM judge 73.6. Coverage.7/.5/.3 yields 93.4/92.6/87.5. This comparison does not prove reward hacking impossible. Failure-subset theory assumes a cleaner branch and conditions on q; it guarantees neither every iteration nor every branch improves. Best-visited selection is distinct from intermediate Pareto-state regressions.

**Training and search budget**: Five backbones are Qwen3-235B-A22B, Gemini2.5Flash, GPT4o, Gemini3.1Pro and Claude4.5Sonnet. Main tables use 50 rollouts, branch width W3, discountγ.95 (approximately 20-step effective window) and C=2√2. Mutual-recursion SCCs are joint meta-entities; self-recursion does not wait on itself. 50 rollouts are not 50 independent training replications or matched token cost. Search sees GPT4o-generated tests validated against the reference implementation, not final ground-truth suites. Test-generation prompts can see reference source. Normalized inputs/assertions are deduplicated and tests must directly exercise their target. Coverage target 90%, temperature .7, and no-progress ε=.01/P2 stopping are used. Hidden final tests do not mean the reference codebase implementation was unseen.

**Ablations and controls**: Solve rates across five models are 88.9/89.6/90.9/91.0/94.9%. Gains over strongest DOCSEARCH are 3.8–7.4pp, averaging 5.7pp. On a 10-module GPT4o ablation subset, removing Topo/D-UCB/error diversity/Pareto reduces solve rate 18.6/10.4/9.5/5.2pp. Ground-truth curves are measured every 10 rollouts for display; the reported separation of search selection from GT has not been verified against an executable implementation. GPT4o default LLM-test pass rate 93.2 compares with GT-oracle 94.8 and LLM judge 73.6. Coverage.7/.5/.3 yields 93.4/92.6/87.5. This comparison does not prove reward hacking impossible. Failure-subset theory assumes a cleaner branch and conditions on q; it guarantees neither every iteration nor every branch improves. Best-visited selection is distinct from intermediate Pareto-state regressions.

**Persistent improvement state**: The specification bundle, non-dominated archive and shared entity bandit persist across search rounds within a code module. Editing one entity triggers full-module regeneration and test execution, acknowledging generation/dependency output coupling. The learned artifact is codebase behavioral semantics; weights and the search procedure remain fixed.

**Inner loop**: A frozen coding model learns through persistent natural-language behavioral specifications D. D generates a full module, execution exposes failures and specifications are revised. A Pareto archive retains complementary solved-entity sets; shared discounted-UCB chooses entities, callees precede callers, and W different failure subsets produce candidate branches.

**Cross-round feedback and outer-loop boundary**: Feedback changes both later code-generation specifications and next-round entity selection. Exported specifications also support cross-language reimplementation and feature implementation in the same codebase. Persistent program-semantics reuse supports codebase-conditioned transfer; it does not establish improver rewriting, cumulative learning across independent repositories or wholly unseen feature generalization. A fixed outer loop alone is not exclusionary. Search sees GPT4o-generated tests validated against the reference implementation, not final ground-truth suites. Test-generation prompts can see reference source. Normalized inputs/assertions are deduplicated and tests must directly exercise their target. Coverage target 90%, temperature .7, and no-progress ε=.01/P2 stopping are used. Hidden final tests do not mean the reference codebase implementation was unseen.

**Feedback and evaluator**: Feedback changes both later code-generation specifications and next-round entity selection. Exported specifications also support cross-language reimplementation and feature implementation in the same codebase. Persistent program-semantics reuse supports codebase-conditioned transfer; it does not establish improver rewriting, cumulative learning across independent repositories or wholly unseen feature generalization. A fixed outer loop alone is not exclusionary. Search sees GPT4o-generated tests validated against the reference implementation, not final ground-truth suites. Test-generation prompts can see reference source. Normalized inputs/assertions are deduplicated and tests must directly exercise their target. Coverage target 90%, temperature .7, and no-progress ε=.01/P2 stopping are used. Hidden final tests do not mean the reference codebase implementation was unseen.

**Evaluator access**: Search sees GPT4o-generated tests validated against the reference implementation, not final ground-truth suites. Test-generation prompts can see reference source. Normalized inputs/assertions are deduplicated and tests must directly exercise their target. Coverage target 90%, temperature .7, and no-progress ε=.01/P2 stopping are used. Hidden final tests do not mean the reference codebase implementation was unseen.

**Acceptance rule**: A frozen coding model learns through persistent natural-language behavioral specifications D. D generates a full module, execution exposes failures and specifications are revised. A Pareto archive retains complementary solved-entity sets; shared discounted-UCB chooses entities, callees precede callers, and W different failure subsets produce candidate branches.

**Total-cost scope**: Five backbones are Qwen3-235B-A22B, Gemini2.5Flash, GPT4o, Gemini3.1Pro and Claude4.5Sonnet. Main tables use 50 rollouts, branch width W3, discountγ.95 (approximately 20-step effective window) and C=2√2. Mutual-recursion SCCs are joint meta-entities; self-recursion does not wait on itself. 50 rollouts are not 50 independent training replications or matched token cost. Search sees GPT4o-generated tests validated against the reference implementation, not final ground-truth suites. Test-generation prompts can see reference source. Normalized inputs/assertions are deduplicated and tests must directly exercise their target. Coverage target 90%, temperature .7, and no-progress ε=.01/P2 stopping are used. Hidden final tests do not mean the reference codebase implementation was unseen.

**Comparison conditions and limitations**: Appendix I explicitly generates specifications on complete packages containing the real target implementations, then removes target specifications. The implementation agent receives target signatures/original docstrings and stubbed source; instance evaluation tests are not observed. This supports masked reimplementation/feature-task reuse of known codebase semantics, not blind creation of never-seen features. Residual target facts in other specifications and strict information isolation remain unknown, so the masking procedure alone does not establish information separation. GPT4o default LLM-test pass rate 93.2 compares with GT-oracle 94.8 and LLM judge 73.6. Coverage.7/.5/.3 yields 93.4/92.6/87.5. This comparison does not prove reward hacking impossible. Failure-subset theory assumes a cleaner branch and conditions on q; it guarantees neither every iteration nor every branch improves. Best-visited selection is distinct from intermediate Pareto-state regressions. Proprietary APIs use CPU clients; Qwen runs on 8 H100 80GB. Total tokens, dollar cost and independently seeded repetitions remain unspecified. A 50-rollout curve measures search budget, not equal tokens. A reference implementation is required; the main loop covers only 20 Python modules and Java is downstream. Limited module/test selection does not establish whole-repository deployment performance.

**Implementation scope**: Author entries and fixed-commit resource scope are recorded separately; execution environments and independent reproduction are unverified. An author-associated entry is established; a fixed-revision source archive is unavailable.

**Version note**: Read version 2610.15708v1. Formal metadata and body bylines are separate; no rename is inferred.

**Sections and result tables**: PDF pp. 1,3,4,5,6,7,8,9,10,22,23,26,27,33,34,35,36,37,38

Feedback changes both later code-generation specifications and next-round entity selection. Exported specifications also support cross-language reimplementation and feature implementation in the same codebase. Persistent program-semantics reuse supports codebase-conditioned transfer; it does not establish improver rewriting, cumulative learning across independent repositories or wholly unseen feature generalization. A fixed outer loop alone is not exclusionary.

## Agentic Proposing: Enhancing Large Language Model Reasoning via Compositional Skill Synthesis

[Paper](https://proceedings.mlr.press/v306/jiao26f.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/jiao26f/jiao26f.pdf)

Authors: Zhengbo Jiao; Shaobo Wang; Zifan Zhang; Xuan Ren; Wei Wang; Bing Zhao; Hu Wei; Linfeng Zhang

Venue: ICML 2026

Read version: ICML 2026 official publisher main PDF, pmlr-v306-jiao26f

formal_publication_date: 2026-09-29; formal_publication_month: 2026-09

[Body](https://raw.githubusercontent.com/mlresearch/v306/main/assets/jiao26f/jiao26f.pdf)

[Venue](https://proceedings.mlr.press/v306/jiao26f.html)

**Contribution**: Problem synthesis is a Draft–Check–Refine–Finalize POMDP composing atomic skills with intent, construction method, difficulty effect and tool hints. MGPO combines terminal validity/difficulty and stage-level process rewards. Group-centered weights pass through an asymmetric sech² gate for token-normalized weighted-likelihood training; reflection can remove unsuitable active skills for the current problem. MGPO updates proposer parameters and retains per-category EMA mastery m; the next batch samples with 1/(mc+ε), making synthesis curricula feedback dependent. External probers do not update parameters: mastery vectors update every 500 problems, and stabilized accuracy below 30% triggers a stronger fixed prober. Downstream solvers train separately.

**Mechanism**: Problem synthesis is a Draft–Check–Refine–Finalize POMDP composing atomic skills with intent, construction method, difficulty effect and tool hints. MGPO combines terminal validity/difficulty and stage-level process rewards. Group-centered weights pass through an asymmetric sech² gate for token-normalized weighted-likelihood training; reflection can remove unsuitable active skills for the current problem.

**Tasks, settings and metrics**: Training budgets comprise 10,000 mathematics examples for the 4B model, 11,000 mixed mathematics/code examples for the 30B model, and 10,000 code/science examples for the 4B model. These are training-example counts, not total synthesis/verification calls. Mathematics uses Mean@64, LiveCodeBench v5/v6 uses Best-of-5, and Table 3 reports science Mean@1. Downstream GRPO uses final QA pairs without proposer/verifier traces: 3 epochs, a learning rate of 1e-6, group size 8, batch size 128, rollout temperature 0.7, maximum sequence length 20480 tokens, KL coefficient 0.05, clipping coefficient 0.2, and H200 GPUs with 140 GB of memory each.

**Principal results**: For 4B, the four-math-benchmark Overall increases 34.2→38.3% and AIME25 46.7→51.2%. For 30B, AIME25 increases 85.0→91.6%, LCBv5 68.1→73.4%, v6 66.0→71.2%, and five-column Overall 75.6→81.5%. Table 3 GPQA increases 62.0→68.3% and SuperGPQA 42.8→50.1%; its Avg 56.1/61.4 differs from the five-column arithmetic means 60.26/65.62. Both reported values and the aggregation inconsistency are retained.

**Training and search budget**: Training budgets comprise 10,000 mathematics examples for the 4B model, 11,000 mixed mathematics/code examples for the 30B model, and 10,000 code/science examples for the 4B model. These are training-example counts, not total synthesis/verification calls. Mathematics uses Mean@64, LiveCodeBench v5/v6 uses Best-of-5, and Table 3 reports science Mean@1. Downstream GRPO uses final QA pairs without proposer/verifier traces: 3 epochs, a learning rate of 1e-6, group size 8, batch size 128, rollout temperature 0.7, maximum sequence length 20480 tokens, KL coefficient 0.05, clipping coefficient 0.2, and H200 GPUs with 140 GB of memory each.

**Ablations and controls**: With 10,000 examples, Table 5 reports scores 32.8 for raw GPT-5.2, 34.6 with the skill library, 36.4 with agentic workflow and 38.3 for the trained 4B proposer. Its AIME Avg label is not reconciled with the identical Table 1 Overall 38.3; these remain author-reported score comparisons.

**Persistent improvement state**: MGPO updates proposer parameters and retains per-category EMA mastery m; the next batch samples with 1/(mc+ε), making synthesis curricula feedback dependent. External probers do not update parameters: mastery vectors update every 500 problems, and stabilized accuracy below 30% triggers a stronger fixed prober. Downstream solvers train separately.

**Inner loop**: Problem synthesis is a Draft–Check–Refine–Finalize POMDP composing atomic skills with intent, construction method, difficulty effect and tool hints. MGPO combines terminal validity/difficulty and stage-level process rewards. Group-centered weights pass through an asymmetric sech² gate for token-normalized weighted-likelihood training; reflection can remove unsuitable active skills for the current problem.

**Cross-round feedback and outer-loop boundary**: Corpus acquisition and SFT establish skill priors, then current-proposer verification results change cross-batch curricula and generation policies. Verifier/prober models, tools, skill representation and MGPO driver remain fixed. Within-problem skill pruning alone does not establish persistent rewriting of the skill library.

**Feedback and evaluator**: Verifiers aregpt-oss-120b, DeepSeek-V3.2-Speciale and Qwen3-235B-Thinking-2507, each seeing the full proposal trace with up to 36k tokens. Acceptance requires at least 2 valid votes, well-posed complete solutions and consistent answers or a second-audit explanation of discrepancies. Difficulty probes see only the problem, k=16, temperature 1.4; the Qwen3 1.7B–30B/gpt-oss-20b prober pool is fixed.

**Evaluator access**: Verifiers aregpt-oss-120b, DeepSeek-V3.2-Speciale and Qwen3-235B-Thinking-2507, each seeing the full proposal trace with up to 36k tokens. Acceptance requires at least 2 valid votes, well-posed complete solutions and consistent answers or a second-audit explanation of discrepancies. Difficulty probes see only the problem, k=16, temperature 1.4; the Qwen3 1.7B–30B/gpt-oss-20b prober pool is fixed.

**Acceptance rule**: Verifiers aregpt-oss-120b, DeepSeek-V3.2-Speciale and Qwen3-235B-Thinking-2507, each seeing the full proposal trace with up to 36k tokens. Acceptance requires at least 2 valid votes, well-posed complete solutions and consistent answers or a second-audit explanation of discrepancies. Difficulty probes see only the problem, k=16, temperature 1.4; the Qwen3 1.7B–30B/gpt-oss-20b prober pool is fixed.

**Total-cost scope**: Training budgets comprise 10,000 mathematics examples for the 4B model, 11,000 mixed mathematics/code examples for the 30B model, and 10,000 code/science examples for the 4B model. These are training-example counts, not total synthesis/verification calls. Mathematics uses Mean@64, LiveCodeBench v5/v6 uses Best-of-5, and Table 3 reports science Mean@1. Downstream GRPO uses final QA pairs without proposer/verifier traces: 3 epochs, a learning rate of 1e-6, group size 8, batch size 128, rollout temperature 0.7, maximum sequence length 20480 tokens, KL coefficient 0.05, clipping coefficient 0.2, and H200 GPUs with 140 GB of memory each. Verifier agreement, full-trace access and large-model second audits are external supervision resources and do not guarantee logical validity. Matched final QA counts do not imply matched synthesis/verification/probing compute. Data licenses, complete decontamination lists and total GPU hours are unknown. The prober Pass@k/success-rate wording must retain its 16-sample protocol and remain distinct from Mean@64 or Best-of-5.

**Comparison conditions and limitations**: Verifier agreement, full-trace access and large-model second audits are external supervision resources and do not guarantee logical validity. Matched final QA counts do not imply matched synthesis/verification/probing compute. Data licenses, complete decontamination lists and total GPU hours are unknown. The prober Pass@k/success-rate wording must retain its 16-sample protocol and remain distinct from Mean@64 or Best-of-5.

**Implementation scope**: The author Code entry is unknown.

**Version note**: Read official proceedings body;revision day is unspecified. Publication precision:day.

**Sections and result tables**: PDF pp. 1,3,4,5,6,7,8,13,14

Corpus acquisition and SFT establish skill priors, then current-proposer verification results change cross-batch curricula and generation policies. Verifier/prober models, tools, skill representation and MGPO driver remain fixed. Within-problem skill pruning alone does not establish persistent rewriting of the skill library.

## Generalizable Heuristic Generation Through LLMs with Meta-Optimization

[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/c1e67cde895c3c91edb43569ad0df260-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/c1e67cde895c3c91edb43569ad0df260-Paper-Conference.pdf) · [Code](https://github.com/yiding-s/MoH)

Authors: Yiding Shi; Jianan Zhou; Wen Song; Jieyi Bi; Yaoxin Wu; Zhiguang Cao; Jie Zhang

Venue: ICLR 2026

Read version: ICLR 2026 official publisher main PDF, iclr-2026-c1e67cde895c3c91edb43569ad0df260

[Body](https://proceedings.iclr.cc/paper_files/paper/2026/file/c1e67cde895c3c91edb43569ad0df260-Paper-Conference.pdf)

[Venue](https://proceedings.iclr.cc/paper_files/paper/2026/hash/c1e67cde895c3c91edb43569ad0df260-Abstract-Conference.html)

**Contribution**: The outer current meta-optimizer self-invokes to generate heuristic-optimizer candidates. Each inner optimizer generates/evaluates improved heuristics across task-specific populations. Negative optimality gaps, weighted by problem size, define utility; the highest-utility candidate becomes the next meta-optimizer. Optimizer code, strategy descriptions, utility and heuristic populations persist. The 10-individual optimizer population and 10-individual heuristic populations update continuously. The selected optimizer changes later individual selection, idea generation and implementation strategies. A common function signature supports passing its own implementation through the population input.

**Mechanism**: The outer current meta-optimizer self-invokes to generate heuristic-optimizer candidates. Each inner optimizer generates/evaluates improved heuristics across task-specific populations. Negative optimality gaps, weighted by problem size, define utility; the highest-utility candidate becomes the next meta-optimizer. Optimizer code, strategy descriptions, utility and heuristic populations persist.

**Tasks, settings and metrics**: TSP trains on 20/50/100/200 nodes and transfers to 500/1000. Online BPP trains on 1000/5000 items at capacity 1000 and tests 1000/5000/10000 items at capacities 100–500. Outer training runs 10 iterations, pools contain 10 each, and heuristic evaluations are capped at 1000; test meta-optimization runs 10 iterations. Each setting tests 128 TSP or 100 online BPP instances. Main tables average test instances for the best heuristic found across 3 independent runs. The LLM is GPT-4o-mini(2024-07-18), with RTX4090 and AMD7975WX.

**Principal results**: Constructive TSP average gap is 11.792% versus MCTS-AHD 12.568%. MoH-GLS scores 0.453% and MoH-KGLS 0.391%, under different local-search settings. Online BPP average gap is 0.453% versus EoH 0.680%; at capacity 100/1000 items MoH 2.553% slightly trails MCTS-AHD 2.543%, so it does not win every cell.

**Training and search budget**: TSP trains on 20/50/100/200 nodes and transfers to 500/1000. Online BPP trains on 1000/5000 items at capacity 1000 and tests 1000/5000/10000 items at capacities 100–500. Outer training runs 10 iterations, pools contain 10 each, and heuristic evaluations are capped at 1000; test meta-optimization runs 10 iterations. Each setting tests 128 TSP or 100 online BPP instances. Main tables average test instances for the best heuristic found across 3 independent runs. The LLM is GPT-4o-mini(2024-07-18), with RTX4090 and AMD7975WX.

**Ablations and controls**: Table 5 trains on TSP 100/200 and averages 3 runs. Default population 10 with ideas gives TSP 1000 gap 1.710%; without ideas 2.420%, population 5 gives 2.338%, population 1 gives 3.300%. Table 4 reports TSP 1000 gap 2.119% for o1-mini versus 1.710% for 4o-mini; larger models do not guarantee stronger optimizers.

**Persistent improvement state**: The 10-individual optimizer population and 10-individual heuristic populations update continuously. The selected optimizer changes later individual selection, idea generation and implementation strategies. A common function signature supports passing its own implementation through the population input.

**Inner loop**: The outer current meta-optimizer self-invokes to generate heuristic-optimizer candidates. Each inner optimizer generates/evaluates improved heuristics across task-specific populations. Negative optimality gaps, weighted by problem size, define utility; the highest-utility candidate becomes the next meta-optimizer. Optimizer code, strategy descriptions, utility and heuristic populations persist.

**Cross-round feedback and outer-loop boundary**: The LLM, utility, function signature and outer selection rule remain fixed. The learned executable meta-optimizer produces subsequent optimization strategies, beyond improving target heuristics alone. On a new problem size, the learned meta-optimizer designs a corresponding heuristic.

**Feedback and evaluator**: Negative solution gap on downstream validation instances supplies feedback, withtask weightswi=si/Σsj. A candidate replaces the current worst individual if better, and the outer loop selects highest utility. Concorde suppliesTSP optima; online BPP usesceil(total weight/capacity), a lower bound rather than an exact optimal bin count.

**Evaluator access**: Negative solution gap on downstream validation instances supplies feedback, withtask weightswi=si/Σsj. A candidate replaces the current worst individual if better, and the outer loop selects highest utility. Concorde suppliesTSP optima; online BPP usesceil(total weight/capacity), a lower bound rather than an exact optimal bin count.

**Acceptance rule**: Negative solution gap on downstream validation instances supplies feedback, withtask weightswi=si/Σsj. A candidate replaces the current worst individual if better, and the outer loop selects highest utility. Concorde suppliesTSP optima; online BPP usesceil(total weight/capacity), a lower bound rather than an exact optimal bin count.

**Independent replication unit**: 3 independent search runs;main results select the best heuristic across runs

**Total-cost scope**: TSP trains on 20/50/100/200 nodes and transfers to 500/1000. Online BPP trains on 1000/5000 items at capacity 1000 and tests 1000/5000/10000 items at capacities 100–500. Outer training runs 10 iterations, pools contain 10 each, and heuristic evaluations are capped at 1000; test meta-optimization runs 10 iterations. Each setting tests 128 TSP or 100 online BPP instances. Main tables average test instances for the best heuristic found across 3 independent runs. The LLM is GPT-4o-mini(2024-07-18), with RTX4090 and AMD7975WX. Main-table best-of-3 search selection and ablation3-run means are different statistics. A 1000-heuristic-evaluation cap does not automatically include all outer LLM/API costs; multi-task meta-optimization adds compute. Online BPP lower-bound gaps are not exact-optimum gaps. Classical COP experiments do not establish arbitrary algorithm self-modification generalization.

**Comparison conditions and limitations**: Main-table best-of-3 search selection and ablation3-run means are different statistics. A 1000-heuristic-evaluation cap does not automatically include all outer LLM/API costs; multi-task meta-optimization adds compute. Online BPP lower-bound gaps are not exact-optimum gaps. Classical COP experiments do not establish arbitrary algorithm self-modification generalization.

**Implementation scope**:  An author-associated entry is established; a fixed-revision source archive is unavailable.

**Version note**: Read official proceedings body;revision day is unspecified. Publication precision:year.

**Sections and result tables**: PDF pp. 1,4,5,6,7,8,9,10

The LLM, utility, function signature and outer selection rule remain fixed. The learned executable meta-optimizer produces subsequent optimization strategies, beyond improving target heuristics alone. On a new problem size, the learned meta-optimizer designs a corresponding heuristic.

## Learning to Share: Selective Memory for Efficient Parallel Agentic Systems

[Paper](https://proceedings.mlr.press/v306/fioresi26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/fioresi26a/fioresi26a.pdf) · [Project](https://joefioresi718.github.io/LTS_webpage/)

Authors: Joseph Fioresi; Parth Parag Kulkarni; Ashmal Vayani; Song Wang; Mubarak Shah

Venue: ICML 2026

Read version: ICML 2026 official publisher main PDF, pmlr-v306-fioresi26a

formal_publication_date: 2026-09-29; formal_publication_month: 2026-09

[Body](https://raw.githubusercontent.com/mlresearch/v306/main/assets/fioresi26a/fioresi26a.pdf)

[Venue](https://proceedings.mlr.press/v306/fioresi26a.html)

**Contribution**: Parallel-team steps are stored as (summary, raw output) key-value pairs; orchestrators inspect keys and request values only when needed. A learned controller projects frozen embeddings of the query, stored summaries and current input-summary-output into Qwen3-0.6B, emitting YES/NO admission decisions. Task outcomes and actual reuse train this experience-writing/transmission function. Controllerθ LoRA/projection parameters persist across training tasks. Each epoch resamples full parallel executions under currentθ, and the learnedθ is used on independent test/GAIA inputs. The shared bank is explicitly ephemeral per task and shared only among teams for that input; facts do not accumulate across independent inputs.

**Mechanism**: Parallel-team steps are stored as (summary, raw output) key-value pairs; orchestrators inspect keys and request values only when needed. A learned controller projects frozen embeddings of the query, stored summaries and current input-summary-output into Qwen3-0.6B, emitting YES/NO admission decisions. Task outcomes and actual reuse train this experience-writing/transmission function.

**Tasks, settings and metrics**: Only the 33 AssistantBench development tasks train/tune the controller; 181 held-out test tasks evaluate it. GAIA’s 165 validation tasks(53/86/26 across levels) never train it. G=5 independent full executions/question/epoch, 5 epochs and 10 trajectory reuses/epoch use AdamW, controller temperature 1.2 during training and argmax at evaluation. Qwen3-0.6B LoRA parameters (rank 16, α=16) and projections are trained; frozen base Qwen3-0.6B embeds inputs, on 1 H100. Default 3 teams each allow 30 steps. Agents use GPT-5.1 or Qwen3-32B; wall-clock includes tools, controller and aggregation.

**Principal results**: With GPT-5.1, AssistantBench improves 24.0→26.7%, runtime 1389→882s. GAIA improves 47.9→49.1%; Table 1 runtime 1005→781s differs from LTS 792s in Tables 2/4. With Qwen3-32B, GAIA improves 24.8→30.4%, runtime 1569→892s. Printed Table 1 reduction percentages do not consistently recompute from its seconds, so absolute times are retained as the primary comparison.

**Training and search budget**: Only the 33 AssistantBench development tasks train/tune the controller; 181 held-out test tasks evaluate it. GAIA’s 165 validation tasks(53/86/26 across levels) never train it. G=5 independent full executions/question/epoch, 5 epochs and 10 trajectory reuses/epoch use AdamW, controller temperature 1.2 during training and argmax at evaluation. Qwen3-0.6B LoRA parameters (rank 16, α=16) and projections are trained; frozen base Qwen3-0.6B embeds inputs, on 1 H100. Default 3 teams each allow 30 steps. Agents use GPT-5.1 or Qwen3-32B; wall-clock includes tools, controller and aggregation.

**Ablations and controls**: GAIA Table 4 full LTS gives 49.1%/792s/admitting 84.9% of steps; without usage shaping 47.7%/925s/89.5%, without sparsity 47.4%/983s/98.9%. Table 5 transfers the same unretrained controller to K=2/5/10 teams; at K=5 accuracy increases 25.4→31.6% and runtime 2034→1234s.

**Persistent improvement state**: Controllerθ LoRA/projection parameters persist across training tasks. Each epoch resamples full parallel executions under currentθ, and the learnedθ is used on independent test/GAIA inputs. The shared bank is explicitly ephemeral per task and shared only among teams for that input; facts do not accumulate across independent inputs.

**Inner loop**: Parallel-team steps are stored as (summary, raw output) key-value pairs; orchestrators inspect keys and request values only when needed. A learned controller projects frozen embeddings of the query, stored summaries and current input-summary-output into Qwen3-0.6B, emitting YES/NO admission decisions. Task outcomes and actual reuse train this experience-writing/transmission function.

**Cross-round feedback and outer-loop boundary**: Agents, tools, embeddings, base-controller weights and aggregation remain fixed; only the admission function is trained. Feedback improves experience selection/transmission on later independent inputs, without rewriting the optimizer orretaining all prior facts.

**Feedback and evaluator**: Each execution receives R=Ragg+λfirstRfirst withλfirst=1. G executions under the current controller for the same input yieldgroup-relative advantages. Admissions actually selected by anorchestrator with R>0 receive a usage bonus; YES probability adds a sparsity penalty. Selection/positive reward proxies utility without proving a memory item’s causal contribution.

**Evaluator access**: Each execution receives R=Ragg+λfirstRfirst withλfirst=1. G executions under the current controller for the same input yieldgroup-relative advantages. Admissions actually selected by anorchestrator with R>0 receive a usage bonus; YES probability adds a sparsity penalty. Selection/positive reward proxies utility without proving a memory item’s causal contribution.

**Acceptance rule**: Each execution receives R=Ragg+λfirstRfirst withλfirst=1. G executions under the current controller for the same input yieldgroup-relative advantages. Admissions actually selected by anorchestrator with R>0 receive a usage bonus; YES probability adds a sparsity penalty. Selection/positive reward proxies utility without proving a memory item’s causal contribution.

**Total-cost scope**: Only the 33 AssistantBench development tasks train/tune the controller; 181 held-out test tasks evaluate it. GAIA’s 165 validation tasks(53/86/26 across levels) never train it. G=5 independent full executions/question/epoch, 5 epochs and 10 trajectory reuses/epoch use AdamW, controller temperature 1.2 during training and argmax at evaluation. Qwen3-0.6B LoRA parameters (rank 16, α=16) and projections are trained; frozen base Qwen3-0.6B embeds inputs, on 1 H100. Default 3 teams each allow 30 steps. Agents use GPT-5.1 or Qwen3-32B; wall-clock includes tools, controller and aggregation. The cross-input reusable object is admission model θ, not a long-term cross-episode factual bank. The 33-task AssistantBench development set handles training/tuning. Independent evaluation repeats/confidence intervals and complete total training cost are unspecified; runtime and printed-percentage discrepancies across Tables 1/2 remain explicit. Usage rewards depend on selection/nonzero outcome, not individual-memory counterfactual verification. No external-code execution or reproduction is claimed.

**Comparison conditions and limitations**: The cross-input reusable object is admission model θ, not a long-term cross-episode factual bank. The 33-task AssistantBench development set handles training/tuning. Independent evaluation repeats/confidence intervals and complete total training cost are unspecified; runtime and printed-percentage discrepancies across Tables 1/2 remain explicit. Usage rewards depend on selection/nonzero outcome, not individual-memory counterfactual verification. No external-code execution or reproduction is claimed.

**Version note**: Read official proceedings body;revision day is unspecified. Publication precision:day.

**Sections and result tables**: PDF pp. 1,3,4,5,6,7,8,12

Agents, tools, embeddings, base-controller weights and aggregation remain fixed; only the admission function is trained. Feedback improves experience selection/transmission on later independent inputs, without rewriting the optimizer orretaining all prior facts.

## One-Way Policy Optimization for Self-Evolving LLMs

[Paper](https://proceedings.mlr.press/v306/yang26ay.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/yang26ay/yang26ay.pdf)

Authors: Shuo Yang; Jinda Lu; Kexin Huang; Chiyu Ma; Shaohang Wei; Yuyang Liu; Guoyin Wang; Jingren Zhou; Li Yuan

Venue: ICML 2026

Read version: ICML 2026 official publisher main PDF, pmlr-v306-yang26ay

formal_publication_date: 2026-09-29; formal_publication_month: 2026-09

[Body](https://raw.githubusercontent.com/mlresearch/v306/main/assets/yang26ay/yang26ay.pdf)

[Venue](https://proceedings.mlr.press/v306/yang26ay.html)

**Contribution**: A fixed verifier determines the advantage At direction. Reference probabilities on student-generated tokens define δt=sgn(At)log(πθ/πref). Weights wt=sg[clip(exp(-δt), εlow, εhigh)] multiply the PPO/DAPO surrogate: inferior-direction deviations amplify gradients, superior-direction deviations shrink them. The separate πold supplies importance ratios and is not the reference. At each stage, the best policy checkpoint selected on AIME24 is frozen as the next reference. Learned behavioral probabilities change the next stage’s inferior/superior classification and token-gradient magnitudes. The generic algorithm also describes refreshing every K steps; Section 5.3 empirically hard-swaps the stage-best checkpoint.

**Mechanism**: A fixed verifier determines the advantage At direction. Reference probabilities on student-generated tokens define δt=sgn(At)log(πθ/πref). Weights wt=sg[clip(exp(-δt), εlow, εhigh)] multiply the PPO/DAPO surrogate: inferior-direction deviations amplify gradients, superior-direction deviations shrink them. The separate πold supplies importance ratios and is not the reference.

**Tasks, settings and metrics**: DAPO-Math-17k trains Qwen2.5-Math7B at 8k context and Qwen3-8B at 20k. AdamW uses learning rate 1e-6, global batch 512 and vLLM. AIME24 monitors/selects checkpoints; AIME25/AMC use that same checkpoint. Pass@1 is estimated from 32 samples/problem as Average@32, with separate Pass@16 and GPQA/MMLU-Pro transfer.

**Principal results**: Main-table Qwen2.5 averages are 43.91/44.12% at best/convergence versus DAPO 40.56/42.83%; Qwen3 gives 51.90/50.74% versus DAPO 45.31/46.37%. In the distinct weak-prior experiment, OWPO reaches approximately 40% AIME24 in 4 stages and MOPD approximately 37% in 6; these are not averages over all benchmarks.

**Training and search budget**: DAPO-Math-17k trains Qwen2.5-Math7B at 8k context and Qwen3-8B at 20k. AdamW uses learning rate 1e-6, global batch 512 and vLLM. AIME24 monitors/selects checkpoints; AIME25/AMC use that same checkpoint. Pass@1 is estimated from 32 samples/problem as Average@32, with separate Pass@16 and GPQA/MMLU-Pro transfer.

**Ablations and controls**: Single-stage weak-prior controls remove directional asymmetry, GainLocking or AcceleratedAlignment, with the full method stronger. These controls are distinct from multi-stage reference-update gains. Theory is local first-order with πθ≈πold and importance ratio≈1, not a global equivalence for the full clipped objective.

**Persistent improvement state**: At each stage, the best policy checkpoint selected on AIME24 is frozen as the next reference. Learned behavioral probabilities change the next stage’s inferior/superior classification and token-gradient magnitudes. The generic algorithm also describes refreshing every K steps; Section 5.3 empirically hard-swaps the stage-best checkpoint.

**Inner loop**: A fixed verifier determines the advantage At direction. Reference probabilities on student-generated tokens define δt=sgn(At)log(πθ/πref). Weights wt=sg[clip(exp(-δt), εlow, εhigh)] multiply the PPO/DAPO surrogate: inferior-direction deviations amplify gradients, superior-direction deviations shrink them. The separate πold supplies importance ratios and is not the reference.

**Cross-round feedback and outer-loop boundary**: The verifier, training questions, loss and refresh rule remain fixed. Reference probabilities do not determine the sign of At; Nact decayingG→1 is a preset schedule. Across-stage policies and probability priors influence subsequent training weights, but no rewritten evaluator, experience program orfeedback-derived curriculum is established.

**Feedback and evaluator**: A mathematical verifier supplies sparse sequence rewards/advantages; the reference modulates token update magnitudes only. Main-table runs first obtain the best AIME24 DAPO checkpoint as a fixed reference, then reportAIME24-best and converged checkpoints. The separate iterative experiment starts from an approximately 30% AIME24 prior and selects each stage’s best as the next reference.

**Evaluator access**: A mathematical verifier supplies sparse sequence rewards/advantages; the reference modulates token update magnitudes only. Main-table runs first obtain the best AIME24 DAPO checkpoint as a fixed reference, then reportAIME24-best and converged checkpoints. The separate iterative experiment starts from an approximately 30% AIME24 prior and selects each stage’s best as the next reference.

**Acceptance rule**: A mathematical verifier supplies sparse sequence rewards/advantages; the reference modulates token update magnitudes only. Main-table runs first obtain the best AIME24 DAPO checkpoint as a fixed reference, then reportAIME24-best and converged checkpoints. The separate iterative experiment starts from an approximately 30% AIME24 prior and selects each stage’s best as the next reference.

**Total-cost scope**: DAPO-Math-17k trains Qwen2.5-Math7B at 8k context and Qwen3-8B at 20k. AdamW uses learning rate 1e-6, global batch 512 and vLLM. AIME24 monitors/selects checkpoints; AIME25/AMC use that same checkpoint. Pass@1 is estimated from 32 samples/problem as Average@32, with separate Pass@16 and GPQA/MMLU-Pro transfer. Reference probabilities change gradient weights, but scope beyond ordinary reference-snapshot stabilization must be judged from this mechanism. Refresh alone does not establish self-rewriting of the learning program. AIME24 is exposed during selection. Approximately 40%/4 stages does not establish matched total GPU time or globally monotonic improvement; complete cost and independent-run counts are unknown.

**Comparison conditions and limitations**: Reference probabilities change gradient weights, but scope beyond ordinary reference-snapshot stabilization must be judged from this mechanism. Refresh alone does not establish self-rewriting of the learning program. AIME24 is exposed during selection. Approximately 40%/4 stages does not establish matched total GPU time or globally monotonic improvement; complete cost and independent-run counts are unknown.

**Implementation scope**: The author Code entry is unknown.

**Version note**: Read official proceedings body;revision day is unspecified. Publication precision:day.

**Sections and result tables**: PDF pp. 1,3,4,6,7,8

The verifier, training questions, loss and refresh rule remain fixed. Reference probabilities do not determine the sign of At; Nact decayingG→1 is a preset schedule. Across-stage policies and probability priors influence subsequent training weights, but no rewritten evaluator, experience program orfeedback-derived curriculum is established.

## Better, Faster: Harnessing Self-Improvement in Large Reasoning Models

[Paper](https://proceedings.mlr.press/v306/zhong26c.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/zhong26c/zhong26c.pdf)

Authors: Qihuang Zhong; Liang Ding; Juhua Liu; Bo Du; Leszek Rutkowski; Dacheng Tao

Venue: ICML 2026

Read version: ICML 2026 official publisher main PDF, pmlr-v306-zhong26c

formal_publication_date: 2026-09-29; formal_publication_month: 2026-09

[Body](https://raw.githubusercontent.com/mlresearch/v306/main/assets/zhong26c/zhong26c.pdf)

[Venue](https://proceedings.mlr.press/v306/zhong26c.html)

**Contribution**: VeriExit finds a correct-answer mention inside an ultimately failed rationale, truncates later overthinking, inserts an exit prompt and resamples answers to salvage hard examples. InDiv filters repetition with spectrum/attention-weighted scores from the current model’s middle-layer hidden states. Correct concise trajectories train next-round SFT; correct/incorrect preferences support DPO. H-GRPO separately adds InDiv reward. Qwen2.5 models regenerate/filter trajectories under Mt-1, trainMt and continue for three rounds. Changed hidden representations also alter the next InDiv signal. Other backbones receive only one round because of budget limits, so multi-round improvement is not claimed for them.

**Mechanism**: VeriExit finds a correct-answer mention inside an ultimately failed rationale, truncates later overthinking, inserts an exit prompt and resamples answers to salvage hard examples. InDiv filters repetition with spectrum/attention-weighted scores from the current model’s middle-layer hidden states. Correct concise trajectories train next-round SFT; correct/incorrect preferences support DPO. H-GRPO separately adds InDiv reward.

**Tasks, settings and metrics**: Main tasks are MedQA/GSM8K, with ARC/CSQA/StrategyQA extensions. Qwen2.5-1.5B/3B/7B use T=3; Qwen3-1.7B/Phi3.5mini/Mistral7B/Llama3-8B use T=1. Each question uses K=10/J=5, sampling temperature 1.0, at most 2048 tokens and threshold -0.5; greedy evaluation uses temperature 0 and at most 4096 tokens. Baselines share synthesis budgets and original test sets. MedQA→GPQA and GSM8K→MedQA are additional OOD tests.

**Principal results**: Table 1 averages three Qwen2.5 models×two tasks: third-round HSIR-DPO scores 73.35% versus initial 62.45%, a 10.90pp gain, while outputs fall 1536→885 tokens, a 42.4% reduction. Third-round HSIR-SFT scores 71.33%/896 tokens. Separate H-GRPO scores 70.71%/710 tokens versus GRPO 69.17%/974 tokens and is not the three-round DPO setting.

**Training and search budget**: Main tasks are MedQA/GSM8K, with ARC/CSQA/StrategyQA extensions. Qwen2.5-1.5B/3B/7B use T=3; Qwen3-1.7B/Phi3.5mini/Mistral7B/Llama3-8B use T=1. Each question uses K=10/J=5, sampling temperature 1.0, at most 2048 tokens and threshold -0.5; greedy evaluation uses temperature 0 and at most 4096 tokens. Baselines share synthesis budgets and original test sets. MedQA→GPQA and GSM8K→MedQA are additional OOD tests.

**Ablations and controls**: For Qwen2.5-1.5B single-round SFT, full MedQA is 45.33%/1064 tokens and GSM8K 71.72%/1181. VeriExit-only gives 44.46%/1293 and 70.74%/1361; InDiv-only 42.66%/1260 and 71.34%/1256. These effects are compared separately with length filtering and answer-driven sampling.

**Persistent improvement state**: Qwen2.5 models regenerate/filter trajectories under Mt-1, trainMt and continue for three rounds. Changed hidden representations also alter the next InDiv signal. Other backbones receive only one round because of budget limits, so multi-round improvement is not claimed for them.

**Inner loop**: VeriExit finds a correct-answer mention inside an ultimately failed rationale, truncates later overthinking, inserts an exit prompt and resamples answers to salvage hard examples. InDiv filters repetition with spectrum/attention-weighted scores from the current model’s middle-layer hidden states. Correct concise trajectories train next-round SFT; correct/incorrect preferences support DPO. H-GRPO separately adds InDiv reward.

**Cross-round feedback and outer-loop boundary**: Questions, ground-truth answers, VeriExit rules, InDiv computation and optimizers remain fixed. Model parameters and the policy generating subsequent supervision change. DeepSeek-R1 initially supplies seed reasoning; later training is not free of external supervision.

**Feedback and evaluator**: Ground-truth final answers verify candidates. VeriExit defaults to matching target-answer text in intermediate reasoning. Successful candidates receive relative spectrum/attention InDiv scores and are filtered belowτ. A textual answer mention does not establish the correctness of all preceding steps.

**Evaluator access**: Ground-truth final answers verify candidates. VeriExit defaults to matching target-answer text in intermediate reasoning. Successful candidates receive relative spectrum/attention InDiv scores and are filtered belowτ. A textual answer mention does not establish the correctness of all preceding steps.

**Acceptance rule**: Ground-truth final answers verify candidates. VeriExit defaults to matching target-answer text in intermediate reasoning. Successful candidates receive relative spectrum/attention InDiv scores and are filtered belowτ. A textual answer mention does not establish the correctness of all preceding steps.

**Total-cost scope**: Main tasks are MedQA/GSM8K, with ARC/CSQA/StrategyQA extensions. Qwen2.5-1.5B/3B/7B use T=3; Qwen3-1.7B/Phi3.5mini/Mistral7B/Llama3-8B use T=1. Each question uses K=10/J=5, sampling temperature 1.0, at most 2048 tokens and threshold -0.5; greedy evaluation uses temperature 0 and at most 4096 tokens. Baselines share synthesis budgets and original test sets. MedQA→GPQA and GSM8K→MedQA are additional OOD tests. Known answers support final filtering and intermediate truncation; this is not unlabeled training. InDiv is a repetition proxy, not proof of faithful reasoning. Fewer tokens do not establish complete wall-clock/API savings; matched synthesis budgets do not remove representation-scoring/resampling overhead. Unreported independent-run uncertainty remains unknown. Cross-task OOD falls from 53.57 inround2 to 53.47 inround3, so not every metric is monotonic.

**Comparison conditions and limitations**: Known answers support final filtering and intermediate truncation; this is not unlabeled training. InDiv is a repetition proxy, not proof of faithful reasoning. Fewer tokens do not establish complete wall-clock/API savings; matched synthesis budgets do not remove representation-scoring/resampling overhead. Unreported independent-run uncertainty remains unknown. Cross-task OOD falls from 53.57 inround2 to 53.47 inround3, so not every metric is monotonic.

**Implementation scope**: The author Code entry is unknown.

**Version note**: Read official proceedings body;revision day is unspecified. Publication precision:day.

**Sections and result tables**: PDF pp. 1,4,5,6,7,8

Questions, ground-truth answers, VeriExit rules, InDiv computation and optimizers remain fixed. Model parameters and the policy generating subsequent supervision change. DeepSeek-R1 initially supplies seed reasoning; later training is not free of external supervision.

## Self-Improving Skill Learning for Robust Skill-based Meta-Reinforcement Learning

[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/b03289925195cbdb80970003cd1c168a-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/b03289925195cbdb80970003cd1c168a-Paper-Conference.pdf) · [Code](https://github.com/epsilog/SISL)

Authors: Sanghyeon Lee; Sangjun Bae; Yisak Park; Seungyul Han

Venue: ICLR 2026

Read version: ICLR 2026 official publisher main PDF, iclr-2026-b03289925195cbdb80970003cd1c168a

[Body](https://proceedings.iclr.cc/paper_files/paper/2026/file/b03289925195cbdb80970003cd1c168a-Paper-Conference.pdf)

[Venue](https://proceedings.iclr.cc/paper_files/paper/2026/hash/b03289925195cbdb80970003cd1c168a-Abstract-Conference.html)

**Contribution**: High-level πh exploits current skills while a decoupled πimp perturbs near the offline skill manifold. High-return trajectories enter persistent Bon, both guiding πimp and retraining skill encoder q, prior p and low-level πl. Skill refinement every Kiter resets πh. An online reward model assigns each offline trajectory its maximum predicted return across tasks for softmax prioritization; β mixes online/offline data according to average returns. The improvement policy, reward predictor, high-return online buffer and skill encoder/prior/executor update continually. New skills change later rollouts, and outcome feedback progressively cleans the training distribution, beyond one offline skill-training stage on fixed noisy data.

**Mechanism**: High-level πh exploits current skills while a decoupled πimp perturbs near the offline skill manifold. High-return trajectories enter persistent Bon, both guiding πimp and retraining skill encoder q, prior p and low-level πl. Skill refinement every Kiter resets πh. An online reward model assigns each offline trajectory its maximum predicted return across tasks for softmax prioritization; β mixes online/offline data according to average returns.

**Tasks, settings and metrics**: Kitchen/Office demonstrations use action noise σ0.1/0.2/0.3; Maze2D/AntMaze use σ0.5/1.0/1.5, plus expert data. Meta-training uses 10000 iterations for Kitchen/Office and 4000 for Maze2D/AntMaze; meta-testing uses 500 each. Kiter is 2000 for Kitchen/Office/AntMaze and 1000 for Maze2D. Each iteration assigns half the tasks to πh and half to πimp, matching SiMPL sampling/update counts. Results are mean ± std over 5 seeds.

**Principal results**: Final Kitchen σ0.3 return is 3.48±0.07 versus SiMPL 0.81±0.25; Office σ0.3 is 1.68±0.15 versus 0.11±0.04; Maze2D σ1.5 is 0.99±0.02 versus 0.68±0.06; AntMaze σ1.5 is 0.41±0.01 versus 0.27±0.05. Kitchen/Office reward 1 per completed subtask, so returns are not percentage success rates; maze reward 1 at the goal makes return a success rate.

**Training and search budget**: Kitchen/Office demonstrations use action noise σ0.1/0.2/0.3; Maze2D/AntMaze use σ0.5/1.0/1.5, plus expert data. Meta-training uses 10000 iterations for Kitchen/Office and 4000 for Maze2D/AntMaze; meta-testing uses 500 each. Kiter is 2000 for Kitchen/Office/AntMaze and 1000 for Maze2D. Each iteration assigns half the tasks to πh and half to πimp, matching SiMPL sampling/update counts. Results are mean ± std over 5 seeds.

**Ablations and controls**: Removing Boff, Bon, offline prioritization or πimp reduces performance. Temperature T=0.1 overconcentrates and T=2.0 weakens prioritization; Kitchen T=1.0/Maze2D T=0.5 work better. Resetting πh after skill retraining causes periodic performance dips, rather than monotonic improvement each iteration.

**Persistent improvement state**: The improvement policy, reward predictor, high-return online buffer and skill encoder/prior/executor update continually. New skills change later rollouts, and outcome feedback progressively cleans the training distribution, beyond one offline skill-training stage on fixed noisy data.

**Inner loop**: High-level πh exploits current skills while a decoupled πimp perturbs near the offline skill manifold. High-return trajectories enter persistent Bon, both guiding πimp and retraining skill encoder q, prior p and low-level πl. Skill refinement every Kiter resets πh. An online reward model assigns each offline trajectory its maximum predicted return across tasks for softmax prioritization; β mixes online/offline data according to average returns.

**Cross-round feedback and outer-loop boundary**: Environment rewards, SPiRL skill objectives, prioritization/mixing rules and phase-update driver remain fixed. Meta-testing freezes low-level skills and adapts only the high-level policy with new interactions; this is not zero-shot adaptation orcontinued test-time low-level self-improvement.

**Feedback and evaluator**: Actual environment rewards train task-specific reward models. Each offline trajectory receives the maximum predicted discounted return across training tasks. Bon retains high-return trajectories and Bimp all improvement-policy trajectories. Maximum-return relabeling estimates task relevance rather than observed counterfactual offline rewards.

**Evaluator access**: Actual environment rewards train task-specific reward models. Each offline trajectory receives the maximum predicted discounted return across training tasks. Bon retains high-return trajectories and Bimp all improvement-policy trajectories. Maximum-return relabeling estimates task relevance rather than observed counterfactual offline rewards.

**Acceptance rule**: Actual environment rewards train task-specific reward models. Each offline trajectory receives the maximum predicted discounted return across training tasks. Bon retains high-return trajectories and Bimp all improvement-policy trajectories. Maximum-return relabeling estimates task relevance rather than observed counterfactual offline rewards.

**Independent replication unit**: 5 random seeds,mean ± std

**Total-cost scope**: Kitchen/Office demonstrations use action noise σ0.1/0.2/0.3; Maze2D/AntMaze use σ0.5/1.0/1.5, plus expert data. Meta-training uses 10000 iterations for Kitchen/Office and 4000 for Maze2D/AntMaze; meta-testing uses 500 each. Kiter is 2000 for Kitchen/Office/AntMaze and 1000 for Maze2D. Each iteration assigns half the tasks to πh and half to πimp, matching SiMPL sampling/update counts. Results are mean ± std over 5 seeds. Matched samples/update counts still incur approximately 16% more training time per iteration, mainly for skill/reward models. Meta-testing still needs fine-tuning. Similar subtask semantics and simple reward scales support maximum-return relabeling; complex heterogeneous rewards require separate validation. Data licenses, fixed split files and total GPU hours are unknown.

**Comparison conditions and limitations**: Matched samples/update counts still incur approximately 16% more training time per iteration, mainly for skill/reward models. Meta-testing still needs fine-tuning. Similar subtask semantics and simple reward scales support maximum-return relabeling; complex heterogeneous rewards require separate validation. Data licenses, fixed split files and total GPU hours are unknown.

**Implementation scope**:  An author-associated entry is established; a fixed-revision source archive is unavailable.

**Version note**: Read official proceedings body;revision day is unspecified. Publication precision:year.

**Sections and result tables**: PDF pp. 1,4,5,6,7,8,9,10

Environment rewards, SPiRL skill objectives, prioritization/mixing rules and phase-update driver remain fixed. Meta-testing freezes low-level skills and adapts only the high-level policy with new interactions; this is not zero-shot adaptation orcontinued test-time low-level self-improvement.

