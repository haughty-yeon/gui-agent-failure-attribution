# GUI Agent Failure Attribution

A collaborative research repository for diagnosing whether a mobile GUI agent fails because it misunderstood the instruction, misread the interface, or executed the correct decision incorrectly.

## Research question

> When a GUI agent fails, can we separate language interpretation errors from visual grounding and interaction errors through controlled interventions?

For example, a calendar may show two visually similar plus buttons: one creates an event and the other creates a calendar. We want to distinguish:

- **Language or intent failure:** the agent did not map “add an appointment” to “create an event.”
- **Visual grounding failure:** the agent understood the goal but selected the wrong control.
- **Interaction or control failure:** the agent selected the correct target but executed the action incorrectly.

## Initial experimental design

We plan to construct paired tasks that change one information source at a time:

| Condition | What changes | What it diagnoses |
| --- | --- | --- |
| Language-only intervention | Paraphrase, simplify, or clarify the instruction | Instruction interpretation and intent mapping |
| Vision-only intervention | Restyle, zoom, rearrange, or add visual distractors | Visual perception and grounding |
| Interaction intervention | Change action availability or execution conditions | Planning and action execution |
| Combined intervention | Change both instruction and interface | Robustness under distribution shift |

The goal is a reproducible benchmark with step-level labels, paired counterfactual examples, and recovery tests showing which intervention fixes each failure.

## Codebases to study

### Agent architecture and action execution

- [UI-TARS](https://github.com/bytedance/ui-tars) — study the agent loop, mobile action schema, prompt construction, grounding mode, action parsing, and inference flow.

### Controlled perturbation and data construction

- [GUI-DR / GUI-Perturbed](https://github.com/ManifoldRG/GUI-DR) — study how visual and instruction perturbations are generated while preserving the underlying task.
- [GUI-Perturbed dataset](https://huggingface.co/datasets/figai/GUI-Perturbed) — compare diagnostic perturbation categories and paired examples.

### Grounding evaluation and metrics

- [GUI Grounding Benchmark](https://github.com/VLM-WEBTEST/gui-grounding-benchmark) — study model adapters, coordinate parsers, Click Accuracy, JSONL outputs, and per-sample results.
- [GroundCUA](https://github.com/ServiceNow/GroundCUA) — compare grounding-only performance with broader agentic performance.
- [GroundGUI](https://github.com/PrentisAI/GroundGUI) — study target recognition, spatial understanding, and refusal when a target is absent.
- [MolmoWeb](https://github.com/allenai/molmoweb) — inspect visual grounding evaluation and the connection between predictions and web actions.

### Benchmark organization and robustness

- [ScreenSuite](https://github.com/huggingface/screensuite) — compare GUI perception and grounding benchmarks such as ScreenSpot, ScreenSpot-v2, and ScreenSpot-Pro.
- [GUIGuard-Bench](https://github.com/shaluoyan523/GUIGuard-Bench) — study robustness evaluation using screenshot transformations and interaction trajectories.

## Research papers to read alongside the code

- [Naive Visual Memory is Not Enough](https://arxiv.org/abs/2606.14106) — failure taxonomy for GUI agents.
- [CUADebug](https://arxiv.org/abs/2608.02643) — trajectory-level diagnosis using screenshots, actions, and state changes.
- [GUI-Perturbed](https://arxiv.org/abs/2604.14262) — controlled visual and instruction perturbation design.
- [Do GUI Grounders Truly Understand UI Elements?](https://aclanthology.org/2026.findings-eacl.144/) — grounding sensitivity to different descriptions of the same element.
- [Why Act Without Asking?](https://aclanthology.org/2026.emnlp-main.1236/) — ambiguity and clarification as a related direction.

## Suggested reading order

1. Read the UI-TARS agent loop and action definitions.
2. Trace the GUI-DR perturbation and serialization pipeline.
3. Reproduce a small run from GUI Grounding Benchmark.
4. Compare the failure taxonomies in CUADebug and the GUI-agent failure-mode study.
5. Build a 20–50 task pilot with language-only and vision-only interventions.

If only three repositories can be studied first, start with **UI-TARS**, **GUI-DR**, and **GUI Grounding Benchmark**. Together they cover the agent, controlled data generation, and evaluation.

## Collaboration

This repository is intended for shared research planning, implementation, experiment tracking, and discussion. Contributions are welcome through issues, discussions, and pull requests.


## ACL 2027 submission goal

We aim to submit this study to the 65th Annual Meeting of the Association for Computational Linguistics (ACL 2027). ACL publishes research on how computers process language, including work on semantics, dialogue, translation, multilingual NLP, language models, agents, and grounding language in other modalities. The 2027 special theme concerns homogenization and knowledge collapse in large language models. Our target is the regular research track on multimodal grounding. [Call for papers](https://2027.aclweb.org/calls/main/)

### Location and schedule

ACL 2027 takes place at the Kyoto International Conference Center in Kyoto, Japan. Long and short papers go through ACL Rolling Review (ARR). After receiving reviews and a meta-review, authors commit the reviewed paper to ACL for a publication decision. [Venue](https://2027.aclweb.org/venue/) · [Submission process](https://2027.aclweb.org/calls/main/)

| Milestone | Official schedule as of December 4, 2026 |
| --- | --- |
| Latest ARR submission for ACL 2027 | January 4, 2027 at 23:59 Anywhere on Earth (January 5 at 20:59 in Seoul) |
| Commitment to ACL, acceptance notification, final manuscript | Dates to be announced |
| Tutorials | August 17, 2027 |
| Workshops | August 18–19, 2027 |
| Main conference | August 20–22, 2027 |

[Official conference calendar](https://2027.aclweb.org/)

### Research fit and acceptance prospects

**Strong topical fit.** The calendar example is a language-grounding problem. An agent must map “add an appointment” to the operation “create an event,” then identify the control that implements it. Testing how a change in wording affects that mapping connects the project to ACL's work on multimodal grounding, language-model agents, and model analysis. A useful contribution would be a diagnostic that predicts which kind of help will recover a failed action on a new screen. [ACL research areas](https://2027.aclweb.org/calls/main/)

**Submission readiness is early.** The current plan describes a 20–50-task pilot. The main scientific risk is that a successful retry has several possible explanations. For example, rewriting the instruction as “tap Create event” can also reveal the exact button label. The strongest test would replay the same failure with an unchanged retry, an intent clarification that avoids the button label, and a clearer view of both controls. Keep the target and starting state fixed. Compare paired recovery rates across agents and apps, report uncertainty, and have independent annotators flag ambiguous cases. Compare what this diagnosis adds to the perturbation and failure-taxonomy studies in the reading list.

**Selectivity.** ACL 2026 reported 2,296 main-conference acceptances (18.9%) and 2,163 Findings acceptances (17.8%) against 12,148 unique ARR submissions in its calculation. Those rates describe the prior cohort. Estimating this project's individual odds would require empirical results and a manuscript. At the proposal stage, a January main-conference submission is ambitious. A pilot demonstrating reproducible differences between the two kinds of help would give the team a basis for deciding whether to submit. ACL 2027 also automatically considers eligible papers that miss main-conference selection for Findings. [ACL 2026 chairs' report, p. vii](https://aclanthology.org/2026.acl-long.0.pdf#page=7) · [ACL 2027 call](https://2027.aclweb.org/calls/main/)
