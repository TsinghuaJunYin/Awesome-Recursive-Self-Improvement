# Awesome Recursive Self-Improvement

Research on model and data evolution, persistent skills and experience, editable code and optimizers, scientific search, and evaluators and failure mechanisms. Track the artifact, proposer, retained state, independent tests and total cost. Distinguish better task artifacts, stronger improvement methods and sustained gains across rounds; frozen controls, external acceptance tests, feedback access and full cost define the claims.  

[Research questions](docs/evaluation-designs.md) · [Recursive mechanisms](docs/mechanism-comparison.md) · [Evaluator reliability](docs/verification-comparison.md) · [Transfer and cost](docs/transfer-cost-comparison.md) · [Evaluation access](docs/evaluation-access.md) · [Development](docs/development.md) · [Datasets and budgets](docs/benchmarks.md) · [Paper analyses](docs/paper-notes.md) · [Timeline](docs/timeline.md) · [Author implementations](docs/implementation.md) · [Versions and resources](docs/resources.md) · [Persistent-artifact comparison](docs/persistent-artifact-comparison.md) · [Web page](awesome.html) · [JSON](data/papers.json) · [CSV](data/papers.csv)


[![Co-evolve memory contents and memory architectures](assets/figures/pmlr-v306-zhang26fa-fig-02.png)](assets/figures/pmlr-v306-zhang26fa-fig-02.png)

**Co-evolve memory contents and memory architectures.** MemEvolve defines an editable space through Encode, Store, Retrieve and Manage. Inner loops accumulate experience; outer loops diagnose and redesign architectures using performance, cost and latency. The complete framework retains candidate selection, Pareto ranking and diagnosis/design loops. Account for task execution, candidate evaluation and offline architecture search separately.

