# Persistent artifacts, memory programs and fixed improvers

[Catalogue](../README.md) · [Paper analyses](paper-notes.md)

Persistent state can be a program, a bank, a playbook, a team configuration or a constitution. Compare what survives a task boundary and which component proposes the next change. Program selection, bank updates and improvements to the proposer are different experimental outcomes.

| Study | Editable state | Cross-round mechanism and controls |
|---|---|---|
| [MemEvolve](https://proceedings.mlr.press/v306/zhang26fa.html) | Memory programs and experience bank | Memory content and Encode/Store/Retrieve/Manage programs are separate editable states. Each candidate builds a fresh bank. Keep the outer proposer/selector separate from the evolving inner memory logic;three whole-system offspring and eight greedy replacements use different search budgets. |
| [ALMA](https://arxiv.org/abs/2602.07755) | Executable memory architecture and deployment contents | Executable memory designs enter an archive with evaluation logs. The meta-agent diagnoses,rewrites and repairs candidates. Eleven search steps/43designs and3deployment repetitions have distinct replication units;deployment-time content updates form another factor. |
| [MemPro](https://aclanthology.org/2026.emnlp-main.1364/) | Version tree of construction, retrieval, integration and answering programs | Executable construction,retrieval,integration and answering pipelines are edited/debugged in a version tree. Persistent program selection and per-query memory-content changes are separate. Question holdout,history holdout and offline evolution expense retain distinct scopes. |
| [Mem2Evolve](https://aclanthology.org/2026.acl-long.952/) | Experience bank and reusable tool/expert assets | Experience drives creation,testing,retention and reuse of tools/expert assets,allowing the capability set to grow. Compare cold start,prestored experience and expanded tools separately. Generated tests and independent task outcomes supply different acceptance levels. |
| [ReasoningBank](https://arxiv.org/abs/2509.25140) | Titled successful/failed strategy memories | Self-judged successful/failed trajectories become reusable strategies for later tasks. Separate same-task MaTTS sampling from across-task memory benefits;k=5and finalpass@1have different denominators. Account for memory construction separately. |
| [ACE](https://arxiv.org/abs/2510.04618) | Entry-level playbook, counters and deduplication state | Generator/Reflector/Curator maintain a persistent playbook with entry-level deltas while task-model weights stay fixed. The editable artifact is accumulated context. Offline adaptation,pure online,warmed online and backend caching need separate comparisons. |
| [EvoMAS](https://proceedings.mlr.press/v306/hu26bg.html) | Cross-query population of topology, roles, models, tools and experience | Topology,roles,model assignments and attributes evolve through mutation/crossover and evaluation,with trajectory experience shared across candidates. Separate the searched system from its fixed meta-model/selector. Shared query order and eight-worker state affect evaluation. |
| [EvoCF](https://proceedings.mlr.press/v306/chi26b.html) | Cross-trial symbolic experience and counterfactual plans | Counterfactual plans and experience update across trials. The stated protocol leaves memory persistence across independently sampled tasks unspecified; this supports a related comparison with persistent cross-task memory. |
| [Evolved Constitutions](https://proceedings.mlr.press/v306/kumar26f.html) | Natural-language constitutions evolved across matches | Natural-language constitutions are the editable artifact across matches. OpenEvolve islands/MAP-Elites and fitness weights are fixed outer design choices. Two search evaluations,ten final evaluations and the elimination-imposed33%survival ceiling have separate meanings. |

## Controlled comparisons

- Cross a fixed/evolved memory program with an empty/inherited bank. Give each arm the same collection tasks, retrieval limit, backbone and task order. MemEvolve, ALMA and MemPro expose different program-search and content-update interfaces.

- For ReasoningBank and ACE, fix the task stream and compare historical memory with matched same-task sampling. Keep prediction before update in online experiments, and separate ground-truth feedback from execution feedback.

- For EvoMAS and evolved constitutions, hold the meta-model, fitness weights and candidate-evaluation budget fixed while changing the inherited artifact. Record population sharing and evaluator calls. EvoCF provides a trial-adaptation comparison with an explicitly stated memory-reset boundary.

- Report search, validation, storage, retrieval and task execution costs separately. Repeat complete searches when estimating search variability; repeated deployment of one selected program estimates a different uncertainty.

### MemEvolve

Unifies 12 memory methods through Encode/Store/Retrieve/Manage. Each inner-loop candidate accumulates a fresh bank; outer-loop Pareto ranking over performance, cost and latency and diagnostic redesign evolve the interfaces. Controls include module freezing, random/greedy search, repeated trials, longer evolution and fixed-architecture transfer across tasks, models and frameworks.

TaskCraft working subset of 300 tasks, with 120 new evolution tasks; Kmax=3/K=1/S=3. Each candidate has 60 trajectories, including 40 new and 20 reused tasks. WebWalker evaluates 170/680, xBench 100 and GAIA 165 with levels separated. Pass@1/2/3 are separate; Table 5 reports means/std over three trials. GAIA API cost is $0.085 versus $0.086 and latency 693.33 versus 505.46 seconds.

Kimi-K2 WebWalkerQA rises from 52.35 to 69.41, a 17.06-percentage-point difference. GAIA per-task API cost is $0.085 versus $0.086 and latency is 693.33 versus 505.46 seconds; offline design search is additional.

Each inner-loop bank resets; fixed-architecture transfer still permits target-stream content updates. The main protocol counts 60 trajectories including 20 reused tasks, while the appendix counts 40 new tasks per round. GAIA evolution uses Level-1 and TaskCraft, preserving exposure to GAIA. Greedy search tests eight replacements per round against three whole-system offspring. Per-task API expense excludes full search cost; latency can increase.

### ALMA

A meta-agent samples executable memory designs from an archive, diagnoses behavior, programs candidates and repairs runtime errors up to three times. Search covers submodule databases and general read/update orchestration. Static collection/deployment protocols select designs; fixed-design backbone transfer and distribution transfer with content updates are evaluated separately.

ALFWorld, TextWorld, Baba Is AI and MiniHack. Learning/test sets each have collection/deployment portions. Eleven search steps produce 43 designs with GPT-5 as meta-agent and nano as executor. Three deployments of one selected design report mean±SE. ALFWorld uses 70 seen collection tasks and unseen dynamic deployment at 84.1% success, with memory-content updates enabled.

After 70 seen ALFWorld collection tasks, dynamic deployment on unseen tasks reaches 84.1% success. Mini Baba gives 33.3 versus 38.0 for Cheatsheet. The stated $0.09 covers memory construction/retrieval.

Architecture search is offline on a presplit learning set. SE over three deployments describes deployment variation, with complete independent searches a separate replication unit. Mini Baba gives 33.3 below Cheatsheet 38.0. The $0.09 memory cost excludes meta-search and actor execution. Sandboxing and human supervision provide operational controls; formal safety is unestablished.

### MemPro

Executable construction, retrieval, integration and answering programs and prompts form nodes in a version tree. Training-subset logs guide parent selection; EDIT/DEBUG/TERMINATE expands and evaluates child versions on training data. Controls remove code, use a chain, restrict evolution to one round or one edit, and transfer a fixed evolved program across executors.

LongMemEval 50/450 and LoCoMo 154/1,386 are question holdouts. HotpotQA uses 128 questions split 30/98; three contexts yield 90 training question–context units. NarrativeQA uses 40/300. Self-run results average three runs, keeping LLM-judge and QA-F1 metrics separate. Search permits 15 outer/20 inner steps. Inference-token costs exclude offline evolution. Fixed programs transfer to Qwen.

A fixed evolved program transfers across executor models. Inference-token accounting excludes offline evolution. LoCoMo implementation aggregates individual QAs; the relation between table values and the category-mean weighting note remains unclear.

GEPA matches optimizer, iteration and evolution-question access. Main-table results combine reruns and cited results. Task-inference cost excludes offline evolution. Multiple contexts of one question share their source; disjoint LoCoMo questions can share histories. The Table 1 category-mean note and displayed values leave weighting unclear; current code aggregates individual QAs. Aggregate gains leave per-category performance and program safety as separate tests.

### Mem2Evolve

Stores expert/tool assets separately from successful/failed experiences. Experience guides on-demand creation, unit-test repair and cross-task reuse; task-execution LLM parameters remain fixed.

Eight benchmarks: GAIA 166, ALFWorld 134, sampled HotpotQA/2Wiki 500 each, AIME24/25 30 each, TravelPlanner 1,000 and WebShop 251. Metrics are pass@1, success, exact match and the five-metric TravelPlanner average; Table 2 then uses an equal-weight benchmark macro-average.

Eight benchmarks retain their own pass@1, success, exact-match and TravelPlanner five-metric average, followed by an equal-weight benchmark macro-average. Cold start and prestored experience are separate comparisons.

The cold-start main table and prestored-memory experiments in Section 5 use different initial information. Expanding the tool set changes capabilities alongside retrieval. LLM-generated tests are development checks; external correctness and whole-workflow efficiency at a matched total budget need separate evaluation. The project repository provides a website, with research implementation unspecified.

### ReasoningBank

Extracts titles, descriptions and strategy text from self-judged successful and failed trajectories and retrieves them into system instructions. MaTTS compares multiple experiences of the same task to distill memory for subsequent tasks.

WebArena web actions, Mind2Web cross-task/site/domain operations and SWE-Bench-Verified issue solving retain their success, step and resolution metrics. Memory starts empty and accumulates along the task stream. Task order, model, retrieval budget and MaTTS trajectory counts define the configuration. Compare immediate same-task sampling and historical-memory transfer with fixed controls and construction-to-test mappings. Data/environment terms follow upstream benchmarks and the author repository.

Gemini-2.5-flash success on 684 WebArena tasks is 40.5 without memory, 48.8 with ReasoningBank and 51.8 with MaTTS. Parallel MaTTS uses k=5; final evaluation remains pass@1.

WebArena Table 1 covers 684 tasks across five subsets, reporting success and interaction steps. Parallel MaTTS uses k=5 with final pass@1. Gemini-2.5-flash success is 40.5/48.8/51.8 for no memory/ReasoningBank/with MaTTS. Extra same-task trajectories, judging, extraction and later tests require separate cost accounts. Self-judgment uses tasks and trajectories; benchmark evaluators score final outcomes. The read body is author v2; conference identity comes from the official ICLR2026 directory and corresponding record.

### ACE

Generator produces trajectories, Reflector distills successful/failed experience, and Curator proposes entry-level deltas merged deterministically. Grow-and-refine uses semantic embeddings to deduplicate proactively or after overflow. Task-model weights stay fixed; the main three roles use the same non-thinking DeepSeek V3.1, controlling for transfer from a stronger teacher.

AppWorld normal/challenge TGC/SGC, FiNER/Formula, plus DDXPlus/BIRD-SQL. Offline adaptation uses training data. Online prediction precedes updates along the same shuffled test order. Reflection/offline epochs cap at five.

AppWorld four-column mean is 42.4 at baseline, 59.4/57.2 offline with/without GT, and 56.1/59.5 for pure/warmed online adaptation. Offline adaptation latency versus GEPA is 53,898→9,517 seconds; the GPT-5.1 backend cache study gives 91.8% input hits.

Effective task feedback is necessary; purely adversarial reflection can underperform baseline. The no-GT setting still has execution feedback. Adaptation latency and rollout savings cover a different scope from total online task expense. Cache prices depend on deployment. Structured entries and counters make changes auditable while strategy validity needs behavioral tests.

### EvoMAS

A meta-model selects components, mutates one component type, inherits topology, crosses attributes and organizes trajectory experience. A proxy LLM judge and expense penalty select configurations.

BBEH/BBEH-Mini, WorkBench and SWE-Bench Lite/Verified.

Claude3.5 SWE-Verified42.7 versus loop33.6 at about 29Mtokens; best-of-ten reaches 37.8 using about 40M.

Cross-query order and shared state affect results. Fixed Claude3.5 BBEH 44.5 trails EvoAgent 48.2; fixed Qwen480B SWE-Lite 57.6 exceeds dynamic 52.9. A 29M-token run is a substantial search/execution budget.

### EvoCF

Cross-trial transfer memory retains observations, joint actions, effects, preconditions and failure notes. SwapAgent, insertion, deletion and object changes generate counterfactual plans ranked using observed successors and retrieved rules; there is no executable forward world model.

MAP-THOR/AI2-THOR household cooperation; symbolic rules are injected across two target tasks.

Two-agent SR0.84 versus LLaMAR0.72,18.69 versus20.63 steps. Four-agent SR/balance0.82/0.74 trails three-agent0.87/0.81. Total269.76s/47.82Ktokens exceeds 166.43s/35.65K.

Fewer steps can take more time. Retrieval K=10 lowers success to 0.82. Cross-trial memory and run order affect generalization; limited rule-transfer cases constrain broad transfer claims. Total and per-module token counts use different denominators.

### Evolved Constitutions

Six agents in two teams collect resources and build in a partially visible 6×6 world. OpenEvolve uses three islands, MAP-Elites and rule crossover/mutation to optimize natural-language constitutions.

Resource-game grid with a predefined stability objective over productivity, survival and conflict.

Evolved rules give S=.556±.008 and 91% productivity, versus HHH .249 and 30%. Survival is 33% in both conditions.

The elimination rule imposes the 33% survival ceiling. Fitness weights encode design choices. One-shot constitutions use another meta-model; the finite grid limits conclusions about real-world normative optimality.

