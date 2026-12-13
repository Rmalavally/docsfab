# Building Trust in AI-Assisted Documentation
  Evaluation metrics, evaluator reliability, and token efficiency for DocsFab

_Roopa Malavally | 
December 2026 | Prepared for NVIDIA's Content Engineering team_

_The recommendations are based on a focused review of selected DocsFab documentation, rather than an exhaustive assessment of the repository or its implementation. They represent opportunities I would investigate and validate with the team upon joining._

## 1. My perspective

My approach to DocsFab draws on a progression in my professional work: from building knowledge systems at Pervasive Software and Yodlee, to developing and scaling documentation for AMD ROCm, exploring AI-assisted content at ServiceNow, documenting inference software at d-Matrix, and experimenting with agentic documentation through my independent [Van Gogh Documentation Framework](https://github.com/Rmalavally/Agentic-Documentation-Framework).

Each experience informs a different part of my recommendation.

| Professional foundation | Application to DocsFab |
|---|---|
| Pervasive Software and Yodlee: knowledge systems and documentation functions | Contributor experience, knowledge quality, and business outcomes |
| AMD: ROCm, HIP, open-source documentation, Sphinx, RST, and Diátaxis | Technical accuracy, content-type evaluation, and source coverage |
| ServiceNow: AI-assisted content strategy and analytics | Human oversight, productivity measurement, and content quality |
| d-Matrix: inference SDKs, docs-as-code, and information architecture for AI | Source-grounded evaluation and human and machine reader success |
| Van Gogh: experimental multi-agent documentation framework | Evaluator reliability, review specialization, governance, and workflow economics |


## My recommendation
I would **retain and enhance DocsFab** rather than replace it. My recommendation is to evaluate three things together: the documentation, the evaluator, and the economics of producing approved documentation. The objective is to deliver trustworthy content faster, with fewer tokens and less avoidable human review effort, without sacrificing accuracy.

## 2. Evaluating technical documentation at scale — AMD and d-Matrix

Nearly five years working on AMD ROCm documentation, followed by my work on inference software and SDK documentation at d-Matrix, taught me that accuracy depends on the relationship between documentation, implementation, and product version. Fluent content is not necessarily correct, and a successful documentation build is not necessarily evidence of factual accuracy.

My review of the [DocsFab repository documentation](https://github.com/NVIDIA-AI-Blueprints/docsfab/tree/main/docs) suggests a strong foundation. 

>[!NOTE]
>DocsFab is an alpha project. I would confirm public observations against the team's internal capabilities.

| What I would retain | What I would investigate or improve |
|---|---|
| Layered quality assessments and evidence records | Compare automated findings with writer and SME judgments. |
| Explicit insufficient-evidence outcomes | Make missing evidence and next actions actionable for contributors. |
| Matched composition-run comparisons | Add comparable quality evidence and account for unsuccessful attempts. |
| Existing execution and context budgets | Measure whether these controls preserve relevant evidence while managing tokens. |
| Source-coverage qualification matrix | Extend representative Sphinx and RST qualification. |
| Fern rendering and delivery boundaries | Evaluate the published experience separately from build success. |

Three documented boundaries are particularly relevant:

- The [documentation quality profile](https://docs.nvidia.com/docsfab/about/core-concepts/documentation-quality) is experimental and cannot establish an overall release-gating pass. Explicit [composition executions](https://docs.nvidia.com/docsfab/reference/status-and-configuration/execution-compositions) do not establish technical approval, role qualification, or release eligibility.
- A structurally valid evaluation artifact does not establish that its findings are factually correct. DocsFab already distinguishes execution, artifact correctness, content quality, and reader success in its [evaluation guidance](https://docs.nvidia.com/docsfab/resources/evaluation).
- The [composition comparator](https://docs.nvidia.com/docsfab/manage/compare-runs) reports performance for matched successful publication records, but that record type lacks comparable quality-efficacy scores and does not select a winner.

I would build on those distinctions rather than duplicate existing checks. For documentation output, I would assess scope, completeness, preservation of correct content, and alignment with authoritative version-specific sources. My ROCm experience would also help extend practical evaluation of Sphinx and RST workflows beyond the existing [bounded generator support](https://docs.nvidia.com/docsfab/reference/status-and-configuration/generator-capabilities) and [source-coverage matrix](https://docs.nvidia.com/docsfab/resources/evaluation/source-coverage). Static validation and a native site build are separate forms of evidence.

**Measures of success:** acceptance rate, confirmed technical defects, unintended changes, source validity, and build and link checks.

## 3. Evaluating by content type — Diátaxis at AMD

Applying Diátaxis principles at AMD reinforced that documentation serves different purposes. I would use those differences to help calibrate DocsFab's existing quality framework with writers and SMEs.

| Content type | Evaluation question |
|---|---|
| Tutorial | Can a learner complete the intended learning exercise? |
| How-to guide | Can a reader accomplish the stated task? |
| Reference | Are parameters, defaults, constraints, and behaviors accurate and complete? |
| Explanation | Does the content convey correct conceptual understanding? |

A single aggregate writing-quality score cannot adequately represent these different outcomes. I would use task-specific acceptance criteria alongside shared standards for accuracy, terminology, and clarity.

**Measures of success:** content-type-specific acceptance, executable example validity where applicable, and reader task completion.

## 4. Evaluating for human and AI readers — information architecture at d-Matrix

My article, *IA for AI: The New Reader That Doesn't Use the Nav Bar*, explored how AI agents discover and consume technical information. That experience motivates a different view of DocsFab: treat documentation as a product, not merely the output of a generation workflow.

I would evaluate whether human readers and AI agents can find the appropriate source, identify applicable product versions, interpret prerequisites and constraints, and complete technical tasks correctly. These are extensions of DocsFab's existing reader-outcome perspective, not an assertion that it neglects readers.

I would also assess DocsFab itself as a contributor-facing product: could a new writer or engineer reach a useful first review through a task-first onboarding path?

**Measures of success:** human and AI reader task success assessed separately, retrieval relevance, escaped defects, and time to first useful review.

## 5. Evaluating the evaluator — lessons from Van Gogh

I developed [Van Gogh](https://github.com/Rmalavally/Agentic-Documentation-Framework) with Claude Code, adapting PJ's Claude Composition orchestration pattern. I defined the documentation problem, agent roles, review criteria, and traceability mechanisms, and used Claude Code to implement and iterate on them. On one experimental task, its Reviewer flagged six potential technical issues, including apparently fabricated sample output. Not all findings have been independently confirmed.

That experience illustrates why a convincing AI review must itself be evaluated.

| Van Gogh role | Principle relevant to DocsFab |
|---|---|
| Patron | Define audience, scope, risk, and acceptance criteria. |
| Curator | Coordinate relevant, authoritative evidence and context. |
| Painter | Draft or refine documentation within the agreed scope. |
| Reviewer | Assess technical correctness, completeness, and supporting evidence. |
| Critic | Assess editorial quality, content type, and reader needs without duplicating technical review unnecessarily. |

I would establish a small, representative, expert-labeled evaluation set containing known defects and clean controls. Writers and SMEs would calibrate automated findings against agreed expectations. Precision measures confirmed valid findings among all findings reported; recall measures known defects detected among all known defects. The false-positive rate on clean controls and critical-defect recall should be tracked separately.

An illustrative pilot might target 90% recall on substantive labeled defects and require every known critical issue to be resolved before approval. Actual criteria and thresholds would be agreed with the team.

Separate agents do not guarantee independent judgment, particularly if they share models or sources. Van Gogh is a reference pattern rather than a proposed replacement for DocsFab. Independent evaluator calibration is an extension I would test, not a capability proven by my prototype.

**Measures of success:** reviewer precision, recall, critical-defect detection, false-positive rates, and agreement with expert judgment.

## 6. Improving speed and token efficiency — AI-assisted content and orchestration

My AI-assisted content work at ServiceNow and my Van Gogh experiment inform how I would evaluate productivity. The important question is whether automation reduces total work rather than moving it from writers to reviewers. I have not benchmarked token savings in Van Gogh; I would approach these recommendations as hypotheses.

DocsFab already provides [execution budgets](https://docs.nvidia.com/docsfab/reference/status-and-configuration/execution-budgets) and [context packet budgets](https://docs.nvidia.com/docsfab/reference/status-and-configuration/context-packet-budgets). I would first profile where the current workflow spends tokens and time, then investigate:

- **Right-size the evidence:** task-specific retrieval, version-aware source selection, and reuse of unchanged context, while checking that essential dependencies remain available.
- **Use the least expensive adequate check:** deterministic validation for objective checks, incremental review of changed content and dependencies, and selective model routing for complex technical claims.
- **Reduce avoidable iteration:** concise findings, bounded refinement, and severity-based escalation. Never suppress unresolved high-risk issues merely to save tokens.

My primary efficiency metric would be total model tokens consumed across all attempts divided by approved documentation tasks in a comparable cohort. Include failed runs and retries, track the approval rate alongside the ratio, and report cohorts with no approvals as unsuccessful rather than assigning an efficiency score. Record input and output tokens separately, cached-token usage and actual cost where available, and compare tasks of similar complexity.

I would distinguish model-response latency, end-to-end workflow latency, and time to human approval. A faster model may not yield a faster workflow if it creates more rework.

I would compare the current workflow with a simpler generation-and-review baseline and, if justified, a Van Gogh-inspired separated-review approach. Hold task, source revision, model, and comparable resource limits constant for workflow comparisons; hold the workflow constant for model comparisons. The question is whether additional review improves quality enough to justify its computational and human cost.

**Measures of success:** tokens and cost per approved task, approval rate, latency, retries, SME minutes, and critical-defect recall as a quality guardrail.

## 7. Governance and contributor experience — building documentation functions

My work establishing knowledge systems and documentation functions, and coordinating contributors at AMD, taught me that standards only become useful when people can apply them in their daily work.

| Persona | Desired experience | Measure of success |
|---|---|---|
| Technical writer | Clear scope, actionable findings, and consistent standards | Approval time, rework, acceptance |
| SME or engineer | Source-linked technical claims and examples, not redundant full-document review | Review minutes, missed defects |
| Occasional contributor | Task-first guidance with minimal workflow friction | Time to first useful result, contribution acceptance |
| Content Engineering team | Repeatable and governed workflows | Adoption, quality, cost |
| Downstream human or AI reader | Accurate, discoverable, usable documentation | Reader task success |

Writers should own clarity and editorial decisions; SMEs should validate material technical claims; designated approvers should retain publication authority. Review intensity should reflect the risk of the change, from low-risk formatting checks to source-grounded API review and specialist approval for security-sensitive instructions.

I would work within existing [security and trust controls](https://docs.nvidia.com/docsfab/about/core-concepts/security-and-trust), including permissions and approved endpoints, information classification, secret handling, prompt-injection safeguards, privacy, licensing, and applicable legal and compliance requirements. Version rubrics and model configurations, document exceptions, and revisit evidence when product behavior changes.

**Measures of success:** traceable decisions, unresolved high-risk findings, approved exceptions, and adoption.

## 8. Recommended models and complementary tools

My initial hypothesis is that different review tasks warrant different models. I would use DocsFab's [installed composition registry](https://docs.nvidia.com/docsfab/reference/status-and-configuration/execution-compositions) as a starting point.

| Documented model candidate | Role to evaluate |
|---|---|
| Nemotron 3.5 Lightning 30B A3B | Routine, high-volume assessment |
| Nemotron 3 Super 120B A12B | Substantive technical review |
| Nemotron 3 Ultra 550B A55B | Complex evidence-grounded technical validation |
| GPT-6 Sol | Technical-review comparator; its documented composition is used in DocsFab's live-model CI |
| Claude Sonnet 5 | Cross-family technical or editorial evaluation |

These assignments are hypotheses, not performance rankings or release-qualified choices. Start with a small comparison set and confirm exact models, serving routes, harnesses, authorized endpoints, effective budgets, and availability. Test quality, latency, tokens, and review effort together. Cross-family assessment may reduce correlated errors, but independence must be measured. [Model-profile approval](https://docs.nvidia.com/docsfab/reference/status-and-configuration/model-profile-approval) distinguishes technical approval from planned role-specific qualification; the current runtime does not enforce the composite role selector.

| Tool | Recommendation |
|---|---|
| DocsFab | Retain as the workflow and evidence foundation. |
| [NeMo Evaluator](https://docs.nvidia.com/nemo/evaluator/) | Assess as a complement for repeatable evaluator and model comparisons, subject to the team's existing NeMo components. |
| Fern | Use rendered-content, navigation, and publishing checks as appropriate; a successful build is not evidence of technical accuracy. |
| Deterministic checks | Use for objective checks such as links, syntax, and formatting where applicable. |

Supplement DocsFab only where evidence demonstrates a gap. Consider replacement only if an alternative materially improves quality, efficiency, and adoption after migration cost and risk are considered.

## 9. First 90 days

| Period | Focus |
|---|---|
| Days 1–30 | Understand existing workflows, interview writers and SMEs, and establish quality, latency, token, and review-effort baselines. |
| Days 31–60 | Pilot representative tasks, calibrate evaluators, and compare a small set of model and workflow candidates. |
| Days 61–90 | Recommend validated improvements, introduce appropriate checks in advisory mode, and assess readiness for wider adoption. |

My initial questions would concern existing evaluation datasets and rubrics, independent review steps, NeMo components and approved endpoints, Fern's role in publishing, and realistic SME review effort and risk tolerance.

The business outcome I would pursue is not simply a faster draft. It is a shorter path to trustworthy, approved documentation, with measurable improvements in engineering capacity, release readiness, and developer experience.

### Scope and limitations

This is a high-level recommendation based on public DocsFab documentation and my independent Van Gogh experiment, not a hands-on DocsFab benchmark or implementation design. Internal capabilities may differ. Model assignments and numerical targets are illustrative, and no measured performance gains or token savings are claimed.

### References

- [DocsFab overview](https://docs.nvidia.com/docsfab/about) and [architecture](https://docs.nvidia.com/docsfab/about/architecture)
- [DocsFab repository documentation](https://github.com/NVIDIA-AI-Blueprints/docsfab/tree/main/docs)
- [Evaluation guidance](https://docs.nvidia.com/docsfab/resources/evaluation) and [documentation quality](https://docs.nvidia.com/docsfab/about/core-concepts/documentation-quality)
- [Implementation status](https://docs.nvidia.com/docsfab/reference/status-and-configuration/implementation-status)
- [Review documentation workflow](https://docs.nvidia.com/docsfab/reference/workflow-contracts/review-documentation)
- [Composition comparison](https://docs.nvidia.com/docsfab/manage/compare-runs)
- [Installed compositions](https://docs.nvidia.com/docsfab/reference/status-and-configuration/execution-compositions) and [model-profile approval](https://docs.nvidia.com/docsfab/reference/status-and-configuration/model-profile-approval)
- [Execution budgets](https://docs.nvidia.com/docsfab/reference/status-and-configuration/execution-budgets) and [context packet budgets](https://docs.nvidia.com/docsfab/reference/status-and-configuration/context-packet-budgets)
- [Generator capabilities](https://docs.nvidia.com/docsfab/reference/status-and-configuration/generator-capabilities), [source coverage](https://docs.nvidia.com/docsfab/resources/evaluation/source-coverage), and [RST scope](https://docs.nvidia.com/docsfab/workflows/update-rst-page)
- [Security and trust](https://docs.nvidia.com/docsfab/about/core-concepts/security-and-trust)
- [NeMo Evaluator](https://docs.nvidia.com/nemo/evaluator/)
- [Van Gogh Documentation Framework](https://github.com/Rmalavally/Agentic-Documentation-Framework)
- Roopa Malavally, *IA for AI: The New Reader That Doesn't Use the Nav Bar*, July 2026

> [!NOTE]
> I developed this proposal iteratively using ChatGPT and Claude for research 
> and drafting informed by my professional experience
> and NVIDIA's published DocsFab documentation.
>
> I defined the objectives, directed the research, evaluated competing
> recommendations, and made the final editorial decisions. This process
> reflects the principles explored in my Van Gogh Documentation Framework:
> separation of content generation, technical review, and editorial critique,
> with human oversight and accountability.
>
> Agreement between AI models was not treated as proof of accuracy.
> Proposed evaluation criteria, model recommendations, and performance
> improvements remain hypotheses requiring validation.