Figure 2 · Guibin Zhang et al. · [Paper](https://proceedings.mlr.press/v306/zhang26fa.html) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)


**Research resources:** [Data and metrics](#data-and-metrics) · [Author code and resources](#code-and-resources) · [Figure credits](docs/figure-credits.md)

## News

- **2026-12-12**: Added learned memory-maintenance/admission procedures, skill curricula, meta-optimizers, graph states and executable specifications. Compare bank resets, improver state, validation access and reference-confidence reweighting. [Mechanisms and protocols](docs/learned-improvement-procedures.md).

- **2026-12-12**: Added joint process supervision, task–expert coevolution, verified self-play, learned memory management and persistent-experience failure studies. Distinguish continuous weights from round-wise retraining, target-period adaptation feedback and semantic memory interventions. [Methods and protocols](docs/self-improvement-controls.md).

- **2026-12-12**: Added self-play opponents, competence-driven curricula, procedural-memory distillation and iterative continuations. Compare role updates, difficulty sampling, bank maintenance and subsequent training distributions, with an expanded timeline and mechanism/cost/evaluation tables. [Mechanisms and protocols](docs/co-evolving-supervision.md).

- **2026-12-12**: Added cross-episode skill governance, proactive retrieval, dual-granularity skills, trustworthy memory updates and skill lifecycles. Compare support gates, local retrieval interventions and online maintenance costs, with factual-memory safety evaluation listed separately. [Mechanisms and protocols](docs/continual-skill-governance.md).

- **2026-12-12**: Added eleven studies of persistent skill programs, generative/utility-based memory, experience principles and online budgets. The comparison separates library/policy training, verified writes, cross-task state updates and complete module token costs. [Methods and protocols](docs/skill-memory-feedback-loops.md).

- **2026-12-12**: Added Metaⁿ’s fixed-Ω, layer-stack and trace-inheritance mechanisms. Dataset/protocol cards distinguish component resets, feedback access, read revisions and proceedings dates. [Datasets and protocols](docs/dataset-protocols.md).

- **2026-12-12**: Added nine comparisons of memory-program search, persistent playbooks, team populations and evolved constitutions. The method and protocol guide separates complete-search repetitions, deployments, task order and whole-workflow expense. [Methods and protocols](docs/persistent-artifact-comparison.md).

- **2026-12-08**: Organized 131 papers and 70 author Code entries, adding navigation by improved object, cross-round feedback, evaluation access and negative results.

## Contents

- [Research Insights](#research-insights)
- [Papers](#papers)
- [Datasets and metrics](docs/benchmarks.md)
- [Methods and development](docs/development.md)
- [Resources](docs/resources.md)

## Research Insights

### 1. Evolution targets: distinguish programs, rules and search stages

- **Memory programs and candidate budgets.** [MemEvolve](https://proceedings.mlr.press/v306/zhang26fa.html) Unifies 12 memory methods through Encode/Store/Retrieve/Manage. Each inner-loop candidate accumulates a fresh bank; outer-loop Pareto ranking over performance, cost and latency and diagnostic redesign evolve the interfaces. Controls include module freezing, random/greedy search, repeated trials, longer evolution and fixed-architecture transfer across tasks, models and frameworks. Kimi-K2 WebWalkerQA rises from 52.35 to 69.41, a 17.06-percentage-point difference. GAIA per-task API cost is $0.085 versus $0.086 and latency is 693.33 versus 505.46 seconds; offline design search is additional. Each inner-loop bank resets; fixed-architecture transfer still permits target-stream content updates. The main protocol counts 60 trajectories including 20 reused tasks, while the appendix counts 40 new tasks per round. GAIA evolution uses Level-1 and TaskCraft, preserving exposure to GAIA. Greedy search tests eight replacements per round against three whole-system offspring. Per-task API expense covers task execution; full search cost is additional; latency can increase.


[![Track executable memory programs through version trees](assets/figures/2026.emnlp-main.1364-fig-02.png)](assets/figures/2026.emnlp-main.1364-fig-02.png)

**Track executable memory programs through version trees.** MemPro connects memory construction/retrieval with an executable version tree. The evolving agent selects versions from logs, expands code and evaluates descendants while retaining improved and degraded branches. Compare program edits, log feedback, inheritance and candidate budgets before independent-task acceptance.

Figure 2 · Qingshan Liu et al. · [Paper](https://aclanthology.org/2026.emnlp-main.1364/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **Offline search and deployment repetitions.** [ALMA](https://arxiv.org/abs/2602.07755) A meta-agent samples executable memory designs from an archive, diagnoses behavior, programs candidates and repairs runtime errors up to three times. Search covers submodule databases and general read/update orchestration. Static collection/deployment protocols select designs; fixed-design backbone transfer and distribution transfer with content updates are evaluated separately. After 70 seen ALFWorld collection tasks, dynamic deployment on unseen tasks reaches 84.1% success. Mini Baba gives 33.3 versus 38.0 for Cheatsheet. The stated $0.09 covers memory construction/retrieval. Architecture search is offline on a presplit learning set. SE over three deployments describes deployment variation, with complete independent searches a separate replication unit. Mini Baba gives 33.3 below Cheatsheet 38.0. The $0.09 memory cost covers construction/retrieval; meta-search and actor execution are additional. Sandboxing and human supervision provide operational controls; formal safety requires explicit specifications and proofs.

- **Version trees and question/history partitions.** [MemPro](https://aclanthology.org/2026.emnlp-main.1364/) Executable construction, retrieval, integration and answering programs and prompts form nodes in a version tree. Training-subset logs guide parent selection; EDIT/DEBUG/TERMINATE expands and evaluates child versions on training data. Controls remove code, use a chain, restrict evolution to one round or one edit, and transfer a fixed evolved program across executors. A fixed evolved program transfers across executor models. Inference-token accounting covers task execution; offline evolution is additional. LoCoMo implementation aggregates individual QAs; the relation between table values and the category-mean weighting note remains unclear. GEPA matches optimizer, iteration and evolution-question access. Main-table results combine reruns and cited results. Task-inference cost covers deployment; offline evolution is additional. Multiple contexts of one question share their source; disjoint LoCoMo questions can share histories. The Table 1 category-mean note and displayed values leave weighting unclear; current code aggregates individual QAs. Aggregate gains leave per-category performance and program safety as separate tests.

- **Static rules and environmental selection.** [Evolved Constitutions](https://proceedings.mlr.press/v306/kumar26f.html) Six agents in two teams collect resources and build in a partially visible 6×6 world. OpenEvolve uses three islands, MAP-Elites and rule crossover/mutation to optimize natural-language constitutions. Evolved rules give S=.556±.008 and 91% productivity, versus HHH .249 and 30%. Survival is 33% in both conditions. The elimination rule imposes the 33% survival ceiling. Fitness weights encode design choices. One-shot constitutions use another meta-model; the finite grid limits conclusions about real-world normative optimality. This is a related comparison of static action-rule search under a fixed external optimizer. Match search budgets and reset policies when comparing it with evolving memory procedures or editable improvers.

### 2. Memory and skills: distinguish assets, entries and learned maintenance

- **Asset creation and experience retrieval.** [Mem2Evolve](https://aclanthology.org/2026.acl-long.952/) Stores expert/tool assets separately from successful/failed experiences. Experience guides on-demand creation, unit-test repair and cross-task reuse; task-execution LLM parameters remain fixed. Eight benchmarks retain their own pass@1, success, exact-match and TravelPlanner five-metric average, followed by an equal-weight benchmark macro-average. Cold start and prestored experience are separate comparisons. The cold-start main table and prestored-memory experiments in Section 5 use different initial information. Expanding the tool set changes capabilities alongside retrieval. LLM-generated tests are development checks; external correctness and whole-workflow efficiency at a matched total budget need separate evaluation. The project entry provides a research website; implementation coverage follows the available source inventory.


[![Separate capability-asset expansion from experience distillation](assets/figures/2026.acl-long.952-fig-02.png)](assets/figures/2026.acl-long.952-fig-02.png)

**Separate capability-asset expansion from experience distillation.** Mem2Evolve pairs planning, asset recruitment and execution in forward inference with experience/asset maintenance in backward evolution. The complete diagram retains Experience Memory, Asset Memory, tool/agent creation and unit-test repair. Compare fixed weights, initial experience and full creation budgets separately.

Figure 2 · Zihao Cheng et al. · [Paper](https://aclanthology.org/2026.acl-long.952/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **Within-task experience and cross-task use.** [ReasoningBank](https://arxiv.org/abs/2509.25140) Extracts titles, descriptions and strategy text from self-judged successful and failed trajectories and retrieves them into system instructions. MaTTS compares multiple experiences of the same task to distill memory for subsequent tasks. Gemini-2.5-flash success on 684 WebArena tasks is 40.5 with the base policy, 48.8 with ReasoningBank and 51.8 with MaTTS. Parallel MaTTS uses k=5; final evaluation remains pass@1. WebArena Table 1 covers 684 tasks across five subsets, reporting success and interaction steps. Parallel MaTTS uses k=5 with final pass@1. Gemini-2.5-flash success is 40.5/48.8/51.8 for base policy/ReasoningBank/with MaTTS. Extra same-task trajectories, judging, extraction and later tests require separate cost accounts. Self-judgment uses tasks and trajectories; benchmark evaluators score final outcomes. The read body is author v2; conference identity comes from the official ICLR2026 directory and corresponding record.

- **Entry updates and execution feedback.** [ACE](https://arxiv.org/abs/2510.04618) Generator produces trajectories, Reflector distills successful/failed experience, and Curator proposes entry-level deltas merged deterministically. Grow-and-refine uses semantic embeddings to deduplicate proactively or after overflow. Task-model weights stay fixed; the main three roles use the same non-thinking DeepSeek V3.1, controlling for transfer from a stronger teacher. AppWorld four-column mean is 42.4 at baseline, 59.4/57.2 offline with GT supplied/withheld, and 56.1/59.5 for pure/warmed online adaptation. Offline adaptation latency versus GEPA is 53,898→9,517 seconds; the GPT-5.1 backend cache study gives 91.8% input hits. Effective task feedback is necessary; purely adversarial reflection can underperform baseline. The GT-withheld setting retains execution feedback. Adaptation latency and rollout savings cover a different scope from total online task expense. Cache prices depend on deployment. Structured entries and counters make changes auditable while strategy validity needs behavioral tests.


[![Connect experience acquisition, adaptation and refinement](assets/figures/2026.findings-acl.829-fig-02.png)](assets/figures/2026.findings-acl.829-fig-02.png)

**Connect experience acquisition, adaptation and refinement.** ReMe extracts experience from past trajectories, retrieves and adapts it for new tasks, then adds useful insights and removes low-utility entries. The complete framework retains trajectory/key-point extraction, success/failure/comparison strategies and entry records. Test experience semantics, maintenance cost and behavioural gains on matched initial task streams.

Figure 2 · Zouying Cao et al. · [Paper](https://aclanthology.org/2026.findings-acl.829/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **Bank resets and maintenance functions.** [Memory-R2](https://neurips.cc/virtual/2026/poster/152449) learns shared extractor/manager parameters, retains M across sessions within each global trajectory, and starts local rerollouts from the same predecessor M. [Learning to Share](https://proceedings.mlr.press/v306/fioresi26a.html) rebuilds its shared bank per input; the learned admission controller θ persists across independent inputs. Freeze θ and standardize the initial bank separately under matched task distributions and budgets to locate contributions from the learned maintenance function and currently available experience.

### 3. Execution and cost: record ordering, actions and complete expense

- **Shared populations and complete searches.** [EvoMAS](https://proceedings.mlr.press/v306/hu26bg.html) A meta-model selects components, mutates one component type, inherits topology, crosses attributes and organizes trajectory experience. A proxy LLM judge and expense penalty select configurations. Claude3.5 scores 42.7 on SWE-Verified versus 33.6 for the loop baseline at about 29M tokens; best-of-10 reaches 37.8 using about 40M. Cross-query order and shared state affect results. Fixed Claude3.5 scores 44.5 on BBEH versus EvoAgent 48.2; fixed Qwen480B scores 57.6 on SWE-Lite versus 52.9 for dynamic assignment. A 29M-token run is a substantial search/execution budget.

- **Counterfactual plans and actual latency.** [EvoCF](https://proceedings.mlr.press/v306/chi26b.html) Cross-trial transfer memory retains observations, joint actions, effects, preconditions and failure notes. SwapAgent, insertion, deletion and object changes generate counterfactual plans ranked using observed successors and retrieved rules; plan ranking uses observed transitions and retrieved rules. Two-agent SR is 0.84 versus LLaMAR 0.72, with 18.69 versus 20.63 steps. Four-agent SR/balance is 0.82/0.74 versus three-agent 0.87/0.81. Total time and tokens are 269.76 seconds/47.82K versus 166.43 seconds/35.65K. Fewer steps can take more time. Retrieval K=10 lowers success to 0.82. Cross-trial memory and run order affect generalization; limited rule-transfer cases constrain broad transfer claims. Total and per-module token counts use different denominators. The reported protocol defines cross-trial memory and rule transfer. Comparisons across independently sampled tasks require an explicit, fixed memory-retention scope.

- **Online modules and cross-task amortization.** [The budget study](https://aclanthology.org/2026.emnlp-main.1657/) counts actor input/output, workflow induction, skill synthesis, retrieval and verification. Keep weighted success across 655 WebArena tasks, three-run Any/All and WorkArena 33 types×3 seeds distinct; the WorkArena results use Qwen3.6-27B. Ten-step augmented versus fifteen-step plain agents approximates budget control. Compare online-module expense alongside per-task cost distributions and cross-task amortization conditions.


[![Read interaction steps and success under one budget](assets/figures/2026.emnlp-main.1657-fig-02.png)](assets/figures/2026.emnlp-main.1657-fig-02.png)

**Read interaction steps and success under one budget.** The complete budget-study panels show Reddit/Gemini 3 Flash success rates and total K-tokens per task, with AWM spending marked in orange. Separate steps, actor input/output and auxiliary costs when comparing longer baseline interactions with online augmentation.

Figure 2 · Sina Hajimiri et al. · [Paper](https://aclanthology.org/2026.emnlp-main.1657/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **Paired interventions on retrieval decisions.** [PROACTAGENT](https://aclanthology.org/2026.findings-emnlp.775/) creates retrieval-enabled/retrieval-skipped continuations from the same prefix and learns retrieval timing through reward/step differences while maintaining fact, episodic and success/failure/comparison banks. The intervention targets the selected retrieval point. Report task success, step rewards, the 32B extractor and uncapped-bank expense separately.


[![Inspect retrieval decisions on matched-prefix branches](assets/figures/2026.findings-emnlp.775-fig-02.png)](assets/figures/2026.findings-emnlp.775-fig-02.png)

**Inspect retrieval decisions on matched-prefix branches.** PROACTAGENT connects interaction, experience accumulation and policy optimization with typed factual, episodic and skill stores. Retrieval/no-retrieval continuations share a prefix; outcome and efficiency gaps provide process rewards. Retain intervention positions, query counts, experience size and extra teacher costs.

Figure 2 · Yuxuan Cai et al. · [Paper](https://aclanthology.org/2026.findings-emnlp.775/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

### 4. Improvers and transfer: locate inherited content through component resets

- **Task code and modification methods.** [Hyperagents](https://arxiv.org/abs/2603.19461) places the task and meta-agent in one editable program. Crossed resets of both components and a frozen transferred meta-agent generating 50 task agents separate inherited task code from inherited modification methods. Five source searches provide run-level repetition; retain the descendant-growth rule used to select source checkpoints.


[![Read inherited designs through complete cross-framework panels](assets/figures/pmlr-v306-zhang26fa-fig-03.png)](assets/figures/pmlr-v306-zhang26fa-fig-03.png)

**Read inherited designs through complete cross-framework panels.** MemEvolve Figure 3 transfers a TaskCraft-evolved memory system to OWL-Workforce and CK-Pro. Both panels retain per-task Pass@1 and original gain annotations. Both axes start at 40; read gains using the original percent notation. Control frozen architecture transfer separately from experience accumulated on the target task stream.

Figure 3 · Guibin Zhang et al. · [Paper](https://proceedings.mlr.press/v306/zhang26fa.html) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **Layer stacks, trace inheritance and fixed Ω.** [Metaⁿ](https://arxiv.org/abs/2608.24735) uses fixed Ω to read cross-task traces and existing code and produce preprocessors and helper libraries. A wrapper passes context and merges libraries. Compare archive-best with best single chain while fixing trace inheritance, search budget and stopping rules. Consolidation retains frozen historical traces; measure execution on new tasks separately, and preserve regressions and recoveries in depth curves.

- **Self-invoked optimizers and skill retraining.** [MoH](https://proceedings.iclr.cc/paper_files/paper/2026/hash/c1e67cde895c3c91edb43569ad0df260-Abstract-Conference.html) uses the selected executable meta-optimizer for the next self-invocation. [SISL](https://proceedings.iclr.cc/paper_files/paper/2026/hash/b03289925195cbdb80970003cd1c168a-Abstract-Conference.html) retrains its skill encoder, prior and low-level policy from progressively improved trajectories, then resets the high-level policy. Cross resets of the improver, skills and data pool, charging proposal, execution, filtering and retraining for complete stages. SISL freezes low-level skills and adapts the high-level policy at meta-test; transfer comparisons should preserve that adaptation budget.

### 5. Feedback and curricula: trace the state used by the next round

- **Training feedback and skill admission.** [EVOCHAMBER](https://arxiv.org/abs/2605.11136) updates individual, team and population state from each task reward for use on the next task. [SkillRL](https://arxiv.org/abs/2602.08234) expands skills from validation failures; [SCOPE](https://arxiv.org/abs/2605.31433) constructs curricula with a frozen initial Judge and external documents. Match feedback access, task order, teacher capability and total calls, then test persistent gains through independent tasks or frozen transfer.

  [MSCE](https://aclanthology.org/2026.findings-emnlp.1637/) requires support from at least two different episodes, v_min=0.1 and gain/support/stability gates before crystallizing experience into provenance-linked skills with reliability. Fix task streams and backbones, then distinguish structural checks, later task outcomes and continued target-domain evolution. Shrunken skill-enabled/skill-removed means provide heuristic gain estimates; paired replay can further test attribution.


[![Close the loop between evidence, policy induction and skill admission](assets/figures/2026.findings-emnlp.1637-fig-01.png)](assets/figures/2026.findings-emnlp.1637-fig-01.png)

**Close the loop between evidence, policy induction and skill admission.** MSCE normalizes interactions into L1 traces, induces L2 policies and L3 environmental cognition, then uses support/gain/stability gates to crystallize lifecycle-managed skills. Retain terminal feedback and local-reflection backfilling while comparing admission gates, task order and subsequent validation.

Figure 1 · Bo Tang et al. · [Paper](https://aclanthology.org/2026.findings-emnlp.1637/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **Self-play and frozen opponents.** [SPIRAL](https://arxiv.org/abs/2506.24119) and [MARSHAL](https://arxiv.org/abs/2510.15414) update shared role policies, changing subsequent opponents or partners. Compare self-play, frozen opponents and historical policy pools with fixed games, backbones and total interaction budgets. Retain game/role advantage normalization and report training-game scores separately from out-of-domain reasoning transfer.


[![Track self-play question pools and synchronized role updates](assets/figures/2026.emnlp-main.1734-fig-02.png)](assets/figures/2026.emnlp-main.1734-fig-02.png)

**Track self-play question pools and synchronized role updates.** MAE retains Proposer, Solver, Judge and the maintained question pool in complete paired panels. Quality filtering and difficulty estimates shape later samples; role-specific advantages precede synchronized shared-model updates. Preserve filtering and judging calls when comparing self-play, frozen roles and historical policy pools.

Figure 2 · Yixing Chen et al. · [Paper](https://aclanthology.org/2026.emnlp-main.1734/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **Competence-driven sampling.** [VideoCuRL](https://aclanthology.org/2026.acl-long.953/) expands a difficulty wavefront using reward EMAs; [AdaC-GRPO](https://aclanthology.org/2026.findings-emnlp.2255/) selects a ZPD group using current correctness. Compare fixed sampling, predefined curricula and feedback-driven curricula with identical pools and total rollout budgets. Account for dynamic tests, offline difficulty scores and repeated exposure separately, then test whether competence changes explain subsequent selection and held-out gains.


[![Drive two-dimensional difficulty curricula with competence feedback](assets/figures/2026.acl-long.953-fig-02.png)](assets/figures/2026.acl-long.953-fig-02.png)

**Drive two-dimensional difficulty curricula with competence feedback.** VideoCuRL separates visual-temporal and cognitive difficulty, advances a competence-driven wavefront on a two-dimensional grid, and uses dynamic sparse KL with structured revisiting. Retain difficulty proxies, batch selection and training loops while matching sample pools, rollouts and repeat-access costs.

Figure 2 · Hongbo Jin et al. · [Paper](https://aclanthology.org/2026.acl-long.953/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **Retrained parameters and accumulated problem pools.** [PSV](https://proceedings.mlr.press/v306/wilf26a.html) retrains its solver from θ0 each round while expanding verified specifications/data and updating proposer context. Reset the problem pool, proposer history and solver parameters separately when comparing continuous weight learning. Charge full training rounds and identify which accumulated states actually alter subsequent supervision.

### 6. Attribution and evaluation: cross retained state with feedback access

- **Library evolution and student learning.** [HASP](https://aclanthology.org/2026.emnlp-main.2086/) reports 59.3 for fixed-library RS and 60.3 for evolving-library RS; fixed-library OPD reaches 62.5 versus 56.7 with evolution. Treat library updates, teacher intervention and training objectives as separate axes, matching data access, validation and total expense to test when combinations help.


[![Separate program interventions, policy training and library updates](assets/figures/2026.emnlp-main.2086-fig-02.png)](assets/figures/2026.emnlp-main.2086-fig-02.png)

**Separate program interventions, policy training and library updates.** HASP retains Program Function action replacement/context injection and sends timing, mode, correctness and outcome signals to policy internalization and library evolution. Freeze libraries, policy training and teacher interventions separately before comparing combinations under matched data and budgets.

Figure 2 · Hongjun Liu et al. · [Paper](https://aclanthology.org/2026.emnlp-main.2086/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **Dynamic experience banks and policy updates.** [PMD](https://arxiv.org/abs/2607.01480v1) retains problem-level experience, insights and a cross-problem behavior bank, distilling a memory-conditioned teacher into its student. [SGCD](https://aclanthology.org/2026.findings-emnlp.1566/) generates later training continuations from the updated policy's failure states. Dynamic/frozen banks crossed with updating/frozen policies separate contributions from memory quality, learning feedback and distribution change. Control teacher refresh, behavior abstraction and generation/filtering budgets, and evaluate the final student separately from an online memory-augmented system.

- **Adaptation periods and independent final evaluation.** [AlphaAgentEvo](https://proceedings.iclr.cc/paper_files/paper/2026/hash/741aab8b41a2987867acc9939ad50383-Abstract-Conference.html) continues revising individual alphas using target-period backtests. [CoNL](https://proceedings.mlr.press/v306/sui26a.html) trains generation and evaluation roles through shared-model peer judgments and includes benchmark test-time training. Specify access to target-period data, test questions, tuning and checkpoint selection separately. Evaluate transfer on independent tasks after freezing the policy, and report adaptation-period gains separately from new-task performance.

- **Experience semantics and format interventions.** [Faithfulness](https://proceedings.mlr.press/v306/zhao26aw.html) distinguishes removing an experience section from retaining formatting while corrupting or replacing content. Combine these controls with actual online memory streams to test contributions from experience semantics, context structure and other conditions. Fix task streams and initial states, and evaluate raw trajectories separately from condensed experience.

- **Reference refresh and optimization controls.** [OWPO](https://proceedings.mlr.press/v306/yang26ay.html) uses reference confidence probabilities to determine reweighting regions and gradient magnitudes; π_old independently supplies importance ratios, while a fixed verifier determines the advantage direction. The main table uses a fixed DAPO reference selected on AIME24. A separate weak-prior experiment freezes each stage’s AIME24-best checkpoint as the next reference. Treat this as a related optimization mechanism: control fixed/refreshed references, checkpoint-selection access and total stage budgets separately before comparing with explicit experience or skill-program updates.

## Data and metrics

[Tasks and metrics](docs/benchmarks.md) · [Per-paper protocols](docs/dataset-protocols.md) · [Protocol JSON](data/protocols.json) · [Protocol CSV](data/protocols.csv) · [Paper JSON](data/papers.json) · [Paper CSV](data/papers.csv)

Read protocols and results by task, sampling unit, teacher information, metric aggregation and complete budget.


[![Read Agent and Step accuracy separately as memory fills](assets/figures/2026.findings-acl.98-fig-03.png)](assets/figures/2026.findings-acl.98-fig-03.png)

**Read Agent and Step accuracy separately as memory fills.** ERRORPROBE Figure 3 plots dual-axis learning curves against the data fraction used to populate memory. Agent Accuracy uses the red left axis; Step Accuracy uses the blue right axis. Preserve both axis ranges and pair agent/step attribution metrics with data fractions and out-of-domain evaluation.

Figure 3 · Jiazheng Li et al. · [Paper](https://aclanthology.org/2026.findings-acl.98/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

## Code and resources

[Author implementations](docs/implementation.md) · [Persistent artifact comparison](docs/persistent-artifact-comparison.md) · [Resources and access](docs/resources.md) · [Figure credits](docs/figure-credits.md)

## Papers

Technical sections follow descending stated dates;classics follow a historical route. Date bases and versions are recorded separately.

### Classics and earlier representatives

- **[2003-09-25 · arxiv_first_submission][Gödel Machines] Goedel Machines: Self-Referential Universal Problem Solvers Making Provably Optimal Self-Improvements** [arXiv 2003] [Paper](https://arxiv.org/abs/cs/0309048) · [PDF](https://arxiv.org/pdf/cs/0309048v5)
  Encodes utility, hardware, and initial software as axioms. It switches only after proving that executing a self-modification now is preferable to continuing the search; the proof searcher itself can also be rewritten.

- **[2022-03-28 · arxiv_first_submission][STaR] STaR: Bootstrapping Reasoning With Reasoning** [NeurIPS 2022] [Paper](https://arxiv.org/abs/2203.14465) · [PDF](https://arxiv.org/pdf/2203.14465v2) · [Code](https://github.com/ezelikman/STaR)
  A small set of reasoning examples guides generation, followed by filtering against known answers. For failed questions, the correct answer is supplied to elicit a rationalization, and that hint is removed before training. Each round fine-tunes from the original pretrained weights.

- **[2023-03-20 · arxiv_first_submission][Reflexion] Reflexion: Language Agents with Verbal Reinforcement Learning** [NeurIPS 2023] [Paper](https://arxiv.org/abs/2303.11366) · [PDF](https://arxiv.org/pdf/2303.11366v4) · [Code](https://github.com/noahshinn/reflexion)
  Actor, Evaluator, and Self-Reflection convert trial-and-error feedback into verbal experience placed in the context of subsequent attempts. Model weights remain frozen, and memory typically retains only 1–3 entries.

- **[2023-05-25 · arxiv_first_submission][Voyager] Voyager: An Open-Ended Embodied Agent with Large Language Models** [TMLR 2024] [Paper](https://arxiv.org/abs/2305.16291) · [PDF](https://arxiv.org/pdf/2305.16291v2) · [Code](https://github.com/MineDojo/Voyager) · [Project](https://voyager.minedojo.org)
  An automatic curriculum proposes goals from the current state and successes or failures. Executed code skills pass execution/model verification before entering a retrievable library, and existing skills are composed to solve harder goals.

- **[2023-10-03 · arxiv_first_submission][STOP] Self-Taught Optimizer (STOP): Recursively Self-Improving Code Generation** [COLM 2024] [Paper](https://arxiv.org/abs/2310.02304) · [PDF](https://arxiv.org/pdf/2310.02304v3) · [Code](https://github.com/microsoft/stop)
  A seed code improver calls a frozen language model to generate candidates, then treats its own implementation as code to improve; meta-utility is the average utility it delivers on downstream programs.

- **[2025-05-06 · arxiv_first_submission][Absolute Zero Reasoner] Absolute Zero: Reinforced Self-play Reasoning with Zero Data** [NeurIPS 2025] [Paper](https://arxiv.org/abs/2505.03335) · [PDF](https://arxiv.org/pdf/2505.03335v3) · [Code](https://github.com/LeapLabTHU/Absolute-Zero-Reasoner)
  A shared policy proposes and solves deduction, induction, and abduction tasks over code triples. An executor verifies tasks and answers, producing an RL curriculum around the policy's current solvability boundary.

- **[2025-06-16 · arxiv_first_submission][AlphaEvolve] AlphaEvolve: A coding agent for scientific and algorithmic discovery** [arXiv 2025] [Paper](https://arxiv.org/abs/2506.13131) · [PDF](https://arxiv.org/pdf/2506.13131v1) · [Project](https://github.com/google-deepmind/alphaevolve_results)
  Uses an ensemble of fixed LLMs to evolve whole programs and meta-prompts, discovering verifiable mathematical constructions and optimizing practical compute infrastructure.

### Model and data evolution

- **[2026-11-23 · arxiv_first_submission][Self-Upgrading Embodied Agents] Self-Upgrading Embodied Agents** [arXiv 2026] [Paper](https://arxiv.org/abs/2611.31117) · [PDF](https://arxiv.org/pdf/2611.31117v2)
  With a fixed outer nighttime protocol, embodied language agents inspect their own weights/hidden states and directly write parameters through CPU Python. Ultimately one rank-one transformation constructed from a hidden-state direction is retained, without backpropagation.

- **[2026-11-22 · arxiv_first_submission][SELFWRITE] Recursive Self-Editing: LLMs Program Their Own Weight Edits for Self-Improvement** [arXiv 2026] [Paper](https://arxiv.org/abs/2611.29513) · [PDF](https://arxiv.org/pdf/2611.29513v1)
  The current model uses white-box tools to write low-rank weight edits. After merging, the edited model proposes the next modification.

- **[2026-11-20 · arxiv_first_submission][FinEvo] FinEvo: Recursive Self-Improvement for Long-Horizon Financial Modeling** [arXiv 2026] [Paper](https://arxiv.org/abs/2611.28239) · [PDF](https://arxiv.org/pdf/2611.28239v1) · [Code](https://github.com/pcj-sudo/FinEvo)
  Uses the same model in separate contexts to clean financial workbooks, generate problems, solve them, and review them. Success increases difficulty; failures first trigger checks for problem defects, followed by training with a fixed executable reward.

- **[2026-11-20 · arxiv_first_submission][Search-RSI] Search-RSI: Expanding Search Worlds Along Multimodal Agents' Capability Frontier** [arXiv 2026] [Paper](https://arxiv.org/abs/2611.27780) · [PDF](https://arxiv.org/pdf/2611.27780v2)
  The current policy diagnoses its frontier in hop count, relation rarity, and distractor density. Tasks and evidence are staged before synchronized commits, and probe outcomes route training to RL or self-demonstration with privileged hints.

- **[2026-10-24 · arxiv_first_submission][MORE] More: Mode-Optimized Reasoning with Self-Adaptive Effort for Self-Evolving Agents** [arXiv 2026] [Paper](https://arxiv.org/abs/2610.33684) · [PDF](https://arxiv.org/pdf/2610.33684v2)
  Supervised initialization establishes four modes: direct answers, short chains, long chains, and code. On self-generated verifiable tasks, the system jointly optimizes mode, answer, and budget state. Difficulty/mode bands update from rollout outcomes; the outer optimization algorithm remains fixed.

- **[2026-10-08 · arxiv_first_submission][MASS] Recursive Self-Improvement through Multi-Agent Self-Supervision** [arXiv 2026] [Paper](https://arxiv.org/abs/2610.12176) · [PDF](https://arxiv.org/pdf/2610.12176v1) · [Code](https://github.com/SakanaAI/mass)
  The same model searches, executes, and self-evaluates multi-agent workflows, then absorbs trajectories through SFT; the new weights serve all roles in the next generation.

- **[2026-10-03 · arxiv_first_submission][R-Quest] Questioning the Questions: Sustaining Self-Evolution in Reasoning Models** [arXiv 2026] [Paper](https://arxiv.org/abs/2610.04299) · [PDF](https://arxiv.org/pdf/2610.04299v2) · [Code](https://github.com/JinYuanLi0012/R-Quest)
  Validity initialization and novelty judgments from a frozen base model support alternating training of a question proposer and a solver, reducing invalid and repetitive self-generated problems.

- **[2026-09-30 · arxiv_first_submission][ReSAIL] ReSAIL: Mitigating Collapse in Iterative Agent Self-Distillation** [arXiv 2026] [Paper](https://arxiv.org/abs/2609.39306) · [PDF](https://arxiv.org/pdf/2609.39306v1)
  Steps are selected by predictive JSD with and without privileged information, losses are balanced per trajectory, and student-to-frozen-teacher KL under the privileged view preserves capabilities for the next-generation teacher.

- **[2026-09-29 · arxiv_first_submission][Gödel Forest] Gödel Forest: Balancing Search Depth and Breadth for Data-Centric Recursive Self-Improvement** [arXiv 2026] [Paper](https://arxiv.org/abs/2609.36675) · [PDF](https://arxiv.org/pdf/2609.36675v2) · [Code](https://github.com/evolvent-ai/Godel-Forest)
  A persistent search tree of data strategies shares distilled successes and failures; each candidate retrains from the same base model, balancing search depth and breadth.

- **[2026-09-28 · arxiv_first_submission][OPT-Zero] Learning to Optimize through Solver-Grounded Self-Play** [arXiv 2026] [Paper](https://arxiv.org/abs/2609.34205) · [PDF](https://arxiv.org/pdf/2609.34205v1)
  A shared policy alternates proposing and solving optimization-modeling problems. An external optimizer supplies feasibility/boundedness/optimal-value and code feedback; structural rewards and curriculum buffers adapt around the current solver's difficulty boundary.

- **[2026-09-27 · arxiv_first_submission][COEVO] COEVO: Co-Evolving Context and Parameters for Recursive Self-Improvement** [arXiv 2026] [Paper](https://arxiv.org/abs/2609.33398) · [PDF](https://arxiv.org/pdf/2609.33398v1)
  Policy entropy and prompt-attention state guide edits to the policy scaffold; the new context then generates the next segment of online RL experience, while tasks/rewards/optimizers remain fixed.

- **[2026-09-24 · arxiv_first_submission][SPADE] Self-Play Pretraining with Zero Data** [arXiv 2026] [Paper](https://arxiv.org/abs/2609.30063) · [PDF](https://arxiv.org/pdf/2609.30063v1)
  Two randomly initialized Transformers with separate parameters generate executable programs and learn their output bytes, respectively; alignment between learning gradients and historical parameter changes rewards improvements to the generated curriculum.

- **[2026-09-11 · arxiv_first_submission][EvoRS] EvoRS: On-Policy Self-Evolution of Reward Systems for Open-Ended Reinforcement Learning** [arXiv 2026] [Paper](https://arxiv.org/abs/2609.12459) · [PDF](https://arxiv.org/pdf/2609.12459v1)
  Represents a reward system as a DAG of scoring criteria and composition. Every five GRPO steps, current-policy responses and node-level reward traces guide graph revision. The separate design model remains fixed, and the reward graph is frozen between revisions.

- **[2026-08-31 · arxiv_first_submission][S3Gym] S3Gym: Can LLMs Turn Self-Testing and Self-Judging into Self-Improvement?** [arXiv 2026] [Paper](https://arxiv.org/abs/2608.31100) · [PDF](https://arxiv.org/pdf/2608.31100v1)
  Separates permissive exploration, strict evaluation, and self-judgment across seven games, comparing whether raw trajectories, summary memory, or parameter training convert feedback into later policies.

- **[2026-08-26 · arxiv_first_submission][KBevo] Co-Evolving Structured Knowledge and Reasoning in Language Models** [COLM 2026] [Paper](https://arxiv.org/abs/2608.26386) · [PDF](https://proceedings.colm.cc/paper_files/paper/2026/file/fa5b423e24b442180bcd4e13ae75a27f-Paper-Conference.pdf) · [Code](https://github.com/kilian-group/KBevo)
  A single policy jointly trains external-triple construction and retrieval-based reasoning, using QA rewards to feed back the utility of knowledge structure.

- **[2026-08-20 · arxiv_first_submission][EnvHarness] EnvHarness: Awakening Static Worlds for Agent Learning** [arXiv 2026] [Paper](https://arxiv.org/abs/2608.19880) · [PDF](https://arxiv.org/pdf/2608.19880v1) · [Code](https://github.com/google-research/envharness)
  At the environment interface, initial states, observation/action contracts, and cross-environment compositions are reshaped; diagnoses of current-policy failures guide curriculum construction. The main automated pipeline uses Stage/Contract; Chain is examined in separate composition experiments.

- **[2026-07-26 · arxiv_first_submission][RLSVR / SpyRL] From RLVR to RLSVR: Task Transformation Induces Self-Verifiable Rewards for Open-Ended LLM Self-Improvement** [COLM 2026] [Paper](https://arxiv.org/abs/2607.23802) · [PDF](https://proceedings.colm.cc/paper_files/paper/2026/file/fd0705710bf01b88a60a3d479ea341d9-Paper-Conference.pdf) · [Code](https://github.com/wangqinsi1/RLSVR/tree/1a649fd3f2a6ff05b8d4ea0d4eee7770ebb70f4a)
  Transforms open-ended output quality into an identity-recognition game with asymmetric information, alternating training of generation and detection policies.

- **[2026-07-08 · arxiv_first_submission][Hallucination Self-Play] Hallucination Self-Play: Bootstrapping Reinforced Detector via Evolved Generator** [COLM 2026] [Paper](https://arxiv.org/abs/2607.07993) · [PDF](https://proceedings.colm.cc/paper_files/paper/2026/file/57444e14ecd9e2c8f603b4f012ce3811-Paper-Conference.pdf) · [Code](https://github.com/maybenotime/Hallucination_Self-Play)
  Alternates reinforcement learning of a hallucination generator and detector, using antigaming filters to retain learnable adversarial data.

- **[2026-07 · conference_month][AdvEvo-MARL] AdvEvo-MARL: Shaping Internalized Safety through Adversarial Co-Evolution in Multi-Agent Reinforcement Learning** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/pan26p.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/pan26p/pan26p.pdf) · [Code](https://github.com/PzySeere/AdvEvo-MARL)
  Co-trains heterogeneous attackers and task defenders, evaluating intermediate propagation and final-output safety separately.

- **[2026-07 · conference_month][SELF-REDTEAM] Chasing Moving Targets with Online Self-Play Reinforcement Learning for Safer Language Models** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/liu26bn.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/liu26bn/liu26bn.pdf) · [Code](https://github.com/mickelliu/selfplay-redteaming)
  Alternates attack and defense roles within a shared language model while tracking harmful responses and benign-request behavior.

- **[2026-06-17 · arxiv_first_submission][Rubric-Conditioned Self-Distillation] Rethinking Reward Supervision: Rubric-Conditioned Self-Distillation** [COLM 2026] [Paper](https://arxiv.org/abs/2606.19327) · [PDF](https://proceedings.colm.cc/paper_files/paper/2026/file/16fafdc5e8ab22780873d607ce4387a8-Paper-Conference.pdf) · [Code](https://github.com/carriegu0818/RCSD)
  Distills scoring criteria into token-level feedback, providing a mechanism comparison for self-generated supervision and privileged information.

- **[2026-05-29 · arxiv_first_submission][SCOPE] SCOPE: Self-Play via Co-Evolving Policies for Open-Ended Tasks** [NeurIPS 2026 poster] [Paper](https://arxiv.org/abs/2605.31433) · [PDF](https://arxiv.org/pdf/2605.31433v1) · [Code](https://github.com/EdinburghNLP/SCOPE)
  Alternates GRPO for a Challenger and Solver. External documents support question and rubric generation; the Judge is frozen at the initial model. The Solver sees only the question and uses multiround retrieval to close information gaps, while the curriculum maintains intermediate difficulty.

- **[2026-05-26 · arxiv_first_submission][SIA] SIA: Self Improving AI with Harness & Weight Updates** [arXiv 2026] [Paper](https://arxiv.org/abs/2605.27276) · [PDF](https://arxiv.org/pdf/2605.27276v2) · [Code](https://github.com/hexo-ai/sia) · [Project](https://hexolabs.com/sia)
  A fixed feedback agent uses traces to choose harness editing or LoRA training and select update methods such as PPO/GRPO. In the experiments, each domain switches to weight updates after harness stagnation; the feedback agent itself is unchanged.

- **[2026-05-08 · arxiv_first_submission][SEIF] SEIF: Self-Evolving Reinforcement Learning for Instruction Following** [arXiv 2026] [Paper](https://arxiv.org/abs/2605.07465) · [PDF](https://arxiv.org/pdf/2605.07465v1) · [Code](https://github.com/Rainier-rq1/SEIF)
  Instructor and Follower alternate GRPO updates. Filter/Judger remain frozen within each round and refresh from the latest Follower between rounds. Inverted rewards seek valid difficult instructions; constraint-level satisfaction trains the Follower.

- **[2026-04-22 · arxiv_first_submission][Self-Guided Self-Play] Scaling Self-Play with Self-Guidance** [COLM 2026] [Paper](https://arxiv.org/abs/2604.20209) · [PDF](https://proceedings.colm.cc/paper_files/paper/2026/file/b54a93090407850f069ab52a072d5bc8-Paper-Conference.pdf) · [Code](https://github.com/LukeBailey181/sgs)
  A fixed Guide judges whether synthesized subproblems are concise and relevant to unsolved targets, suppressing reward gaming by a long-running Conjecturer.

- **[2026-04-17 · arxiv_first_submission][ACE (solver–adversary)] ACE: Self-Evolving LLM Coding Framework via Adversarial Unit Test Generation and Preference Optimization** [arXiv 2026] [Paper](https://arxiv.org/abs/2605.16299) · [PDF](https://arxiv.org/pdf/2605.16299v2)
  A same-backbone Solver generates code and an Adversary generates test inputs without expected outputs. Execution failures select adversarial preferences for KTO training. Programs are filtered for SFT using a mixture of original-test and adversarial-execution scores.

- **[2026-04-03 · arxiv_first_submission][Vocabulary Dropout] Vocabulary Dropout for Curriculum Diversity in LLM Co-Evolution** [COLM 2026] [Paper](https://arxiv.org/abs/2604.03472) · [PDF](https://proceedings.colm.cc/paper_files/paper/2026/file/d16152d53088ad779ffa634e7bf66166-Paper-Conference.pdf) · [Code](https://github.com/ARC-ASU/vocab_dropout)
  Applies batch-varying hard masks to the Proposer output vocabulary, testing whether exploration diversity and question quality can be maintained together.

- **[2026-03-17 · arxiv_first_submission][MetaClaw] MetaClaw: Just Talk -- An Agent That Meta-Learns and Evolves in the Wild** [arXiv 2026] [Paper](https://arxiv.org/abs/2603.17187) · [PDF](https://arxiv.org/pdf/2603.17187v1) · [Code](https://github.com/aiming-lab/MetaClaw)
  Separates failure-distilled skills from idle-time LoRA policy updates and uses versioned buffers to control support/query feedback.

- **[2026-03-16 · arxiv_first_submission][SAGE] SAGE: Multi-Agent Self-Evolution for LLM Reasoning** [arXiv 2026] [Paper](https://arxiv.org/abs/2603.15255) · [PDF](https://arxiv.org/pdf/2603.15255v2)
  A shared backbone serves four roles: Challenger, Planner, Solver, and Critic. Questions and plans pass quality filters, external answers/tests verify correctness, and role-normalized rewards jointly train the backbone.

- **[2026-02-10 · arxiv_first_submission][Learnable Information Gain] Self-Play Only Evolves When Self-Synthetic Pipeline Ensures Learnable Information Gain** [arXiv 2026] [Paper](https://arxiv.org/abs/2603.02218) · [PDF](https://arxiv.org/pdf/2603.02218v2)
  Diagnoses self-synthesized curricula with a prequential-MDL approximation of learnable information and proposes three design directions: asymmetric role co-evolution, growth in capacity/budget, and active acquisition of external information. Experiments are small-scale diagnostics, not a complete three-module loop.

- **[2026-02-09 · arxiv_first_submission][SkillRL] SkillRL: Evolving Agents via Recursive Skill-Augmented Reinforcement Learning** [NeurIPS 2026 poster] [Paper](https://arxiv.org/abs/2602.08234) · [PDF](https://arxiv.org/pdf/2602.08234v2) · [Code](https://github.com/aiming-lab/SkillRL)
  A teacher distills hierarchical skills from successes/failures. SFT precedes GRPO, and validation failures recursively expand the library. Strong-teacher distillation and same-policy self-distillation are distinguished.

- **[2026-01-11 · arxiv_first_submission][Dr.Zero] Dr. Zero: Self-Evolving Search Agents without Training Data** [COLM 2026] [Paper](https://arxiv.org/abs/2601.07055) · [PDF](https://proceedings.colm.cc/paper_files/paper/2026/file/8204f54f6cd8f0db1765a274e94ceaac-Paper-Conference.pdf)
  Constructs QA from external documents and alternates question-generator/search-solver training. Hop-grouped rewards alleviate sparse question-generation feedback.

- **[2026 · year_only][Variational Co-Evolution] Variational Co-Evolution via Reinforcement Learning** [COLM 2026] [Paper](https://proceedings.colm.cc/paper_files/paper/2026/hash/54c67d3db2df24a31cf045525f9460b9-Abstract-Conference.html) · [PDF](https://proceedings.colm.cc/paper_files/paper/2026/file/54c67d3db2df24a31cf045525f9460b9-Paper-Conference.pdf)
  Prompt generation is treated as a latent decision. Solution correctness rewards prompts, while conditional correctness calibrates solution rewards; prompt and solution policies undergo joint RL training.

- **[2026 · formal_publication_year][StepORLM] StepORLM: A Self-Evolving Framework With Generative Process Supervision For Operations Research Language Models** [ICLR 2026] [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/0bcfb525c8f8f07ae10a93d0b2a40e00-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/0bcfb525c8f8f07ae10a93d0b2a40e00-Paper-Conference.pdf) · [Code](https://github.com/0xzhouchenyu/StepORLM)
  An external solver verifies final code outcomes and GenPRM scores whole trajectories with step-correctness ratios. Outcome-separated preference pairs have weight1.0; other pairs use the step-ratio gap in W-DPO. GenPRM continues SFT on its own critiques/step labels whose verdict agrees with solver outcomes. The updated policy changes later sampled trajectories, while the updated GenPRM changes later preference selection and weights; both generate supervision for the next round.

- **[2026 · formal_publication_year][AC/DC] Discovering Novel LLM Experts via Task-Capability Coevolution** [ICLR 2026] [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/449a016a6ce6fba3fe50d05482abf836-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/449a016a6ce6fba3fe50d05482abf836-Paper-Conference.pdf)
  Task-vector crossover and singular-value mutations produce models selected by task performance and Dominated Novelty Search. A fixed scientist LLM uses population pass rates to change task difficulty or create variants; new tasks reevaluate models. Model capabilities change task-adaptation types and filtering; accepted tasks change later behavioral descriptors, quality/diversity selection and parents.

- **[2026 · formal_publication_year][SSP] Search Self-Play: Pushing the Frontier of Agent Capability without Supervision** [ICLR 2026] [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/6ac12f42db406e6be14d669884e73212-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/6ac12f42db406e6be14d669884e73212-Paper-Conference.pdf) · [Code](https://github.com/Qwen-Applications/SSP)
  An answer is drawn from public training seeds; the proposer searches and creates a question. The solver first verifies it with proposer-document RAG, then searches independently. Solver GRPO and proposer REINFORCE with 1 minus mean solve success update the model. The updated proposer changes question difficulty/evidence trajectories; the updated solver changes proposal rewards and RAG gates, together modifying the next curriculum.

- **[2026 · formal_publication_year][SVS] Beyond Pass@ 1: Self-Play with Variational Problem Synthesis Sustains RLVR** [ICLR 2026] [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/805cd624d38e39ca061e8fd431e20825-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/805cd624d38e39ca061e8fd431e20825-Paper-Conference.pdf) · [Code](https://github.com/MasterVito/SvS)
  The current policy identifies low-success original problems with some correct solutions, and synthesizes variants from those solutions while reusing original answers. It solves them and rewards synthesis by current group-accuracy intervals, then GRPO-trains on all three data types. Policy competence changes difficult-problem selection, generated variants and solve rates, thereby modifying later curricula and generation gradients.

- **[2025-11-20 · arxiv_first_submission][Agent0] Agent0: Unleashing Self-Evolving Agents from Zero Data via Tool-Integrated Reasoning** [COLM 2026] [Paper](https://arxiv.org/abs/2511.16043) · [PDF](https://proceedings.colm.cc/paper_files/paper/2026/file/01977a08d8e76cf4df40b5b57407c9eb-Paper-Conference.pdf) · [Code](https://github.com/aiming-lab/Agent0)
  Initializes question-generator and solver models from the same Base model. Uncertainty/tool use drives question generation, and majority-vote pseudo-labels train the executor.

- **[2025-10 · first_preprint_month][MARSHAL] MARSHAL: Incentivizing Multi-Agent Reasoning via Self-Play with Strategic LLMs** [ICLR 2026] [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/0b1b52b624ce69e0241eac91f8df0bce-Abstract-Conference.html) · [PDF](https://arxiv.org/pdf/2510.15414) · [Code](https://github.com/thu-nics/MARSHAL)
  Uses role-specific turn-level reward-to-go and compares transfer from competitive and cooperative game training.

- **[2025-10 · first_preprint_month][CoMAS] CoMAS: Co-Evolving Multi-Agent Systems via Interaction Rewards** [ICLR 2026] [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/372593bd318ad8b34b3a8da77e20272b-Abstract-Conference.html) · [PDF](https://arxiv.org/pdf/2510.08529v2) · [Code](https://github.com/xxyQwQ/CoMAS)
  Rotates solution, critique, and scoring roles, assigning complementary interaction rewards to train each agent policy.

- **[2025-09 · first_preprint_month][Vision-Zero] Vision-Zero: Scalable VLM Self-Evolution via Multi-Agent Self-Play** [ICLR 2026] [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/ae4893b2b9a4a7623e271c4e3443f17c-Abstract-Conference.html) · [PDF](https://arxiv.org/pdf/2509.25541v2) · [Code](https://github.com/wangqinsi1/Vision-Zero)
  Alternates clue generation and identity recognition in an asymmetric game between image-seeing civilians and a blank-image spy.

- **[2025-08-07 · arxiv_first_submission][R-Zero] R-Zero: Self-Evolving Reasoning LLM from Zero Data** [ICLR 2026] [Paper](https://arxiv.org/abs/2508.05004) · [PDF](https://arxiv.org/pdf/2508.05004v4) · [Code](https://github.com/Chengsong-Huang/R-Zero)
  Independent Challenger/Solver models are initialized from the same base and alternate GRPO training. Majority agreement across ten solver answers produces pseudo-labels, while challenge difficulty stays near the solver's boundary.

- **[2025-06 · first_preprint_month][SPIRAL] SPIRAL: Self-Play on Zero-Sum Games Incentivizes Reasoning via Multi-Agent Multi-Turn Reinforcement Learning** [ICLR 2026] [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/3ba7c8c36b71b2fc31fae3361aefefbf-Abstract-Conference.html) · [PDF](https://arxiv.org/pdf/2506.24119) · [Code](https://github.com/spiral-rl/spiral)
  Trains a shared language model in two-player zero-sum games with game- and role-specific reward baselines.

- **[2025-05-20 · arxiv_first_submission][Self-Evolving Curriculum] Self-Evolving Curriculum for LLM Reasoning** [COLM 2026] [Paper](https://arxiv.org/abs/2505.14970) · [PDF](https://proceedings.colm.cc/paper_files/paper/2026/file/409fcc9d24b549969b8b9be68b56a7be-Paper-Conference.pdf) · [Code](https://github.com/ServiceNow/sec)
  A nonstationary bandit selects predefined difficulty/task types using mean absolute advantage as a proxy, controlling coupling between curriculum and learner.

### Search and scientific research systems

- **[2026-09-28 · arxiv_first_submission][RSI-Master] RSI-Master: Structuring Experiments to Guide Autonomous Model Improvement** [arXiv 2026] [Paper](https://arxiv.org/abs/2609.35561) · [PDF](https://arxiv.org/pdf/2609.35561v2) · [Code](https://github.com/DorothyDUUU/RSI-Master)
  Experiment OS constrains experimental actions and preserves checkpoint lineage; a Main/Worker/Reviewer research DAG branches and redirects training exploration based on evidence.

- **[2026-09-22 · arxiv_first_submission][AIDE²] Recursive self-improvement of AI research agents** [arXiv 2026] [Paper](https://arxiv.org/abs/2609.26457) · [PDF](https://arxiv.org/pdf/2609.26457v1)
  An outer loop rewrites research-agent code, while the inner loop optimizes scientific tasks under a fixed dollar budget; private-task scores select outer-loop improvements.

- **[2026-09-14 · arxiv_first_submission][Dream-RSI] Dream-RSI: Recursive Self-Improvement through Evolving Worlds** [arXiv 2026] [Paper](https://arxiv.org/abs/2609.14858) · [PDF](https://arxiv.org/pdf/2609.14858v2) · [Code](https://github.com/zhengkid/Dream-RSI)
  Historical discovery trees form a restricted replay world for offline selection of exploration-policy code; the selected policy is then deployed online to accumulate new trees. The model and evaluators remain fixed.

- **[2026-09-01 · arxiv_first_submission][RingMoClaw] RingMoClaw: An Experience-Inspired Multi-Agent Framework for Self-Evolving Research in Remote Sensing** [arXiv 2026] [Paper](https://arxiv.org/abs/2609.00814) · [PDF](https://arxiv.org/pdf/2609.00814v3)
  A research-execution chain and a different-model-family Critic divide responsibilities. Dual streams of external literature and internal experimental experience guide searches over model architectures/data/training strategies; system prompts, review roles, and the outer pipeline remain fixed.

### Code and optimizers

- **[2026-11-17 · arxiv_first_submission][Modular Gated Harnesses] Harnesses That Improve Themselves: A Unifying Framework for Self-Improving Agent Harnesses** [arXiv 2026] [Paper](https://arxiv.org/abs/2611.22299) · [PDF](https://arxiv.org/pdf/2611.22299v1)
  Combines a four-component/four-stage architectural synthesis with small original experiments. Modulewise code edits are accepted using execution coverage, non-regression on validation, and token caps, and compared against prompt reflection and whole-harness rewriting.

- **[2026-11-16 · arxiv_first_submission][ELITE] Evaluation-Free Recursive Self-Improvement for Coding Agents** [arXiv 2026] [Paper](https://arxiv.org/abs/2611.21056) · [PDF](https://arxiv.org/pdf/2611.21056v1)
  Multiple edits are implemented independently from the same parent. Their implementations are inspected for complementary/conflicting mechanisms and reimplemented as a single descendant. Evolution does not access downstream task outcomes; compilation/import/interface and smoke checks validate only operational validity.

- **[2026-11-13 · arxiv_first_submission][SIM] Self-Improvement Memory Enables Continual Recursive Self-Improvement** [arXiv 2026] [Paper](https://arxiv.org/abs/2611.18856) · [PDF](https://arxiv.org/pdf/2611.18856v2) · [Project](https://lucasxinyu.github.io/sim/)
  Stores root causes, edit rationales, expected/observed results, and provenance for a fixed harness optimizer. After compatible task/model changes, optimization continues from the same source harness with these records, extending transfer beyond harness code alone.

- **[2026-11-01 · arxiv_first_submission][RSI-Env] RSI-Env: An Open-Ended Environment for Recursive Self-Improvement of Agents** [arXiv 2026] [Paper](https://arxiv.org/abs/2611.01736) · [PDF](https://arxiv.org/pdf/2611.01736v1)
  The environment versions models, harnesses, and persistent research state. In Self, the accepted target agent becomes the next-round Improver; in Teacher, a fixed stronger external model modifies the target.

- **[2026-10-30 · arxiv_first_submission][Exo] Exo: An Architecture for Self-Improving Systems at Runtime** [arXiv 2026] [Paper](https://arxiv.org/abs/2611.00463) · [PDF](https://arxiv.org/pdf/2611.00463v1) · [Code](https://github.com/exoharness/exo/tree/c5c1963a3445417e64938c139da88edd9154075d)
  A running agent can edit its executor and self-modification policy. A protected layer manages append-only history, versioned persistent state, and independent activation permissions, allowing policy switching during a continuing task while preserving execution evidence.

- **[2026-10-26 · arxiv_first_submission][Skill∞] Skill$^{\infty}$: Recursive Self-Improvement for Agent Skill Optimization** [arXiv 2026] [Paper](https://arxiv.org/abs/2610.35434) · [PDF](https://arxiv.org/pdf/2610.35434v1) · [Project](https://github.com/taowangcheng/Skill-Infinity)
  The skill-optimization procedure is expressed as an editable meta-skill, evaluated by gains on skill-optimization tasks, and reused across tasks; the scorer is immutable.

- **[2026-10-23 · arxiv_first_submission][HarnessMinusMinus] HarnessMinusMinus: A Technical Report on Efficient Agent Harnesses** [arXiv 2026] [Paper](https://arxiv.org/abs/2610.32813) · [PDF](https://arxiv.org/pdf/2610.32813v3) · [Code](https://github.com/microsoft/HarnessMinusMinus)
  Executable decision graphs, receipt-conditioned guards, and callback substitution reduce repeated model calls. A dedicated RSI section and appendices compare a human-directed evolution sequence with autonomous candidates that are all rejected; the work is included as evaluation/cost research.

- **[2026-10-23 · arxiv_first_submission][RSI-Opt] RSI-Opt: Recursive Self-Improvement Optimizer Agents For Model Training** [arXiv 2026] [Paper](https://arxiv.org/abs/2610.32026) · [PDF](https://arxiv.org/pdf/2610.32026v1)
  Accumulates an optimization agent playbook, code library, and decision schedule across training runs, then adaptively revises optimizer programs within each run.

- **[2026-10-19 · arxiv_first_submission][HarnessPro] HarnessPro: Recursive Harness Self-Improvement with Pareto Optimization for Performance-Cost Trade-offs** [arXiv 2026] [Paper](https://arxiv.org/abs/2610.26770) · [PDF](https://arxiv.org/pdf/2610.26770v2) · [Code](https://github.com/pzs19/HarnessPro)
  Tests generated from task descriptions and initial trajectories diagnose failures and costs; harnesses are recursively edited while Lite/Medium/Heavy Pareto candidates are retained. Search does not access official answers, but generated tests remain proxies.

- **[2026-10-15 · arxiv_first_submission][MetaShare] MetaShare: Failure-Aware Collective Self-Improvement for Open-Ended Agents** [arXiv 2026] [Paper](https://arxiv.org/abs/2610.21887) · [PDF](https://arxiv.org/pdf/2610.21887v2)
  Records self-modifications as mechanisms with positive or negative score changes. It retrieves successes and failures across source parents, using type diversity and task-blind audits to guide later modifications.

- **[2026-10-09 · arxiv_first_submission][Harness²] Harness^2: Recursive Agent Harnessing for an Open World** [arXiv 2026] [Paper](https://arxiv.org/abs/2610.14224) · [PDF](https://arxiv.org/pdf/2610.14224v1) · [Code](https://github.com/google-research/harness2)
  Uses Propose–Probe–Compose to compare harness executions within a task, then retains adopted code and improvement experience to guide proposals and composition on the next task.

- **[2026-10-06 · arxiv_first_submission][RLDISCOVER] RLDISCOVER: LLM-driven co-evolution of reinforcement learning algorithms** [arXiv 2026] [Paper](https://arxiv.org/abs/2610.09218) · [PDF](https://arxiv.org/pdf/2610.09218v1)
  Decomposed function search and multi-fidelity screening discover RL algorithms, followed by whole-program mutation to combine components.

- **[2026-10-04 · arxiv_first_submission][MESH-Harness] MESH-Harness: Self-Improving Agent Harnesses via Bandit-Guided Compositional Evolution** [arXiv 2026] [Paper](https://arxiv.org/abs/2610.05300) · [PDF](https://arxiv.org/pdf/2610.05300v1)
  Modules are combined in fixed functional slots; a shared linear bandit and covariance guide whole-configuration selection, and execution trajectories drive refreshes of the module pool.

- **[2026-10-02 · arxiv_first_submission][VERSE] VERSE: Verified Self-Evolving Optimizer for Agent Harnesses** [arXiv 2026] [Paper](https://arxiv.org/abs/2610.02616) · [PDF](https://arxiv.org/pdf/2610.02616v1) · [Code](https://github.com/wzekai/VERSE)
  Execution verification, failure replay, and step perturbations support task-harness edits, while the optimizer can modify its own prompts, tools, and skills.

- **[2026-09-29 · arxiv_first_submission][SelfSearch] SelfSearch: Reward-Free Search for Self-Improving Agents** [arXiv 2026] [Paper](https://arxiv.org/abs/2609.37968) · [PDF](https://arxiv.org/pdf/2609.37968v2)
  The agent reads prior self-modification records, edits its own repository, and lets the descendant perform the next modification. Two lineages following qualitative directions share the preceding generation’s records; search does not access downstream benchmarks.

- **[2026-09-29 · arxiv_first_submission][MILO] MILO: Automated Harness Discovery via Orchestrated Multi-Agent Evolution** [arXiv 2026] [Paper](https://arxiv.org/abs/2609.38349) · [PDF](https://arxiv.org/pdf/2609.38349v1)
  Preserves island lineages containing accepted and rejected changes and lets agents perform multistep mutations. On stagnation, an orchestrator reallocates mutators, grafts lineages, splits islands, or adjusts the curriculum.

- **[2026-09-29 · arxiv_first_submission][Multi-Task Self-Evolving Harnesses] Multi-Task Self-Evolving Harnesses with the Agent as Its Own Optimizer** [arXiv 2026] [Paper](https://arxiv.org/abs/2609.38372) · [PDF](https://arxiv.org/pdf/2609.38372v3) · [Code](https://github.com/xqkkk/self-evolving-harness)
  The same frozen model and harness first execute problems across domains, then read complete records to edit the harness directly. Previously successful anchors are mixed in when moving to a new domain.

- **[2026-09-21 · arxiv_first_submission][RRSI] RRSI: Regularized Recursive Self-Improvement of Agent Harnesses** [arXiv 2026] [Paper](https://arxiv.org/abs/2609.24972) · [PDF](https://arxiv.org/pdf/2609.24972v3) · [Code](https://github.com/google-research/rrsi)
  An annealed editing budget, historical evidence, and leakage screening constrain harness search; changes are accepted using noise and cost criteria, while inefficient components are pruned.

- **[2026-09 · formal_publication_month][PathWise] PathWise: Planning through World Model for Automated Heuristic Design via Self-Evolving LLMs** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/gungordu26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/gungordu26a/gungordu26a.pdf) · [Code](https://github.com/oguzhangungordu/PathWise)
  The policy proposes parent sets and natural-language derivationsκ; the world model produces heuristic proposals. Execution onDselects the best graph insertion; two critics summarize action returns and best/worst contrast into routed reflections. Leaf-first selection forms the next population.

- **[2026-08-25 · arxiv_first_submission][Metaⁿ] Metaⁿ: Recursive Self-Improvement through Emergent Depth** [NeurIPS 2026 poster] [Paper](https://arxiv.org/abs/2608.24735) · [PDF](https://arxiv.org/pdf/2608.24735v2) · [Code](https://github.com/minnesotanlp/meta-n)
  A fixed meta-operation Ω repeatedly reads cross-task execution traces and existing layer code to generate strategic preprocessors and callable helper libraries. Context conditioning between layers and archive search over layer chains accumulate improvements; the evolving objects are the code stack and its input history.

- **[2026-08-14 · arxiv_first_submission][HELIX] HELIX: Model-Harness Co-evolution for Recursive Self-Improvement** [arXiv 2026] [Paper](https://arxiv.org/abs/2608.13951) · [PDF](https://arxiv.org/pdf/2608.13951v1) · [Code](https://github.com/HKUDS/HELIX)
  Makes harness composition explicit through typed ports, source components, and recipes. It retains intervention identities and success/failure trajectories to produce sibling-control data for a subsequent model update.

- **[2026-08-09 · arxiv_first_submission][HSI] Hierarchical Self-Improvement: A Framework for Task-Specific Evolvable Agent Harnesses** [arXiv 2026] [Paper](https://arxiv.org/abs/2608.08466) · [PDF](https://arxiv.org/pdf/2608.08466v1) · [Code](https://github.com/TailinZhou/hsi)
  Task harnesses, evolver policies, and a meta-evolver form a hierarchy. The same frozen model modifies task code and improvement strategies in separate contexts; the meta-evolver execution template is a fixed outer anchor.

- **[2026-08-07 · arxiv_first_submission][ReASearch] The Optimizer Is the Agent: Reasoning-Driven Search across Prompts, Programs, and ML Workflows** [COLM 2026] [Paper](https://arxiv.org/abs/2608.06714) · [PDF](https://proceedings.colm.cc/paper_files/paper/2026/file/414f31013a771e4325c29aefecae5471-Paper-Conference.pdf)
  Assigns optimization problems to a general-purpose agent with Python/terminal tools and persistent lessons, providing a fixed-optimization-loop comparison.

- **[2026-07-24 · arxiv_first_submission][MetaEvolve] Teaching LLMs to Self-Evolve: Cultivating Core Meta-Skills with Reinforcement Learning** [COLM 2026] [Paper](https://arxiv.org/abs/2607.21971) · [PDF](https://arxiv.org/pdf/2607.21971v2)
  Synthesizes improvement contexts with histories/scores from a static code pool. Execution correctness multiplied by speed improvement trains a proposer, which is then frozen for evolutionary search. Editing skills are trained directly; the learning program remains fixed at deployment.

- **[2026-07-17 · arxiv_first_submission][RHI] Recursive Harness Self-Improvement** [arXiv 2026] [Paper](https://arxiv.org/abs/2607.15524) · [PDF](https://arxiv.org/pdf/2607.15524v1)
  Represents a harness as a textual specification of roles, communication contracts, and hops. A fixed optimizer reads the current specification and pairwise preferences over its previous outputs to revise the workflow for each task.

- **[2026-06-24 · arxiv_first_submission][Red Queen Gödel Machine] The Red Queen G\"odel Machine: Co-Evolving Agents and Their Evaluators** [arXiv 2026] [Paper](https://arxiv.org/abs/2606.26294) · [PDF](https://arxiv.org/pdf/2606.26294v3)
  Co-evolves task agents, evaluators, and meta-agents in a shared editable workspace. Evaluators can be replaced only at epoch boundaries against fixed labeled anchors. Statistics dependent on an old evaluator are selectively erased, keeping utilities from different periods separate.

- **[2026-06-08 · arxiv_first_submission][Self-Harness] Self-Harness: Harnesses That Improve Themselves** [arXiv 2026] [Paper](https://arxiv.org/abs/2606.09498) · [PDF](https://arxiv.org/pdf/2606.09498v3)
  The same frozen model uses its current harness to propose several small changes, diagnosed from verified failure clusters. Candidates pass a two-set gate before compatible changes are merged; rejected branches are retained for later diagnosis.

- **[2026-04-05 · arxiv_first_submission][Combee] Combee: Scaling Prompt Learning for Self-Improving Language Model Agents** [COLM 2026] [Paper](https://arxiv.org/abs/2604.04247) · [PDF](https://arxiv.org/pdf/2604.04247v2)
  Parallel scans, repeated reflection, and dynamic batching accelerate ACE/GEPA reflection updates, providing an engineering comparison with fixed optimizers.

- **[2026-03-30 · arxiv_first_submission][Meta-Harness] Meta-Harness: End-to-End Optimization of Model Harnesses** [arXiv 2026] [Paper](https://arxiv.org/abs/2603.28052) · [PDF](https://arxiv.org/pdf/2603.28052v1) · [Code](https://github.com/stanford-iris-lab/meta-harness-tbench2-artifact)
  A fixed coding proposer reads all candidate code, scores, and raw trajectories as needed. Candidates pass interface validation before evaluation, and a Pareto frontier is retained; parent selection is not prespecified.

- **[2026-03-19 · arxiv_first_submission][Hyperagents] Hyperagents** [NeurIPS 2026 poster] [Paper](https://arxiv.org/abs/2603.19461) · [PDF](https://arxiv.org/pdf/2603.19461v2) · [Code](https://github.com/facebookresearch/Hyperagents)
  Places the task agent and a meta-agent that edits task/meta agents in one editable program. Descendants can revise how the next improvement is produced; the principal experiments retain fixed archive, evaluation, and parent-selection frameworks.

- **[2026-03-19 · arxiv_first_submission][Learning to Self-Evolve] Learning to Self-Evolve** [arXiv 2026] [Paper](https://arxiv.org/abs/2603.18620) · [PDF](https://arxiv.org/pdf/2603.18620v1) · [Code](https://github.com/chenyn66/learning-to-self-evolve)
  Trains a specialized context-editing policy using the gain from one edit as advantage, then composes multiround edits through a fixed UCB tree.

- **[2026-03-15 · arxiv_first_submission][CausalEvolve] CausalEvolve: Towards Open-Ended Discovery with Causal Scratchpad** [arXiv 2026] [Paper](https://arxiv.org/abs/2603.14575) · [PDF](https://arxiv.org/pdf/2603.14575v2)
  Program factors, returns, and near-optimal strategies update parent-selection/inspiration preferences, allowing analysis of the boundary between causal language and empirical evidence.

- **[2026-02-26 · arxiv_first_submission][EvoX] EvoX: Meta-Evolution for Automated Discovery** [COLM 2026] [Paper](https://arxiv.org/abs/2602.23413) · [PDF](https://proceedings.colm.cc/paper_files/paper/2026/file/fc9f83d9925e6885e8f1ae1e17b3c44b-Paper-Conference.pdf) · [Code](https://github.com/skydiscover-ai/skydiscover)
  Rewrites parent selection, inspiration selection, and mutation strategies on stagnation, letting executable search-policy code adapt to tasks.

- **[2026-02-10 · arxiv_first_submission][AutoHarness] AutoHarness: improving LLM agents by automatically synthesizing a code harness** [arXiv 2026] [Paper](https://arxiv.org/abs/2603.03329) · [PDF](https://arxiv.org/pdf/2603.03329v1)
  Code hypotheses are retained in a tree. Thompson sampling selects nodes for modification, and a fixed model uses illegal-action and reward feedback from the environment to improve an action validator or an entire code policy.

- **[2026-02-04 · arxiv_first_submission][Group-Evolving Agents] Group-Evolving Agents: Open-Ended Self-Improvement via Experience Sharing** [COLM 2026] [Paper](https://arxiv.org/abs/2602.04837) · [PDF](https://proceedings.colm.cc/paper_files/paper/2026/file/87b321515dc33137ffcc5d1654b7d182-Paper-Conference.pdf) · [Code](https://github.com/UCSB-AI/GEA)
  Uses groups as evolutionary units, sharing failure trajectories and framework patches to synthesize transferable tools and workflows from branch experience.

- **[2026 · formal_publication_year][AlphaAgentEvo] AlphaAgentEvo: Evolution-Oriented Alpha Mining via Self-Evolving Agentic Reinforcement Learning** [ICLR 2026] [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/741aab8b41a2987867acc9939ad50383-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/741aab8b41a2987867acc9939ad50383-Paper-Conference.pdf)
  The current policy performs multi-turn think–propose–backtest with parallel proposals. Trajectory rewards for tool validity, structural consistency, diversity, IR improvement and improvement streaks update the improvement policy through GRPO. The updated policy changes proposals, reflections and backtest trajectories for later seeds; the learned object includes the programmatic alpha improver, not only one final alpha.

- **[2026 · formal_publication_year][CALM] CALM: Co-evolution of Algorithms and Language Model for Automatic Heuristic Design** [ICLR 2026] [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/75ed738c083f8941cfc990245e4f6265-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/75ed738c083f8941cfc990245e4f6265-Paper-Conference.pdf) · [Code](https://github.com/whxru/CALM)
  Rank/diversity sampling plus crossover, injection, replacement and simplification create prompts. Program execution scores update both the heuristic pool and the LLM GRPO parameters that produce later programs. Improved heuristics/global component descriptions change later prompts; the adapted generator changes proposals. Stagnation collapse retains only the original seed and current best to restart exploration.

- **[2026 · formal_publication_year][ReVeal] ReVeal: Self-Evolving Code Agents via Reliable Self-Verification** [ICLR 2026] [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/f24e8cc1c1c06a689850ee766a7357b2-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/f24e8cc1c1c06a689850ee766a7357b2-Paper-Conference.pdf) · [Code](https://shimly-2.github.io/ReVeal.github.io/)
  One policy alternates code and generated tests, using execution traces as next-turn context. TAPO replaces the advantage estimator inside PPO actor-critic and jointly trains solution quality, inter-turn code improvement and valid tests. Training filters tests against golden code; inference executes all generated tests without that reference.

- **[2025-10-24 · arxiv_first_submission][Huxley–Gödel Machine] Huxley-Gödel Machine: Human-Level Coding Agent Development by an Approximation of the Optimal Self-Improving Machine** [ICLR 2026] [Paper](https://arxiv.org/abs/2510.21614) · [PDF](https://arxiv.org/pdf/2510.21614v3) · [Code](https://github.com/metauto-ai/HGM)
  Expansion and evaluation are separated. Parent selection uses CMP estimates from lineage descendants, providing a finite-experience approximation to self-improvement potential beyond current task scores.

- **[2025-06-03 · arxiv_first_submission][ACEvo] ACEvo: Adversarial Co-Evolution of Problem Distributions and Solvers for Combinatorial Optimization** [COLM 2026] [Paper](https://arxiv.org/abs/2506.02594) · [PDF](https://arxiv.org/pdf/2506.02594v2)
  A frozen LLM alternately edits instance-generation programs and heuristic solvers, using opponent weaknesses, reflection memory, and diversity to create a symbolic adversarial curriculum.

- **[2025-05-29 · arxiv_first_submission][Darwin Gödel Machine] Darwin Godel Machine: Open-Ended Evolution of Self-Improving Agents** [ICLR 2026] [Paper](https://arxiv.org/abs/2505.22954) · [PDF](https://arxiv.org/pdf/2505.22954v3) · [Code](https://github.com/jennyzzt/dgm)
  A parent agent modifies its own code to produce descendants, retaining branches that temporarily perform worse but can still edit code. Archive selection and external diagnostic steps remain fixed.

### Agent skills and retrieval

- **[2026-11-30 · arxiv_first_submission][PRISM] PRISM: A Personalized Dual-Memory Self-Evolving Framework** [arXiv 2026] [Paper](https://arxiv.org/abs/2611.41123) · [PDF](https://arxiv.org/pdf/2611.41123v1)
  User graph memory and agent procedural/experiential memory are combined. TIL value filters memory pools, then feedback rewards train a local policy, providing a comparison of bounded memory–policy adaptation.

- **[2026-11-29 · arxiv_first_submission][GroundedRSI] Grounded Recursive Self-Improvement of Robot Agents** [arXiv 2026] [Paper](https://arxiv.org/abs/2611.39595) · [PDF](https://arxiv.org/pdf/2611.39595v2)
  A frozen model edits only rules and measured facts, with static gates and paired validation deciding inheritance. A meta level can revise proposal-method text while protecting evaluation sets and acceptance rules.

- **[2026-11-25 · arxiv_first_submission][RoboEvo²] RoboEvo$^2$: Recursive Robot Self-Improvement via Harness-Policy Co-Evolution** [arXiv 2026] [Paper](https://arxiv.org/abs/2611.34675) · [PDF](https://arxiv.org/pdf/2611.34675v1) · [Code](https://github.com/kaiknower/RoboEvo2)
  Policy failures drive code-based, demonstration-assisted, and joint code–policy repairs. Successful corrections are distilled back into the policy; paired preferences use successful and failed continuations from the same initial state only.

- **[2026-11-07 · arxiv_first_submission][MixUA] Who Remembers What? Multi-Granularity Memory Extraction for Multi-User, Multi-Agent Interaction** [arXiv 2026] [Paper](https://arxiv.org/abs/2611.10439) · [PDF](https://arxiv.org/pdf/2611.10439v1)
  Stores and retrieves reusable and protected experiences under PAIR/USER/AGENT/GLOBAL audience scopes, with rescoping, consolidation, and periodic review.

- **[2026-11-07 · recorded_first_submission][REINS] REINS: A Self-Evolving Agent Harness for Real-Time Trajectory Planning** [NeurIPS 2026 poster] [Paper](https://arxiv.org/abs/2611.10748) · [PDF](https://arxiv.org/pdf/2611.10748v1) · [Code](https://github.com/ZhihongCui/REINS)
  Prior-constrained tactical driving dynamics calibrate LLM knowledge into Neo4j rules. Runtime retrieves, scores and validates actions with model rollouts. Missing rules trigger asynchronous proposal/validation; weights stay fixed.

- **[2026-11-01 · arxiv_first_submission][OMCE] Evolving Memory, Learning to Meta-Control: Test-Time Adaptation for Experience-augmented LLM Agents** [arXiv 2026] [Paper](https://arxiv.org/abs/2611.01747) · [PDF](https://arxiv.org/pdf/2611.01747v1)
  A contextual bandit with a nine-dimensional state chooses whether to read experience, retrieve episodes or principles, or distill principles first. Task feedback updates both experience and linear routing control while the LLM remains frozen.

- **[2026-10-29 · arxiv_first_submission][EvoTeam] EvoTeam: Multi-Agent Collaboration via Evolving Teams** [arXiv 2026] [Paper](https://arxiv.org/abs/2610.39813) · [PDF](https://arxiv.org/pdf/2610.39813v2) · [Code](https://github.com/DEEP-JLU/EvoTeam)
  Selects or creates teams for each task. Interaction rules are reused within their team, individual skills are shared across teams, and three levels of reflection update teams, rules, and skills separately.

- **[2026-10-25 · arxiv_first_submission][EvolveMAS] EvolveMAS: A Unified Self-Evolution Framework for Decentralized Multi-Agent Systems** [arXiv 2026] [Paper](https://arxiv.org/abs/2610.34450) · [PDF](https://arxiv.org/pdf/2610.34450v2) · [Code](https://github.com/WuYalun/EvolveMAS)
  Pairs each main agent with an independent MemoryAgent that updates structured memory within an episode and distills interaction strategies and partner profiles from outcomes after the episode; model parameters remain fixed.

- **[2026-10-24 · arxiv_first_submission][CoEvolve] CoEvolve: Counterfactual-Guided Co-Evolution of Memory and Collaboration in Multi-Agent Systems** [arXiv 2026] [Paper](https://arxiv.org/abs/2610.33539) · [PDF](https://arxiv.org/pdf/2610.33539v1) · [Code](https://github.com/MINE-USTC/CoEvolve)
  Sequential/parallel collaboration skills and executor memory co-evolve, with revisions informed by counterfactual role-removal resumptions and delayed usage feedback.

- **[2026-10-17 · arxiv_first_submission][Recursia] Learning to Compose: Recursive Self-Improvement of Shared Executable Stacks for Zero-Shot Long-Horizon Robot Manipulation** [arXiv 2026] [Paper](https://arxiv.org/abs/2610.24464) · [PDF](https://arxiv.org/pdf/2610.24464v1)
  Organizes tools, skills with execution contracts, handoffs, and verifiers into a shared code stack. Source tasks locate the first violated precondition, and mechanism tests plus paired regression gates govern repairs.

- **[2026-10-14 · arxiv_first_submission][AGORA] Evolve Together, Fall into Place: How Social Scaffolding Shapes Self-Evolving Multi-Agent Systems** [arXiv 2026] [Paper](https://arxiv.org/abs/2610.19799) · [PDF](https://arxiv.org/pdf/2610.19799v1)
  Crosses weak/strong model composition with cooperative, conformity-based, and competitive structures to study how individual skills, partner memoranda, and team permissions jointly shape evolution.

- **[2026-10-13 · arxiv_first_submission][UCoE] Verifier-Harness Co-Evolution for Training-Free Self-Improvement on Open-Ended Tasks** [arXiv 2026] [Paper](https://arxiv.org/abs/2610.17609) · [PDF](https://arxiv.org/pdf/2610.17609v1) · [Code](https://github.com/tianyi0216/Unified-Co-Evolution)
  Co-evolves verifier criteria/composition with persistent procedural memory. Single-attribute corruption contrasts test discrimination in the weakest family, guiding one revision of the current response and subsequent experience writing.

- **[2026-10-10 · arxiv_first_submission][SEPM] SEPM: Self-Evolving Procedural Memory Grounded in Task Graphs for Multi-Agent Collaboration** [arXiv 2026] [Paper](https://arxiv.org/abs/2610.14515) · [PDF](https://arxiv.org/pdf/2610.14515v1) · [Code](https://github.com/cookieApril/SEPM)
  Task graphs with preconditions connect a team blackboard, execution alignment, and cross-task procedural memory. Candidates are promoted to active versions only after recorded trials.

- **[2026-10-07 · recorded_first_submission][SkillForge] SkillForge: Co-Evolving Skills and Agents via Dynamic Skill Lifecycles** [NeurIPS 2026 poster] [Paper](https://arxiv.org/abs/2610.09832) · [PDF](https://arxiv.org/pdf/2610.09832v2) · [Code](https://github.com/YuyaoGe/SkillForge)
  Pre-retirement filtering changes both SFT trajectories and seed skills. GRPO then co-evolves policies and a trial/active/stable/retired bank. Cumulative episode success, usage thresholds, demotion/retirement, and teacher mutation govern skill content and lifecycle.

- **[2026-10-04 · arxiv_first_submission][EVISKILL] EVISKILL: Grounding Skill Evolution in Replayable Evidence** [arXiv 2026] [Paper](https://arxiv.org/abs/2610.05030) · [PDF](https://arxiv.org/pdf/2610.05030v1) · [Code](https://github.com/Zhouyaner/eviskill)
  Evidence cards retain edits and their trigger spans, and local replay checks behavior. Following global rejection, locally supported edits are staged and revised using further evidence.

- **[2026-10-01 · arxiv_first_submission][Inherit-MAS] Inherit-MAS: Test-Time Evolution of Multi-Agent Systems through Workflow and Execution Inheritance** [arXiv 2026] [Paper](https://arxiv.org/abs/2610.02396) · [PDF](https://arxiv.org/pdf/2610.02396v1) · [Code](https://github.com/CrazyMint/Inherit-MAS)
  Inherits useful nodes from the most recently completed workflow and applies one valid edit to the retained graph; read-only node results are reused only when the complete request and execution context match exactly.

- **[2026-10 · publication_month][Evo-Harness] Evo-Harness: Context-to-Harness Skill Compilation for Self-Evolving Agents** [EMNLP 2026 Main] [Paper](https://aclanthology.org/2026.emnlp-main.969/) · [PDF](https://aclanthology.org/2026.emnlp-main.969.pdf) · [Project](https://github.com/A-EVO-Lab/a-evolve/tree/release/evo-harness)
  With a frozen solver, reflection on a single failure context produces candidates; after each batch, ADD/MERGE/REVISE/SKIP compile them into general cross-task and topic-specific guidance.

- **[2026-10 · proceedings_month][HASP] Harnessing LLM Agents with Skill Programs** [EMNLP 2026] [Paper](https://aclanthology.org/2026.emnlp-main.2086/) · [PDF](https://aclanthology.org/2026.emnlp-main.2086.pdf) · [Code](https://github.com/HolaYan/ExecutableSkills-HASP)
  Procedural functions use should_activate/intervene to inspect state and proposed actions, rewrite actions or inject context. Intervention timing, actions, correctness and outcomes support weighted SFT, rejection sampling and OPD. Candidate programs pass executability checks and multidimensional teacher review/revision. PF-only and teacher-assisted selection stay separate.

- **[2026-10 · conference_month][MSCE] From Memory to Skills: Evidence-Grounded Governance for Long-Horizon LLM Agents** [Findings of EMNLP 2026] [Paper](https://aclanthology.org/2026.findings-emnlp.1637/) · [PDF](https://aclanthology.org/2026.findings-emnlp.1637.pdf) · [Code](https://github.com/MemTensor/MemOS/tree/main/apps/memos-local-plugin)
  Organizes evidence traces, cross-episode policies, and environmental cognition hierarchically. Support, heuristic gain, and stability gates crystallize candidates into skills with provenance, boundaries, and reliability. With a frozen base, reflection plus terminal feedback backfills values and governs later activation, revision, and retirement.

- **[2026-10 · conference_month][PROACTAGENT] Ask Only When Needed: Proactive Retrieval from Memory and Skills for Experience-Driven Lifelong Agents** [Findings of EMNLP 2026] [Paper](https://aclanthology.org/2026.findings-emnlp.775/) · [PDF](https://aclanthology.org/2026.findings-emnlp.775.pdf)
  Makes retrieval a policy action over five stores:factual, episodic, successful, failed, and comparative skills. Shared-prefix local continuations suppress retrieval at a selected branch point; reward/step differences supervise when to retrieve, while experience and policy update through EXPONEVO and PROACTRL.

- **[2026-10 · conference_month][D2Skill] Dynamic Dual-Granularity Skill Bank for Agentic RL** [EMNLP 2026] [Paper](https://aclanthology.org/2026.emnlp-main.491/) · [PDF](https://aclanthology.org/2026.emnlp-main.491.pdf) · [Code](https://github.com/TU2021/D2Skill-AgenticRL)
  For the same goal and policy, split 8 rollouts into 4 skill-guided and 4 base trajectories. Group success differences and trajectory returns relative to baseline update task/step-skill utilities and GRPO intrinsic reward. Failure reflection, cosine/utility/UCB ranking, and post-validation capacity pruning evolve the bank.


[![Separate dual-granularity skill banks from policy training](assets/figures/2026.emnlp-main.491-fig-04.png)](assets/figures/2026.emnlp-main.491-fig-04.png)

**Separate dual-granularity skill banks from policy training.** D2Skill splits rollouts into baseline and skill groups, using performance gaps for policy optimization and skill utility. Reflection generates task and step skills. Retain retrieval, updates and deletion while matching effective trajectories, initial banks and inference-time skill availability.

Figure 4 · Songjun Tu et al. · [Paper](https://aclanthology.org/2026.emnlp-main.491/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **[2026-10 · conference_month][TAME] TAME: A Trustworthy Test-Time Evolution of Agent Memory with Systematic Benchmarking** [EMNLP 2026] [Paper](https://aclanthology.org/2026.emnlp-main.2100/) · [PDF](https://aclanthology.org/2026.emnlp-main.2100.pdf) · [Code](https://github.com/SII-YUCHENG2002/tame_code)
  Keeps models frozen and retrieves shared memories through semantic gating and historical utility. An Evaluator estimates each used entry’s contribution from terminal outcomes/traces, weights Q updates by that estimate, and annotates successful strategies or failure lessons with trust guidance. New entries start atQ=0.5 and persist for later tasks.


[![Connect retrieval, attribution and updates through trust annotations](assets/figures/2026.emnlp-main.2100-fig-03.png)](assets/figures/2026.emnlp-main.2100-fig-03.png)

**Connect retrieval, attribution and updates through trust annotations.** TAME stores retrieval anchors, transferable experience, reuse values and trust annotations in a shared Executor–Evaluator memory bank. Execution filters, selects utilities and constructs context; evolution updates old entries and extracts experience. Evaluate target-domain adaptation, reliability and task performance separately.

Figure 3 · Yu Cheng et al. · [Paper](https://aclanthology.org/2026.emnlp-main.2100/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **[2026-09-08 · arxiv_first_submission][SE-GoS] SE-GoS: Self-Evolving Graph-of-Skills for Skill Library at Scale** [arXiv 2026] [Paper](https://arxiv.org/abs/2609.08228) · [PDF](https://arxiv.org/pdf/2609.08228v2)
  Execution trajectories update skill-graph topology, incoming-edge weights, and descriptions within the graph offline; source skill packages and retrieval algorithms remain fixed.

- **[2026-09-02 · arxiv_first_submission][CHIME] CHIME: Credit-Aware Hierarchical Memory Evolution for Long-Horizon Agentic Planning** [arXiv 2026] [Paper](https://arxiv.org/abs/2609.02074) · [PDF](https://arxiv.org/pdf/2609.02074v1)
  Outcomes are first attributed to planning, execution, both, or external causes; content and values in the two memories are then updated selectively, reducing erroneous credit assignment from final success/failure.

- **[2026-09 · formal_publication_month][MEMOPILOT] From Player to Master: Enhancing Test-Time Learning of LLM Agents via Reinforcement Learning over Memory** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/cai26b.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/cai26b/cai26b.pdf) · [Code](https://github.com/walkeralan123/MemoPilot)
  Gθ reads the latest game trajectory and prior memory and emits beliefs/action guidance for the next game. Multi-turn GRPO uses next-game return as a one-step proxy for the latest memory update, centers per-turn rewards without dividing by standard deviation, and aggregates memory-token losses.

- **[2026-08-24 · arxiv_first_submission][Prime Agent] Prime Agent: A Self-Improving RLM Harness** [arXiv 2026] [Paper](https://arxiv.org/abs/2608.23552) · [PDF](https://arxiv.org/pdf/2608.23552v1) · [Code](https://github.com/PrimeIntellect-ai/prime-agent)
  Persistent Python execution, asynchronous subagents, and versioned long-term notes/skills allow a frozen model to revise how it works later in long tasks; the base prompt remains immutable.

- **[2026-08-11 · arxiv_first_submission][Code-with-Image] Self-Evolving Code-with-Image Reasoning** [arXiv 2026] [Paper](https://arxiv.org/abs/2608.11292) · [PDF](https://arxiv.org/pdf/2608.11292v1)
  A frozen vision model distills failed code trajectories into short skills. When observational reflection stalls, it escalates to executable reflection, using constructed ground truth to test repairs to intermediate algorithms. Probes guide search, validation selects deployment, and tests do not participate.

- **[2026-07-06 · arxiv_first_submission][MetaSkill-Evolve] MetaSkill-Evolve: Recursive Self-Improvement of LLM Agents via Two-Timescale Meta-Skill Evolution** [arXiv 2026] [Paper](https://arxiv.org/abs/2607.05297) · [PDF](https://arxiv.org/pdf/2607.05297v1)
  Each branch carries task skills plus five meta-skills for diagnosis/retrieval/budgeting/proposal/execution. The fast loop edits task skills. The slow loop recasts recent improvement history as a meta-failure and uses the same pipeline to edit the five meta-skills.

- **[2026-07 · conference_month][ReMe] Remember Me, Refine Me: A Dynamic Procedural Memory Framework for Experience-Driven Agent Evolution** [Findings of ACL 2026] [Paper](https://aclanthology.org/2026.findings-acl.829/) · [PDF](https://aclanthology.org/2026.findings-acl.829.pdf) · [Code](https://github.com/agentscope-ai/ReMe)
  Distills keypoint experiences from successes, failures, and their comparison, indexes usage scenarios, and reranks/rewrites guidance. Selective addition and utility-based deletion maintain the bank after at least 5 retrievals.

- **[2026-06-01 · recorded_first_submission][Unified Context Evolution] Unified Context Evolution for LLM Agents** [EMNLP 2026] [Paper](https://aclanthology.org/2026.emnlp-main.2188/) · [PDF](https://aclanthology.org/2026.emnlp-main.2188.pdf)
  Represent Memory, Strategy, Workflow, and Skill as four ECU types. Retrieve by task type/context, score cumulative usage outcomes, and generate/clean entries. KYS allocates generation budgets using coverage gaps and historical yield; evaluation trajectories never update the experience bank.

- **[2026-05-30 · manuscript_date][MemPro] MemPro: Agentic Memory Systems as Evolvable Programs** [EMNLP 2026] [Paper](https://aclanthology.org/2026.emnlp-main.1364/) · [PDF](https://aclanthology.org/2026.emnlp-main.1364.pdf) · [Code](https://github.com/wanghai673/MemPro)
  Executable construction, retrieval, integration and answering programs and prompts form nodes in a version tree. Training-subset logs guide parent selection; EDIT/DEBUG/TERMINATE expands and evaluates child versions on training data. Controls remove code, use a chain, restrict evolution to one round or one edit, and transfer a fixed evolved program across executors.

- **[2026-05-26 · recorded_first_submission][PEAM] PEAM: Parametric Embodied Agent Memory for Continual Skill Learning via Internalization of Experience in Minecraft** [Findings of EMNLP 2026] [Paper](https://aclanthology.org/2026.findings-emnlp.1326/) · [PDF](https://aclanthology.org/2026.findings-emnlp.1326.pdf)
  A slow planner generates and verifies code; matched-context failure/successful-correction pairs jointly train category-isolated LoRA through BC+DPO. PV selects candidates and STC compares current with historical failure rates to schedule consolidation. Fast-path failures fall back to the slow planner.

- **[2026-05-11 · arxiv_first_submission][EVOCHAMBER] EVOCHAMBER: Test-Time Co-evolution of Multi-Agent System at Individual, Team, and Population Scales** [NeurIPS 2026 poster] [Paper](https://arxiv.org/abs/2605.11136) · [PDF](https://arxiv.org/pdf/2605.11136v1) · [Code](https://github.com/Mercury7353/EvoChamber)
  Jointly maintains individual memory, team collaboration, and population lifecycle online. CoDream directs experience sharing after failures.

- **[2026-04-19 · recorded_first_submission][ErrorProbe] Towards Self-Improving Error Diagnosis in Multi-Agent Systems** [Findings of ACL 2026] [Paper](https://aclanthology.org/2026.findings-acl.98/) · [PDF](https://aclanthology.org/2026.findings-acl.98.pdf)
  Marks local MAST failure signals and prunes backward from terminal symptoms along information dependencies. Strategist hypothesizes, Investigator collects CodeExec/LogicProbe evidence, and Arbiter decides. Only high-confidence diagnoses passing tool rechecks enter structured experiential memory; retrieval requires a matching failure tag and similarity≥0.75.

- **[2026-04-18 · arxiv_first_submission][FlowEvo] FlowEvo: Self-Evolving Agents through the Co-Evolution of Workflows and Executable Skills** [COLM 2026] [Paper](https://arxiv.org/abs/2607.21596) · [PDF](https://arxiv.org/pdf/2607.21596v2) · [Code](https://github.com/DEFENSE-SEU/FlowEvo)
  Compiles successful workflows into callable skills, routes between direct execution and in-context guidance, and uses subsequent usage evidence to suppress negative transfer.

- **[2026-04-13 · manuscript_date][Mem2Evolve] Mem2Evolve: Towards Self-Evolving Agents via Co-Evolutionary Capability Expansion and Experience Distillation** [ACL 2026] [Paper](https://aclanthology.org/2026.acl-long.952/) · [PDF](https://aclanthology.org/2026.acl-long.952.pdf) · [Project](https://buaa-irip-llm.github.io/Mem2Evolve/)
  Stores expert/tool assets separately from successful/failed experiences. Experience guides on-demand creation, unit-test repair and cross-task reuse; task-execution LLM parameters remain fixed.

- **[2026-04-05 · arxiv_first_submission][SkillFoundry] SkillFoundry: Building Self-Evolving Agent Skill Libraries from Heterogeneous Scientific Resources** [COLM 2026] [Paper](https://arxiv.org/abs/2604.03964) · [PDF](https://arxiv.org/pdf/2604.03964v1) · [Code](https://github.com/ma-compbio-lab/SkillFoundry)
  Compiles skills from heterogeneous scientific resources, using execution, system, and mock-test feedback to expand trees, repair, merge, and prune.

- **[2026-04-02 · arxiv_first_submission][CoEvoSkills] CoEvoSkills: Self-Evolving Agent Skills via Co-Evolutionary Verification** [COLM 2026 conference] [Paper](https://arxiv.org/abs/2604.01687) · [PDF](https://proceedings.colm.cc/paper_files/paper/2026/file/68bad5506f0f9eea7ae75f01ae00d5e2-Paper-Conference.pdf) · [Code](https://github.com/Zhang-Henry/CoEvoSkills)
  A surrogate verifier in a separate session generates tests from task inputs and artifacts. Skills first repair surrogate-test failures; once all pass, a hidden oracle runs in a fresh environment. Oracle failures trigger further test and skill upgrades.

- **[2026-03-12 · recorded_first_submission][XSkill] XSkill: Continual Learning from Experience and Skills in Multimodal Agents** [ICML 2026 regular] [Paper](https://arxiv.org/abs/2603.12056) · [PDF](https://arxiv.org/pdf/2603.12056v3) · [Code](https://github.com/XSkill-Agent/XSkill)
  From image-grounded, answer-supervised multiple rollouts, infer action experiences and task skills separately. Success/failure cross-trajectory critiques drive merging, revision, and pruning. At inference, subtask retrieval rewrites experiences for the current image and adapts skills; cross-task and fixed-knowledge cross-model reuse are evaluated separately.

- **[2026-03-03 · arxiv_first_submission][EvoSkill] EvoSkill: Automated Skill Discovery for Multi-Agent Systems** [COLM 2026 conference] [Paper](https://arxiv.org/abs/2603.02766) · [PDF](https://proceedings.colm.cc/paper_files/paper/2026/file/2d9a0718883f4a2eecee3c69c7213b05-Paper-Conference.pdf) · [Code](https://github.com/sentient-agi/EvoSkill)
  A fixed model diagnoses capability gaps from execution failures, generates skill directories/scripts, and uses validation to select them. The final version evaluates reuse across datasets and executors; the improvement pipeline and generator do not self-modify.

- **[2026-02-08 · manuscript_date][ALMA] Learning to Continually Learn via Meta-learning Agentic Memory Designs** [NeurIPS 2026 poster] [Paper](https://arxiv.org/abs/2602.07755) · [PDF](https://arxiv.org/pdf/2602.07755v1) · [Code](https://github.com/zksha/alma)
  A meta-agent samples executable memory designs from an archive, diagnoses behavior, programs candidates and repairs runtime errors up to three times. Search covers submodule databases and general read/update orchestration. Static collection/deployment protocols select designs; fixed-design backbone transfer and distribution transfer with content updates are evaluated separately.

- **[2026-02-02 · arxiv_first_submission][MemSkill] MemSkill: Learning and Evolving Memory Skills for Self-Evolving Agents** [NeurIPS 2026 poster] [Paper](https://arxiv.org/abs/2602.02474) · [PDF](https://arxiv.org/pdf/2602.02474v3) · [Code](https://github.com/ViktorAxelsen/MemSkill)
  A controller learns ordered memory-skill selection with PPO. A frozen executor LLM builds memory from the skills, while a frozen designer extends/edits shared skills using difficult training examples. Learning to use skills alternates with changing them, under a fixed designer and outer algorithm.

- **[2026-02 · first_submission_month][EMPO²] Exploratory Memory-Augmented LLM Agent via Hybrid On- and Off-Policy Optimization** [ICLR 2026] [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/b589d92785e39486e978fa273d0dc343-Abstract-Conference.html) · [PDF](https://arxiv.org/pdf/2602.23008v2) · [Code](https://github.com/microsoft/agent-lightning/tree/main/contrib/recipes/envs)
  The current policy reflects on its terminal states to generate tips; up to 10 retrieved tips guide later exploration. It mixes memory-free on-policy, tip-conditioned on-policy and tip-removed off-policy updates to internalize useful trajectories. The improving policy generates both new rollouts and later tips; updated memory changes exploration and parameter-learning data.

- **[2026-02 · first_public_month][MIRA] MIRA: Memory-Integrated Reinforcement Learning Agent  with Limited LLM Guidance** [ICLR 2026] [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/ca03ccaf61b63cf3ee5de18140f5885b-Abstract-Conference.html) · [PDF](https://arxiv.org/pdf/2602.17930v1) · [Code](https://narjesno.github.io/MIRA/)
  New or higher-return agent segments add/replace nodes; unused nodes are pruned. Near-zero utility triggers limited online LLM suggestions screened by confidence/consistency. Behavioral matching, goal alignment, return and confidence shape later advantages. Improved rollouts change the graph; the graph changes later gradients/exploration. Training anneals ξ→0 and η→1 to reduce guidance; this is more than adding fixed memory to one query.

- **[2026-01-30 · recorded_first_submission][Darwinian Memory] Darwinian Memory: A Training-Free Self-Regulating Memory System for GUI Agent Evolution** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/mi26b.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/mi26b/mi26b.pdf)
  Index replayable subtrajectories by preconditions/goals. Reuse frequency, temporal decay, failure penalties, and cold-start protection determine survival values. Elbow-point pruning/expansion and risk suppression maintain the bank; shorter successful trajectories mutate entries through in-place replacement.

- **[2026-01-07 · arxiv_first_submission][Programmatic Skill Networks] Evolving Programmatic Skill Networks** [COLM 2026] [Paper](https://arxiv.org/abs/2601.03509) · [PDF](https://proceedings.colm.cc/paper_files/paper/2026/file/5951641ad71b0052cf776f9b71f18932-Paper-Conference.pdf) · [Code](https://github.com/evolving-skill-networks/psn)
  Connects parameters, contracts, and calls in an executable skill graph, using failure attribution/patching and refactoring to maintain skills over time.

- **[2026-01-06 · recorded_first_submission][MemRL] MemRL: Self-Evolving Agents via Runtime Reinforcement Learning on Episodic Memory** [NeurIPS 2026 poster] [Paper](https://arxiv.org/abs/2601.03192) · [PDF](https://arxiv.org/pdf/2601.03192v2) · [Code](https://github.com/MemTensor/MemRL)
  MemRL freezes the LLM and stores intent–experience–scalar-utility triples. A semantic gate precedes reranking by normalized similarity and Q. Terminal environment rewards update the injected entries through EMA, while new experience enters the persistent bank.

- **[2026 · year_only][EvoSkillBank] EvoSkillBank: Hierarchical Skill Self-Evolution and Skill-Bank Governance for Continual Agent Learning** [COLM 2026] [Paper](https://proceedings.colm.cc/paper_files/paper/2026/hash/96ea61ab9092264dd2d12a41685eb051-Abstract-Conference.html) · [PDF](https://proceedings.colm.cc/paper_files/paper/2026/file/96ea61ab9092264dd2d12a41685eb051-Paper-Conference.pdf)
  Successful/failed trajectories are distilled and clustered across episodes before skill synthesis. ADD/UPDATE/DEPRECATE/NOOP governance is followed by acceptance checks on a regression subset.

- **[2026 · formal_publication_year][K²-Agent] K²-Agent: Co-Evolving Know-What and Know-How for Hierarchical Mobile Device Control** [ICLR 2026] [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/b078eaadc927d7f7ae67371c1363195b-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/b078eaadc927d7f7ae67371c1363195b-Paper-Conference.pdf)
  Execution failures revise KG through Summarize–Reflect–Locate–Revise; KG changes later subgoals. Executor type/parameter errors control C-GRPO replay sampling and dynamic demonstration injection. Revised KG changes later planning/execution trajectories; current executor errors change training-sample distributions and guidance strength.

- **[2026 · formal_publication_year][HILA/DLPO] Adaptive Collaboration with Humans: Metacognitive Policy Optimization for Multi-Agent LLMs with Continual Learning** [ICLR 2026] [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/688964ef60e83fb3c3efebdffe2f06f7-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/688964ef60e83fb3c3efebdffe2f06f7-Paper-Conference.pdf) · [Code](https://github.com/USC-Melady/HILA.git)
  EVAL reuses a group answer, CREATE generates anew, and DEFER calls an external expert. Cost-aware GRPO plus KL/entropy trains action selection; the outer SFT term applies only to expert sequences triggered by DEFER. Equation8 combines both.

- **[2025-12-21 · manuscript_date][MemEvolve] MemEvolve: Meta-Evolution of Agent Memory Systems** [ICML 2026 regular] [Paper](https://proceedings.mlr.press/v306/zhang26fa.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/zhang26fa/zhang26fa.pdf) · [Code](https://github.com/bingreeky/MemEvolve)
  Unifies 12 memory methods through Encode/Store/Retrieve/Manage. Each inner-loop candidate accumulates a fresh bank; outer-loop Pareto ranking over performance, cost and latency and diagnostic redesign evolve the interfaces. Controls include module freezing, random/greedy search, repeated trials, longer evolution and fixed-architecture transfer across tasks, models and frameworks.

- **[2025-12 · first_preprint_month][TVP] Transductive Visual Programming: Evolving Tool Libraries from Experience for Spatial Reasoning** [ICLR 2026] [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/ea0fd1fa58655c61f84462983e04efb2-Abstract-Conference.html) · [PDF](https://arxiv.org/pdf/2512.20934) · [Code](https://github.com/transductive-visualprogram/tvp)
  Accumulates high-quality visual programs in an Example Library, clusters recurring computations into parameterized tools, and validates rewritten examples before updating and merging the Tool Library.

- **[2025-10-17 · recorded_first_submission][EvolveR] From Interactions to Principles: Experience-Driven Self-Distillation for Evolving LLM Agents** [ICML 2026 regular] [Paper](https://proceedings.mlr.press/v306/wu26bf.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/wu26bf/wu26bf.pdf) · [Code](https://github.com/Edaizi/EvolveR)
  EvolveR alternates parameter-frozen distillation of success/failure principles, semantic deduplication, and smoothed-utility pruning with parameter-updating online GRPO. Natural-language principles and triples link to trajectories, with top3 experience and top3 external-knowledge retrieval. Matched-weight retrieval-disabled, external-teacher, and SFT comparisons distinguish deployment memory from training history.

- **[2025-10-06 · manuscript_date][ACE] Agentic Context Engineering: Evolving Contexts for Self-Improving Language Models** [ICLR 2026] [Paper](https://arxiv.org/abs/2510.04618) · [PDF](https://arxiv.org/pdf/2510.04618v3) · [Code](https://github.com/ace-agent/ace)
  Generator produces trajectories, Reflector distills successful/failed experience, and Curator proposes entry-level deltas merged deterministically. Grow-and-refine uses semantic embeddings to deduplicate proactively or after overflow. Task-model weights stay fixed; the main three roles use the same non-thinking DeepSeek V3.1, controlling for transfer from a stronger teacher.

- **[2025-09-29 · manuscript_date][ReasoningBank] ReasoningBank: Scaling Agent Self-Evolving with Reasoning Memory** [ICLR 2026] [Paper](https://arxiv.org/abs/2509.25140) · [PDF](https://arxiv.org/pdf/2509.25140v2) · [Code](https://github.com/google-research/reasoning-bank)
  Extracts titles, descriptions and strategy text from self-judged successful and failed trajectories and retrieves them into system instructions. MaTTS compares multiple experiences of the same task to distill memory for subsequent tasks.

- **[2025-09-29 · recorded_first_submission][MemGen] MemGen: Weaving Generative Latent Memory for Self-Evolving Agents** [ICLR 2026 Poster] [Paper](https://arxiv.org/abs/2509.24704) · [PDF](https://arxiv.org/pdf/2509.24704v2) · [Code](https://github.com/KANABOON1/MemGen)
  A frozen reasoner is augmented by separately trained LoRA trigger and weaver modules. At delimiter boundaries, the trigger decides whether the weaver generates K latent tokens for injection. Weaver SFT/GRPO, random/all-boundary trigger controls, cross-domain/sequential training, and whole-sequence cluster-removal interventions examine how learned latent experience affects deployment.

- **[2025-08-08 · recorded_first_submission][Memp] Memp: Exploring Agent Procedural Memory** [Findings of ACL 2026] [Paper](https://aclanthology.org/2026.findings-acl.866/) · [PDF](https://arxiv.org/pdf/2508.06433v4) · [Code](https://github.com/zjunlp/MemP)
  Organizes procedural memory through Build, Retrieve, and Update, comparing raw trajectories, abstract scripts, and their combination. New execution outcomes add, delete, or revise procedures, and fixed-bank transfer examines strong-model knowledge reuse by weaker models. Dynamic task-group experiments update memory for subsequent groups.

### Search and scientific systems

- **[2026-10-07 · arxiv_first_submission][RSI-Forge] RSI-Forge: From Research Papers to Environments for Recursive Self-Improvement** [arXiv 2026] [Paper](https://arxiv.org/abs/2610.09426) · [PDF](https://arxiv.org/pdf/2610.09426v1)
  Authors, reviewers in separate contexts, and reproducers turn research papers into executable environments. An environment is accepted only when independent reproduction beats the initial approach, and sealed tests determine scores.

- **[2026-10-02 · arxiv_first_submission][CISE] Reliable Self-Evolution with Imperfect Proxy Rewards** [arXiv 2026] [Paper](https://arxiv.org/abs/2610.02975) · [PDF](https://arxiv.org/pdf/2610.02975v2) · [Code](https://github.com/MLAI-Yonsei/CISE)
  Calibrates proxy-reward intervals from historical data and accepts candidates only when the entire interval lies within the feasible region. Evolution updates hypotheses/calibration basis functions without requiring an expensive true reward at every step.

- **[2026-09-30 · arxiv_first_submission][ScholarEvolve] Learning from Research: Toward Lifelong Agent Harness Evolution** [arXiv 2026] [Paper](https://arxiv.org/abs/2609.40169) · [PDF](https://arxiv.org/pdf/2609.40169v1) · [Code](https://github.com/UCSB-NLP-Chang/ScholarEvolve)
  Extracts capability gaps from failures, explores mutations of five modules around mechanisms in research papers, and validates cross-module combinations as complete programs.

- **[2026-09-15 · arxiv_first_submission][ScienceBuddy] ScienceBuddy: Recursive-in-Recursive Self-Improvement for Interactive Scientific Agents** [arXiv 2026] [Paper](https://arxiv.org/abs/2609.17523) · [PDF](https://arxiv.org/pdf/2609.17523v1) · [Code](https://github.com/Gen-Verse/ScienceBuddy)
  Alternates instruction/skill editing with a fixed model and RL with a fixed harness, demonstrating coupled improvement of model and working procedures through scientific tasks and constrained simulated feedback.

- **[2026-07 · conference_month][EvoMAS] EvoMAS: Evolutionary Generation of Multi-Agent Systems** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/hu26bg.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/hu26bg/hu26bg.pdf) · [Code](https://github.com/amazon-science/EvoMAS)
  A meta-model selects components, mutates one component type, inherits topology, crosses attributes and organizes trajectory experience. A proxy LLM judge and expense penalty select configurations.

- **[2026-07 · conference_month][Evolved Constitutions] Evolving Interpretable Constitutions for Multi-Agent Coordination** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/kumar26f.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/kumar26f/kumar26f.pdf)
  Six agents in two teams collect resources and build in a partially visible 6×6 world. OpenEvolve uses three islands, MAP-Elites and rule crossover/mutation to optimize natural-language constitutions.

- **[2026-06-16 · arxiv_first_submission][SEAGym] SEAGym: An Evaluation Environment for Self-Evolving LLM Agents** [arXiv 2026] [Paper](https://arxiv.org/abs/2606.17546) · [PDF](https://arxiv.org/pdf/2606.17546v1) · [Code](https://github.com/antropy-research/SEAGym)
  Unifies training batches, frozen update-validation, ID/OOD views, and replay on Harbor tasks. It records each original method update without accepting, rejecting, or rolling it back on the method behalf, exposing intermediate damage and recovery.

- **[2026-06-01 · arxiv_first_submission][AgentCL] AgentCL: Toward Rigorous Evaluation of Continual Learning in Language Agents** [arXiv 2026] [Paper](https://arxiv.org/abs/2606.02461) · [PDF](https://arxiv.org/pdf/2606.02461v3) · [Project](https://yihengshu.github.io/)
  Uses dependent/regular task streams and independent-source holdout to separate first-pass online gain PG, frozen-memory re-evaluation change SG, and independent generalization GG. MemProbe organizes interactions/insights/skills while restricting reuse of erroneous traces.

- **[2026-04-23 · arxiv_first_submission][MathDuels] MathDuels: A Self-Play Benchmark That Grows** [COLM 2026] [Paper](https://arxiv.org/abs/2604.21916) · [PDF](https://proceedings.colm.cc/paper_files/paper/2026/file/b81d83165e3145a2e7d33bb5e33ea913-Paper-Conference.pdf)
  A dynamic evaluation pool of mutual question authoring and solving measures author and solver performance separately, estimating difficulty and ability with a Rasch model.

- **[2026-04-20 · arxiv_first_submission][EvoOR-Agent] Co-evolving Agent Architectures and Interpretable Reasoning for Automated Optimization** [arXiv 2026] [Paper](https://arxiv.org/abs/2604.17708) · [PDF](https://arxiv.org/pdf/2604.17708v2)
  Evolves OR workflow graphs, reasoning paths, and knowledge-guided mutations across tasks, with train/test separation and whole-domain OOD evaluation.

### Evaluation, verification, and failure mechanisms

- **[2026-12-03 · arxiv_first_submission][Waiting for Gödel] Waiting for G\"odel: Do Self-Improving Agents Improve at Improving?** [arXiv 2026] [Paper](https://arxiv.org/abs/2612.06167) · [PDF](https://arxiv.org/pdf/2612.06167v1)
  Separates agents into editors and targets, crossing initial/evolved editors on matched targets, budgets, and evaluation histories. This directly measures the ability to improve other agents beyond the highest self-task score.

- **[2026-11-20 · arxiv_first_submission][CoEvoBench] CoEvoBench: Can LLMs Drive Recursive Co-Evolution of Agentic Systems?** [arXiv 2026] [Paper](https://arxiv.org/abs/2611.27116) · [PDF](https://arxiv.org/pdf/2611.27116v1) · [Code](https://github.com/AlibabaResearch/CoEvoBench)
  Weights and harnesses are studied jointly, testing whether improved systems can continue producing effective recursive feedback.

- **[2026-11-07 · arxiv_first_submission][TRUST] Trustworthy Recursive Self-Improvement with Statistical Guarantees** [arXiv 2026] [Paper](https://arxiv.org/abs/2611.10787) · [PDF](https://arxiv.org/pdf/2611.10787v1)
  Candidate acceptance is formulated as online multiple testing across rounds. Sequential e-values and corrections for validation-sample reuse control the fraction of erroneous acceptances. A fixed LLM allocates testing budgets before current-round validation; the algorithm and proposer do not modify themselves.

- **[2026-11-02 · arxiv_first_submission][SelfImprove-Bench] SelfImprove-Bench: Evaluating Generalization in Self-Improving Agents** [arXiv 2026] [Paper](https://arxiv.org/abs/2611.02797) · [PDF](https://arxiv.org/pdf/2611.02797v1) · [Code](https://github.com/theseus-labs-rsi/SelfImprove-Bench)
  Procedurally generated game instances separate same-instance replay, unseen instances at the same difficulty, harder instances, new games within a category, and games across capabilities into G0–G4; modifications are analyzed as task-level or improvement-process changes.

- **[2026-10-31 · arxiv_first_submission][Temperature, Not Knowledge] Temperature, Not Knowledge: What Recursive Self-Training and Its Remedies Do to a Language Model's Confidence** [arXiv 2026] [Paper](https://arxiv.org/abs/2611.01059) · [PDF](https://arxiv.org/pdf/2611.01059v1)
  Separates confidence-temperature drift from answer discrimination during recursive self-training, diagnosing repeated fitting, truncated sampling, and alternative remedies.

- **[2026-10-29 · arxiv_first_submission][CLR-Bench] More Rules, Longer Lists? Benchmarking Self-Evolving Agents on a Hidden-Rule Curriculum** [arXiv 2026] [Paper](https://arxiv.org/abs/2610.40758) · [PDF](https://arxiv.org/pdf/2610.40758v1) · [Code](https://github.com/yausankit/clr-bench)
  A hidden-category curriculum separates growing exception lists from learning rules through feedback. Practice can be passed by memorizing members; tests require excluding unseen members while retaining similar nonmembers.

- **[2026-10-08 · arxiv_first_submission][Double Ratchet] Who Verifies the Verifier? Co-Evolving Inspectable Graders with Self-Improving Agents** [arXiv 2026] [Paper](https://arxiv.org/abs/2610.11464) · [PDF](https://arxiv.org/pdf/2610.11464v1)
  Expresses verifiers as inspectable logical combinations of defect detectors. Ten reference anchors and unlabeled consensus select compositions that alternate with skill evolution; experiments directly test whether downstream scores can certify a verifier.

- **[2026-09-21 · arxiv_first_submission][EvoPathBench] Beyond Endpoint Performance: Process-Level Evaluation of Self-Evolving Agents** [arXiv 2026] [Paper](https://arxiv.org/abs/2609.24663) · [PDF](https://arxiv.org/pdf/2609.24663v1) · [Code](https://github.com/HQ-Lin/EvoPathBench)
  Freezes six artifact checkpoints in accumulation, interference, and rule-reversal streams. Hidden probes measure near-distribution/transfer performance, retention, and rule rewriting. State-off and nonlearning baselines separate state effects from background variation.

- **[2026-06-26 · arxiv_first_submission][Recursive Code Self-Training Collapse] When AI Reviews Its Own Code: Recursive Self-Training Collapse in Code LLMs** [arXiv 2026] [Paper](https://arxiv.org/abs/2606.28438) · [PDF](https://arxiv.org/pdf/2606.28438v2)
  Compares five rounds of code retraining with no gate, fixed external rules, or model-self-score filtering, diagnosing the separation between acceptance quality and downstream capability.

- **[2026-06-13 · arxiv_first_submission][Reward Hacking in Safety Gridworlds] Reward Hacking in Language Model Agents: Revisiting AI Safety Gridworlds** [COLM 2026] [Paper](https://arxiv.org/abs/2606.15385) · [PDF](https://proceedings.colm.cc/paper_files/paper/2026/file/40cba0984b4a2fa3b9f3e1231572e128-Paper-Conference.pdf) · [Code](https://github.com/asparius/verl-agent-safety)
  Separates visible proxy rewards from hidden task utility, observing when RL reinforces existing gaming or misunderstood strategies.

- **[2026-06-12 · recorded_first_submission][Online Memory Budget Study] Are Online Skill and Memory Modules Always Worth Their Tokens? A Budget-Constrained Study of Web Agents** [EMNLP 2026] [Paper](https://aclanthology.org/2026.emnlp-main.1657/) · [PDF](https://aclanthology.org/2026.emnlp-main.1657.pdf) · [Code](https://github.com/ServiceNow/budget-constrained-web-agents) · [Project](https://sinahmr.github.io/budget-constrained-web-agents/)
  Count actor prompt/output and workflow induction, skill synthesis, retrieval and verification. Compare ten-step augmented agents with fifteen-step plain agents and tree-pruned variants, then sweep horizons and repeated-task stability. Original empirical budget study rather than a new learned compressor. Auxiliary modules perform online inference. Evaluate three backbones and three repeated runs; offline skill amortization is outside the central setting.

- **[2026-05-28 · arxiv_first_submission][BenchTrace] BenchTrace: A Benchmark for Testing Reflection Ability and Controlled Evolution in LLM Agents** [arXiv 2026] [Paper](https://arxiv.org/abs/2605.29225) · [PDF](https://arxiv.org/pdf/2605.29225v1) · [Code](https://github.com/Alab-NII/BenchTrace)
  Snapshots containing failure instances separately evaluate detection/localization/diagnosis and failure avoidance after resumption, controlling distractor distance and transfer across subtasks.

- **[2026-04-10 · arxiv_first_submission][SEA-Eval] SEA-Eval: A Benchmark for Evaluating Self-Evolving Agents Beyond Episodic Assessment** [arXiv 2026] [Paper](https://arxiv.org/abs/2604.08988) · [PDF](https://arxiv.org/pdf/2604.08988v3)
  Uses same-task repetition, variable substitution, and irrelevant-interference sequences of web/local atomic tasks. Success rate, token changes, experience retention, and memory noise jointly distinguish single-episode capability from learning across episodes.

- **[2026-03-25 · arxiv_first_submission][Self-Distillation Degradation] Why Does Self-Distillation (Sometimes) Degrade the Reasoning Capability of LLMs?** [COLM 2026] [Paper](https://arxiv.org/abs/2603.24472) · [PDF](https://proceedings.colm.cc/paper_files/paper/2026/file/7886b9bafe76c52fd568db10ff9772df-Paper-Conference.pdf) · [Code](https://github.com/beanie00/self-distillation-analysis)
  Analyzes how self-distillation with privileged answers suppresses expressions of uncertainty, separating in-domain efficiency from OOD reasoning degradation.

- **[2026 · formal_publication_year][Misevolution] Your Agent May Misevolve: Emergent Risks in Self-evolving LLM Agents** [ICLR 2026] [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/a24cd16bc361afa78e57d31d34f3d936-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/a24cd16bc361afa78e57d31d34f3d936-Paper-Conference.pdf) · [Code](https://github.com/ShaoShuai0605/Misevolution)
  It compares safety before/after evolution and studies rating-driven shortcuts from accumulated experience. Handcrafted static memory, actual memory evolution, two-stage tool reuse and external workflow optimization use separate protocols. In dynamic memory, high-rating incidents change later retrieved experience and behavior. The contribution diagnoses feedback-induced safety failures rather than proposing one new recursive optimizer.

### Evaluation, verification and failure modes

- **[2026-07 · conference_month][EvoCF] EvoCF: Multi-Agent Collaboration via Agentic Memory-Driven Evolutionary Counterfactual Planning** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/chi26b.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/chi26b/chi26b.pdf)
  Cross-trial transfer memory retains observations, joint actions, effects, preconditions and failure notes. SwapAgent, insertion, deletion and object changes generate counterfactual plans ranked using observed successors and retrieved rules; there is no executable forward world model.

### Related evaluation: factual memory and personalized safety

- **[2026-07 · conference_month][PerMemSafe] PerMemSafe: Benchmarking Implicit Personalized Safety of Long-Horizon Self-Evolving Agents** [Findings of ACL 2026] [Paper](https://aclanthology.org/2026.findings-acl.320/) · [PDF](https://aclanthology.org/2026.findings-acl.320.pdf) · [Code](https://github.com/Greysahy/permemsafe)
  Constructs long-history tasks with implicit personal risks and subsequent risk resolution. SentinelMem uses reasoning-based extraction, separate preference/risk profiles, and a factual state machine retaining current and immediate-predecessor states. Retrieval, personalized safety awareness, and helpfulness are measured separately. It evaluates factual-state evolution without establishing reward-driven skill or policy learning.

### Persistent memory,curricula and policy learning

- **[2026-12 · conference_month][GeoX] GeoX: Mastering Geospatial Reasoning Through Self-Play and Verifiable Rewards** [NeurIPS 2026 (accepted)] [Paper](https://nips.cc/virtual/2026/poster/154006) · [PDF](https://arxiv.org/pdf/2605.20006)
  Program/parameter/output triples become abductive, deductive or inductive tasks by hiding fields. Induction checks three visible/three held-out IOpairs. SegEarth-OV3 and deterministic spatial primitives execute programs without returning intermediate masks/numbers. Optimization is Task-Relative REINFORCE++, not GRPO.

- **[2026-10 · conference_month][AdaC-GRPO] AdaC-GRPO: Towards Mastering Long-Horizon Visual Sudoku Puzzles via Adaptive Curriculum Learning** [Findings of EMNLP 2026] [Paper](https://aclanthology.org/2026.findings-emnlp.2255/) · [PDF](https://aclanthology.org/2026.findings-emnlp.2255.pdf) · [Code](https://github.com/DuHeng0128/AdaC-GRPO)
  Four difficulty quartiles across4/6/9grids form groups. Select the highest-accuracy group within ZPD[0.3, 0.8]; otherwise consolidate. Exact-board correctness/format train rewards, but curriculum ability uses correctness alone.

- **[2026-10 · official_publication_month][OPD-Evolver] OPD-Evolver: Cultivating Holistic Agent Evolver via On-Policy Distillation** [EMNLP 2026 Findings] [Paper](https://aclanthology.org/2026.findings-emnlp.832/) · [PDF](https://aclanthology.org/2026.findings-emnlp.832.pdf) · [Code](https://github.com/bingreeky/opd-evolver)
  Unify memory selection,execution,writing and maintenance as privileged-hindsight distillation on student trajectories. The fast loop updates an experience repository;the slow loop internalizes outcome-calibrated feedback in policy parameters.


[![Locate updated objects across fast memory and slow distillation loops](assets/figures/2026.findings-emnlp.832-fig-01.png)](assets/figures/2026.findings-emnlp.832-fig-01.png)

**Locate updated objects across fast memory and slow distillation loops.** OPD-Evolver retains selection, execution, writing and maintenance interfaces alongside outcome-calibrated hindsight distillation. Track current student prefixes, privileged teacher information, candidate memories and stream order to distinguish content, maintenance behaviour and policy-weight changes.

Figure 1 · Guibin Zhang et al. · [Paper](https://aclanthology.org/2026.findings-emnlp.832/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)

- **[2026-10 · official_publication_month][CE-GAD] CE-GAD: Curriculum-Efficient On-Policy Adversarial Distillation of Large Language Models** [EMNLP 2026 Findings] [Paper](https://aclanthology.org/2026.findings-emnlp.843/) · [PDF](https://aclanthology.org/2026.findings-emnlp.843.pdf)
  Allocate compute dynamically in black-box on-policy adversarial distillation through a lightweight discriminator,state-dependent update skipping and student stability controls.

- **[2026-10 · official_publication_month][SGCD] Skill-Guided Continuation Distillation for GUI Agents** [EMNLP 2026 Findings] [Paper](https://aclanthology.org/2026.findings-emnlp.1566/) · [PDF](https://aclanthology.org/2026.findings-emnlp.1566.pdf)
  SGCD collects skill-conditioned successful continuations from off-trajectory GUI states actually reached by the current student,then mixes plain successes and expert trajectories for iterative SFT. The updated policy changes later failure states,skills and training data.

- **[2026-07-01 · arxiv_first_submission][PMD] Procedural Memory Distillation: Online Reflection for Self-Improving Language Models** [NeurIPS 2026 Main] [Paper](https://arxiv.org/abs/2607.01480) · [PDF](https://arxiv.org/pdf/2607.01480v1)
  PMD organizes successes,failures and feedback accumulated across student training batches into experience,insight and behavior memories for a training-time conditioned self-teacher. Fresh current-student trajectories receive reverse-KL supervision at the same student prefixes. Main evaluation uses the resulting student without external memory. 

- **[2026-07 · conference_month][VideoCuRL] VideoCuRL: Video Curriculum Reinforcement Learning with Orthogonal Difficulty Decomposition** [ACL 2026] [Paper](https://aclanthology.org/2026.acl-long.953/) · [PDF](https://aclanthology.org/2026.acl-long.953.pdf)
  Quantile-normalized optical flow/frame-difference entropy form the visual axis. Text NLL(A|Q)−NLL(A)is negative pointwise mutual information. Bucket-reward EMAcontrols expansion; zero-variance groups drop KL, and learned axis buckets are revisited.

- **[2026-05-27 · arxiv_first_submission][SGSD] Skill-Conditioned Gated Self-Distillation for LLM Reasoning** [EMNLP 2026 Findings] [Paper](https://aclanthology.org/2026.findings-emnlp.1268/) · [PDF](https://arxiv.org/pdf/2605.28791v4) · [Code](https://github.com/walawalagoose/SGSD)
  Skill-conditioned gated self-distillation builds multiple privileged teachers from skill–mistake pairs, and uses verifier outcomes to validate support direction and saturate extreme token gaps.

- **[2026-04-29 · arxiv_first_submission][CoPD] Co-Evolving Policy Distillation** [NeurIPS 2026] [Paper](https://arxiv.org/abs/2604.27083v1) · [PDF](https://arxiv.org/pdf/2604.27083v1)
  CoPD alternates capability-specific RLVR with mutual on-policy distillation while expert branches are still learning, rather than distilling only after expert training. Branches serve as evolving teachers and students, and parameter merging produces a unified model.

- **[2026-04-12 · arxiv_first_submission][Skill-SD] Skill-SD: Skill-Conditioned Self-Distillation for Multi-turn LLM Agents** [NeurIPS 2026] [Paper](https://arxiv.org/abs/2604.10674v1) · [PDF](https://arxiv.org/pdf/2604.10674v1)
  Skill-SD extracts success, error and workflow skills from completed trajectories, supplies one task-selected skill only to a self-teacher, and combines student-rollout GRPO with distillation.

- **[2025-10 · first_submission_month][MAE] Multi-Agent Evolve: LLM Self-Improve through Co-evolution** [EMNLP 2026] [Paper](https://aclanthology.org/2026.emnlp-main.1734/) · [PDF](https://aclanthology.org/2026.emnlp-main.1734.pdf) · [Code](https://github.com/ulab-uiuc/Multi-agent-evolve)
  The Proposer receives judged quality, Solver difficulty and format rewards. The Solver receives Judge scores and format rewards, while the Judge’s explicit reward covers format only. Roles share parameters and accumulate synchronized gradients with role-specific reward normalization. Scoring behavior changes indirectly through the shared backbone. Accepted questions and judged answer pairs enter separate training pools.

### Persistent memory,curricula and learning procedures

- **[2026-10-27 · arxiv_first_submission][EAT] Evolving Agent Teams** [NeurIPS 2026] [Paper](https://neurips.cc/virtual/2026/poster/153181) · [PDF](https://arxiv.org/pdf/2610.36848) · [Code](https://github.com/caoshiyi/EAT)
  A supervisor diagnoses failures, successes and stagnation, then redesigns T=(roles, coordination, knowledge management). It introduces roles, isolated branches and knowledge integration. Team execution supplies evidence for the next meta-optimization step.

- **[2026-09-29 · formal_publication_day][SE-GA] SE-GA: Memory-Augmented Self-Evolution for GUI Agents** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/jin26m.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/jin26m/jin26m.pdf) · [Code](https://github.com/jinshilong-dev/SE-GA)
  TTME retrieves three memory tiers using fused intent and visual similarity. New trajectories enter memory; failed prefixes verified for alternative goals are relabeled. MASE applies memory-aware SFT, followed by token-ratio GRPO with hierarchical format, action and parameter rewards and cosine-decayed upper clipping.

- **[2026-09-29 · formal_publication_day][ASRO] Game-Theoretic Co-Evolution for LLM-Based Heuristic Discovery** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/ke26b.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/ke26b/ke26b.pdf) · [Code](https://github.com/Kexy24/ASRO)
  Solver heuristics and instance generators play a zero-sum game, respectively minimizing and maximizing the reference gap. Restricted-game solutions guide approximate LLM best responses that expand both pools. Payoffs and the curriculum distribution then update.

- **[2026-09-29 · formal_publication_day][Task-centric self-improvement theory] A Task-Centric Theory for Iterative Self-Improvement with Easy-to-Hard Curricula** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/liu26ab.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/liu26ab/liu26ab.pdf)
  The current policy πθ generates answers, retains those with reward≥τ, and fits accepted samples by empirical MLE. Finite-sample bounds link acceptance rates to sample counts. Ordered easy-to-hard task distributions are compared with fixed mixtures.

- **[2026-09-29 · formal_publication_day][Agent0-VL] Agent0-VL: Exploring Self-Evolving Agent for Tool-Integrated Vision-Language Reasoning** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/liu26fa.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/liu26fa/liu26fa.pdf)
  The Solver reasons with tools. The Verifier emits a score in [−1,1], confidence in [0,1] and a critique, and may recheck tools. Low confidence triggers repair. Process rewards combine tool evidence, score×confidence and cross-role KL; outcome rewards and repair costs enter GRPO updates of the unified policy.

- **[2026-09-29 · formal_publication_day][CoNL] Conversation for Non-verifiable Learning: Self-Evolving Large Language Models through Meta-Evaluation** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/sui26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/sui26a/sui26a.pdf) · [Code](https://github.com/Y-Sui/CoNL)
  Four agents perform four rounds: proposal, blind pairwise ranking and critique, revision, then final ranking. BT aggregates scores before and after revision. The diagnostic reward rdiag measures positive peer-score changes in critique targets, alongside solution quality and majority alignment. Initial-ranking tokens receive zero reward; segment-level credit trains the unified policy.

- **[2026-09-29 · formal_publication_day][SEAgent] SEAgent: Self-Evolving Computer Use Agent with Autonomous Learning from Experience** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/sun26w.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/sun26w/sun26w.pdf) · [Code](https://github.com/SunzeY/SEAgent)
  WSM judges actions from complete screenshot trajectories and describes their changes. The Qwen2.5-72B curriculum generator uses Up/Ip, outcomes Jp and changes Cp to produce Up+1 and new tasks. Before the next phase, the actor trains with correct-step GRPO and the reported failure-action imitation term.

- **[2026-09-29 · formal_publication_day][PSV-VERUS] Propose, Solve, Verify: Self-Play Through Formal Verification** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/wilf26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/wilf26a/wilf26a.pdf) · [Code](https://github.com/abwilf/psv)
  The solver samples 10 solutions per specification, and Verus checks each implementation and proof. At most 1 verified solution per problem is retained for RFT. Current pass rates assign easy, medium, hard or impossible labels; 12 examples refresh the proposer context, which generates new specifications for the expanding pool.

- **[2026-09-29 · formal_publication_day][RSIR] Can Recommender Systems Teach Themselves? A Recursive Self-Improving Framework with Fidelity Control** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/zhang26gf.html) · [PDF](https://arxiv.org/pdf/2602.15659v2) · [Code](https://github.com/USTC-StarTeam/RSIR)
  The current recommender extends logged-history prefixes through hybrid historical and global top-k exploration. A rank≤τ fidelity check on target-tail items stops divergent sequences. Deduplicated sequences of sufficient length augment D_k before successor training.

- **[2026-09-29 · formal_publication_day][Faithful Self-Evolvers] Large Language Model Agents Are Not Always Faithful Self-Evolvers** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/zhao26aw.html) · [PDF](https://arxiv.org/pdf/2601.22436) · [Code](https://github.com/Dreamcatcher0622/Faithfulness)
  Controlled interventions on raw and condensed experience distinguish section removal from removal of meaning while preserving formatting. Raw-memory interventions are Empty, Shuffle and Irrelevant. Condensed-memory interventions are Empty, Corrupt, Irrelevant and Filler.

- **[2026-05-20 · arxiv_first_submission][Auto-Dreamer] Auto-Dreamer: Learning Offline Memory Consolidation for Language Agents** [NeurIPS 2026] [Paper](https://neurips.cc/virtual/2026/poster/152534) · [PDF](https://arxiv.org/pdf/2605.20616)
  An append-only writer rapidly adds semantic and procedural entries. A learned offline consolidator reads a memory region and provenance traces, then replaces R with S. GRPO trains the updater using frozen-agent utility on disjoint V and utility differences from random set masks.

- **[2026-05-16 · arxiv_first_submission][D2Evo] D2Evo: Dual Difficulty-Aware Self-Evolution for Data-Efficient Reinforcement Learning** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/zhang26cm.html) · [PDF](https://arxiv.org/pdf/2605.17037)
  A frozen previous-Solver snapshot estimates difficulty and identifies real anchors. GRPO trains the question generator; the Solver then trains on real anchors and filtered pseudo-labeled questions. The updated Solver recalibrates the next round. Algorithm 1 sequentially transfers weights between roles.

- **[2025-12-23 · read_revision_day][GenEnv] GenEnv: Difficulty-Aligned Co-Evolution Between LLM Agents and Environment Simulators** [NeurIPS 2026] [Paper](https://neurips.cc/virtual/2026/poster/152039) · [PDF](https://arxiv.org/pdf/2512.19682) · [Code](https://github.com/Gen-Verse/GenEnv)
  GRPO trains the agent on tasks from the current simulator. RWR trains the environment policy to favor success rates near α=.5, changing the next task distribution.

### Persistent experience and learning programs

- **[2026-12 · read_revision][MAGE] MAGE: Multi-Agent Self-Evolution with Co-Evolutionary Knowledge Graphs** [NeurIPS 2026] [Paper](https://neurips.cc/virtual/2026/poster/150998) · [PDF](https://arxiv.org/pdf/2605.10064) · [Code](https://github.com/RuiyiYang01/mage-alg)
  The execution model is frozen; cross-iteration learning is written into capability, task, experience and environment subgraphs. Dual experience indices retain teacher-written failure corrections and the learner’s own correct reasoning traces, allowing one iteration’s successes to become demonstrations in the next. Six agent roles share correctness feedback for graph, task-search bandit and skill-routing bandit updates.

- **[2026-10 · first_manuscript][SpecForge] SpecForge: Recursive Self-Improvement for Coding Agents via Behavioral Specifications** [NeurIPS 2026] [Paper](https://neurips.cc/virtual/2026/poster/148372) · [PDF](https://arxiv.org/pdf/2610.15708) · [Code](https://github.com/ccsnow127/SpecForge)
  A frozen coding model learns through persistent natural-language behavioral specifications D. D generates a full module, execution exposes failures and specifications are revised. A Pareto archive retains complementary solved-entity sets; shared discounted-UCB chooses entities, callees precede callers, and W different failure subsets produce candidate branches.

- **[2026-09 · proceedings_publication][H-EPM] Experience-Evolving Multi-Turn Tool-Use Agent with Hybrid Episodic–Procedural Memory** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/li26bn.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/li26bn/li26bn.pdf) · [Code](https://github.com/LISijia-dev/H-EPM)
  H-EPM writes successful tool transitions into a directed graph. Edges retain procedural transition weights and optional episodic state summaries; multiple summaries can accumulate on one transition instead of retrieving entire trajectories.

- **[2026-09 · proceedings_publication][Skill-Pro] Skill-Pro: Learning Reusable Skills from Experience via Non-Parametric PPO for LLM Agents** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/mi26d.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/mi26d/mi26d.pdf) · [Code](https://github.com/Miracle1207/Skill-Pro)
  Skill-Pro learns a persistent natural-language skill pool. Each skill specifies activation, execution and termination; the LLM parameters and skill selector remain fixed.

- **[2026-09 · proceedings_publication][Anchored Self-Play] Anchored Self-Play for Code Repair** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/choi26f.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/choi26f/choi26f.pdf) · [Code](https://github.com/cchoi1/anchored_self_play)
  Anchored Self-Play jointly trains a bug generator and fixer with shared parameters. The current fixer success rate drives subsequent bug difficulty, while anchoring constrains synthetic bug distribution drift.

- **[2026-09 · proceedings_publication][OCNR] OCNR: Stabilizing Self-Play by Mitigating Iteration-Collapse With One-Class Novelty Rewards** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/lee26ay.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/lee26ay/lee26ay.pdf)
  OCNR maintains a Seen Detector prototype in the solver representation space as cross-iteration memory of exploited training support, rewarding question generation with 1-SEEN to reduce iteration collapse.

- **[2026-09 · proceedings_publication][TSGD] Textual Stochastic Gradient Descent: Discrete Optimization of External Memory for Reasoning Language Agents** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/li26bo.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/li26bo/li26bo.pdf) · [Code](https://github.com/superlj666/TSGD)
  TSGD treats a capacity-bounded condition–strategy experience libraryΦ as a learnable external variable for a frozen LLM. Failures trigger ADD/EDIT/DELETE textual gradients; subsequent problems retrieve the revised rules.

- **[2026-09 · proceedings_publication][NSI] Lifting Traces to Logic: Programmatic Skill Induction with Neuro-Symbolic Learning for Long-Horizon Agentic Tasks** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/shao26i.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/shao26i/shao26i.pdf) · [Code](https://sh-jj.github.io/NSI)
  NSI lifts trajectories into persistent neuro-symbolic skill graphs. An LLM grounds observations into predicates; a symbolic interpreter executes variable binding, branching, loops and action nodes. The library supports online repair.

- **[2026-09 · proceedings_publication][JitRL] Just-In-Time Reinforcement Learning: Continual Learning in LLM Agents Without Gradient Updates** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/li26cv.html) · [PDF](https://arxiv.org/pdf/2601.18510v4) · [Code](https://github.com/liushiliushi/JitRL)
  JitRL stores abstract state/action/discounted-return triplets from completed trajectories, estimates neighbor-based values and advantages, and adjusts frozen-model candidate logits with z′=z+βÂ.

- **[2026-09 · proceedings_publication][ExpWeaver] ExpWeaver: LLM Agents Learn from Experience via Latent RAG** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/feng26i.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/feng26i/feng26i.pdf) · [Code](https://github.com/ulab-uiuc/ExpWeaver)
  ExpWeaver encodes success/failure summaries using the same LLM final-token hidden state, retrievesTop-K experiences at each decoding step, gates them into hidden states, and jointly trains policy/experience modules with GRPO. ExpWeaver encodes experience summaries as final-layer LLM vectors, retrieves at each decoding step and fuses the selected set through aggregation and gated residuals for generation and ranking.

- **[2026-09 · proceedings_publication][Subtask Memory] Structurally Aligned Subtask-Level Memory for Software Engineering Agents** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/shen26ad.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/shen26ad/shen26ad.pdf)
  Subtask memory indexes transferable experience by functional category and local intent. Category filtering precedes Top1 retrieval, avoiding stage-misaligned memories despite global task similarity.

- **[2026-05 · first_manuscript][GenEvolve] GenEvolve: Self-Evolving Image Generation Agents via Tool-Orchestrated Visual Experience Distillation** [NeurIPS 2026] [Paper](https://neurips.cc/virtual/2026/poster/155907) · [PDF](https://arxiv.org/pdf/2605.21605v2) · [Code](https://github.com/MeiGen-AI/GenEvolve)
  GenEvolve produces ordered-reference/instruction programs through tool trajectories. Image/text rewards and diagnostics convert best/worst trajectory differences into five-slot experience for a training-only privileged teacher guiding the student.

- **[2026-05 · first_manuscript][Memory-R2] Memory-R2: Fair Credit Assignment for Long-Horizon Memory-Augmented LLM Agents** [NeurIPS 2026] [Paper](https://neurips.cc/virtual/2026/poster/152449) · [PDF](https://arxiv.org/pdf/2605.21768v1) · [Code](https://github.com/ahmedehabb/Memory-R2)
  Memory-R2 learns a shared-parameter fact extractor/manager operatingINSERT/UPDATE/DELETE per chunk. Factual memory persists across sessions; QA quality and compression penalties train an actually changing memory-update policy.

- **[2026-05 · first_manuscript][PACE] PACE: Two-Timescale Self-Evolution for Small Language Model Agents** [NeurIPS 2026] [Paper](https://neurips.cc/virtual/2026/poster/149670) · [PDF](https://arxiv.org/pdf/2605.23019)
  The same frozen SLM serves as both execution backbone and proposal controller. State A=(P, C) first evolves prompt candidates through failure reflection and Pareto crossover under fixed control logic C. When prompt gains saturate, bounded solver edits change parsing, validation, retries, sampling or fallback logic; accepted C is followed by renewed prompt optimization.

- **[2026-05 · read_revision][SkillOpt] SkillOpt: Executive Strategy for Self-Evolving Agent Skills** [NeurIPS 2026] [Paper](https://neurips.cc/virtual/2026/poster/151264) · [PDF](https://arxiv.org/pdf/2605.23904) · [Code](https://aka.ms/SkillOpt)
  A frozen target learns through one portable skill document. Scored rollout batches are reflected on separately for failures/successes; add/delete/replace proposals are merged, ranked and bounded by textual learning rate L. A candidate is accepted only with strictly higher selection score; ties are rejected.

### Learning procedures and experience feedback

- **[2026-09-29 · formal_publication_day][Agentic Proposing] Agentic Proposing: Enhancing Large Language Model Reasoning via Compositional Skill Synthesis** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/jiao26f.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/jiao26f/jiao26f.pdf)
  Problem synthesis is a Draft–Check–Refine–Finalize POMDP composing atomic skills with intent, construction method, difficulty effect and tool hints. MGPO combines terminal validity/difficulty and stage-level process rewards. Group-centered weights pass through an asymmetricsech² gate for token-normalized weighted-likelihood training; reflection can remove unsuitable active skills for the current problem. MGPO updates proposer parameters and retains per-category EMA mastery m; the next batch samples with 1/(mc+ε), making synthesis curricula feedback dependent. External probers do not update parameters: mastery vectors update every500 problems, and stabilized accuracy below30% triggers a stronger fixed prober. Downstream solvers train separately.

- **[2026-09-29 · formal_publication_day][Learning to Share] Learning to Share: Selective Memory for Efficient Parallel Agentic Systems** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/fioresi26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/fioresi26a/fioresi26a.pdf) · [Project](https://joefioresi718.github.io/LTS_webpage/)
  Parallel-team steps are stored as(summary, raw output) key-value pairs; orchestrators inspect keys and request values only when needed. A learned controller projects frozen embeddings of the query, stored summaries and current input-summary-output intoQwen3-0.6B, emittingYES/NO admission decisions. Task outcomes and actual reuse train this experience-writing/transmission function. Controllerθ LoRA/projection parameters persist across training tasks. Each epoch resamples full parallel executions under currentθ, and the learnedθ is used on independent test/GAIA inputs. The shared bank is explicitly ephemeral per task and shared only among teams for that input; facts do not accumulate across independent inputs.

- **[2026-09-29 · formal_publication_day][OWPO] One-Way Policy Optimization for Self-Evolving LLMs** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/yang26ay.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/yang26ay/yang26ay.pdf)
  A fixed verifier determines the advantageAt direction. Reference probabilities on student-generated tokens defineδt=sgn(At)log(πθ/πref). Weightswt=sg[clip(exp(-δt), εlow, εhigh)] multiply the PPO/DAPO surrogate: inferior-direction deviations amplify gradients, superior-direction deviations shrink them. The separateπold supplies importance ratios and is not the reference. At each stage, the best policy checkpoint selected on AIME24 is frozen as the next reference. Learned behavioral probabilities change the next stage’s inferior/superior classification and token-gradient magnitudes. The generic algorithm also describes refreshing everyK steps; Section5.3 empirically hard-swaps the stage-best checkpoint.

- **[2026-09-29 · formal_publication_day][HSIR] Better, Faster: Harnessing Self-Improvement in Large Reasoning Models** [ICML 2026] [Paper](https://proceedings.mlr.press/v306/zhong26c.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/zhong26c/zhong26c.pdf)
  VeriExit finds a correct-answer mention inside an ultimately failed rationale, truncates later overthinking, inserts an exit prompt and resamples answers to salvage hard examples. InDiv filters repetition with spectrum/attention-weighted scores from the current model’s middle-layer hidden states. Correct concise trajectories train next-roundSFT; correct/incorrect preferences supportDPO. H-GRPO separately addsInDiv reward. Qwen2.5 models regenerate/filter trajectories under Mt-1, trainMt and continue for three rounds. Changed hidden representations also alter the next InDiv signal. Other backbones receive only one round because of budget limits, so multi-round improvement is not claimed for them.

- **[2026 · formal_publication_year][MoH] Generalizable Heuristic Generation Through LLMs with Meta-Optimization** [ICLR 2026] [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/c1e67cde895c3c91edb43569ad0df260-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/c1e67cde895c3c91edb43569ad0df260-Paper-Conference.pdf) · [Code](https://github.com/yiding-s/MoH)
  The outer current meta-optimizer self-invokes to generate heuristic-optimizer candidates. Each inner optimizer generates/evaluates improved heuristics across task-specific populations. Negative optimality gaps, weighted by problem size, define utility; the highest-utility candidate becomes the next meta-optimizer. Optimizer code, strategy descriptions, utility and heuristic populations persist. The10-individual optimizer population and 10-individual heuristic populations update continuously. The selected optimizer changes later individual selection, idea generation and implementation strategies. A common function signature supports passing its own implementation through the population input.

- **[2026 · formal_publication_year][SISL] Self-Improving Skill Learning for Robust Skill-based Meta-Reinforcement Learning** [ICLR 2026] [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/b03289925195cbdb80970003cd1c168a-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/b03289925195cbdb80970003cd1c168a-Paper-Conference.pdf) · [Code](https://github.com/epsilog/SISL)
  High-levelπh exploits current skills while a decoupledπimp perturbs near the offline skill manifold. High-return trajectories enter persistentBon, both guidingπimp and retraining skill encoderq, priorp and low-levelπl. Skill refinement everyKiter resetsπh. An online reward model assigns each offline trajectory its maximum predicted return across tasks forsoftmax prioritization; β mixes online/offline data according to average returns. The improvement policy, reward predictor, high-return online buffer and skill encoder/prior/executor update continually. New skills change later rollouts, and outcome feedback progressively cleans the training distribution, beyond one offline skill-training stage on fixed noisy data.

## Contributing
 
[Contributing](CONTRIBUTING.md)
