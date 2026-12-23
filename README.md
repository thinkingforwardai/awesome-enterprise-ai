[![Thinking Forward](https://raw.githubusercontent.com/thinkingforwardai/.github/master/profile/assets/thinking-forward-banner.png)](https://thinkingforward.ai/)

# Awesome Enterprise AI

A curated reading list of research, evaluation tools, implementation guides and governance references for enterprise AI.

## How to use this list

Start with the decision you need to make. Each entry describes one use for a source and a limit to keep in mind. We list primary research, public standards and tools with inspectable methods. Commercial publishers are identified by name. Inclusion does not imply endorsement.

### Decide what evidence to collect

- [Stanford HAI AI Index](https://hai.stanford.edu/ai-index) — Find adoption and cost trends. Read the underlying survey population before applying a figure to your industry.
- [Generative AI at Work](https://arxiv.org/abs/2304.11771) — Study a customer support deployment. Compare the mix of experience levels with your own team before projecting a benefit.
- [Datasheets for Datasets](https://arxiv.org/abs/1803.09010) — Document collection, intended use and omissions. Add a section about who can authorize access in your organization.
- [Model Cards for Model Reporting](https://arxiv.org/abs/1810.03993) — Describe evaluation populations and limitations. Add the exact version and operating conditions of your pilot.

### Choose an implementation

- [Anthropic, Building effective agents](https://www.anthropic.com/engineering/building-effective-agents) — Compare fixed workflows and agentic execution. Benchmark against a simpler rule before introducing more model calls.
- [Retrieval-Augmented Generation](https://arxiv.org/abs/2005.11401) — Read the original architecture. Design document access and source attribution separately.
- [Model Context Protocol](https://modelcontextprotocol.io/specification/latest) — Check how clients discover tools. Pin the protocol revision used by each client in your own tests.
- [LangGraph](https://github.com/langchain-ai/langgraph) — Explore stateful workflows. Test resuming a task after approval without repeating a write.
- [Microsoft Prompt flow](https://github.com/microsoft/promptflow) — Inspect examples for comparing prompt variants. Keep the evaluation set separate from examples used to tune prompts.

### Test a candidate

- [Stanford HELM](https://github.com/stanford-crfm/helm) — Compare models across scenarios. Add examples from the actual workflow before choosing a system.
- [Inspect AI](https://github.com/UKGovernmentBEIS/inspect_ai) — Build tasks with explicit scoring rules. Review ambiguous cases with the process owner.
- [OpenAI Evals](https://github.com/openai/evals) — Explore reusable evaluation examples. Check the dependencies and model support before adapting an example.
- [Ragas](https://github.com/vibrantlabsai/ragas) — Compare retrieval and answer quality. Check automated judgments against a human sample.
- [Giskard](https://github.com/Giskard-AI/giskard-oss) — Explore testing for language applications. Choose tests based on the consequences of failure in your workflow.

### Observe production behavior

- [MLflow](https://github.com/mlflow/mlflow) — Connect runs to evaluation results. Preserve the dataset version when comparing experiments.
- [Arize Phoenix](https://github.com/Arize-ai/phoenix) — Inspect retrieval and generation traces. Remove sensitive content before collecting traces.

### Assign responsibility

- [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework) — Structure risk discussions. Name a person responsible for each control.
- [NIST Generative AI Profile](https://doi.org/10.6028/NIST.AI.600-1) — Select relevant risks and document which tests address each one.
- [OECD AI Principles](https://oecd.ai/en/ai-principles) — Compare governance goals across teams. Review applicable local requirements separately.

### Try a concrete example

The following projects come from Thinking Forward.

- [Industry workflows](https://github.com/thinkingforwardai/ai-industry-use-cases) — Compare 90 proposed pilots with their controls and KPIs.
- [ROI calculator](https://github.com/thinkingforwardai/ai-roi-calculator) — Test payback assumptions in one currency.
- [Agent evaluation](https://github.com/thinkingforwardai/ai-agent-evaluation) — Compare an agent trace with an independent answer key.
- [Readiness review](https://github.com/thinkingforwardai/enterprise-ai-readiness) — Identify missing evidence before selecting a pilot.

## Contribute

Propose a primary source with its publisher, stable URL, a decision it informs and one limitation. Disclose your relationship to the project. Exclude affiliate links, mirrors of restricted content and unsupported performance claims. Flag broken links in an issue with the original title and replacement URL.

Editorial review, December 2026. Updates are tracked in the repository history.


## Sources and citation

[Jakub Polec](https://jakubpolec.com/) · [Thinking Forward](https://thinkingforward.ai/)

[Interactive report](https://thinkingforward.ai/value-2027/) · [PDF](https://thinkingforward.ai/value-2027/playbook.pdf) · [Hugging Face](https://huggingface.co/datasets/jpolec/enterprise-ai-value-index-2027) · [Kaggle](https://www.kaggle.com/datasets/jakubpolec/enterprise-ai-value-index-2027)

[Citation](CITATION.cff) · [BibTeX](CITATION.bib) · [MIT](LICENSE) for original repository material. External works retain their own terms.
