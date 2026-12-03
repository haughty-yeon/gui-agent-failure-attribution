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
