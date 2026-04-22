# Artifact 3 — Demo: Medical Device Viability Analysis

**Project:** agent-loadout (working name)
**Audience:** Claude Code building this project from scratch
**Status:** Design specification, v0.1
**Companion to:** ARCHITECTURE.md, BENCHMARK.md
**Depends on:** evolving-memory (CTE), skillos (markdown format conventions)

---

## 0. Read this first

This is NOT a benchmark. This is a single-execution showcase demo designed to do one job: produce a visually compelling, technically credible demonstration of agent-loadout that gets shared in social channels, attracts press attention, and differentiates the project from generic agent-framework demos.

The demo is bioengineering-flavored because the project author (Matías Molinas) is a bioengineer with credibility in the space, and because medical-device viability is a topic that resonates with general audiences (everyone has heard of medical-device startups; everyone has wondered "would this actually work?"). It is NOT positioned as a clinical or medical recommendation system — it is positioned as an *analyst tool* that synthesizes public-domain reasoning across regulatory, market, technical, and IP dimensions for a hypothetical or early-stage device concept.

You are reading this in order to implement this demo. The demo lives at `demos/bioeng_device_viability_demo.py` in the agent-loadout repo. It is intended to ship alongside the v0.1 release of the benchmark (Artifact 2) but is independent of it.

---

## 1. The demo's narrative purpose

The benchmark proves the engine works. The demo makes people *want* it to work for them. These are different jobs.

The demo's narrative purpose is to show that agent-loadout can compose a heterogeneous team of specialized sub-agents (regulatory, market, technical, IP, comparables) plus appropriate skills (FDA-pathway lookup, CPT-code estimation, patent-search-style reasoning, market-sizing arithmetic) plus a relevant KB slice (regulatory frameworks, comparable device categories, common failure modes) into a coherent analysis of a non-trivial concept. The output should look like the kind of memo a med-tech VC associate or a startup founder would actually pay for, produced from a one-paragraph concept description.

The audience comparison the demo invites: "vanilla Claude can give you a paragraph of generic thoughts; agent-loadout gives you a structured, multi-dimensional analyst memo with cited reasoning chains." That contrast, shown side-by-side in the README and demo output, is the share-worthy artifact.

## 2. What this demo is and is not

**This demo IS:**
- A single-execution showcase of how the engine composes loadouts across heterogeneous expertise areas
- A visual, structured output (analyst memo) that is interesting to read on its own
- A vehicle for demonstrating the security pass meaningfully (concepts that touch FDA-regulated areas trigger compliance flags appropriately)
- A piece of marketing collateral for the v0.1 launch

**This demo is NOT:**
- A benchmark; it does not measure CPSP or Learning Slope
- A medical recommendation system; the output is explicitly framed as "preliminary analyst review for educational/research purposes, not a clinical or investment recommendation"
- An attempt to compete with regulatory consultants or medical-device intelligence providers
- A system that handles real patient data, real PHI, or real proprietary clinical data

The framing matters legally and ethically. The demo analyzes *public-domain concepts and frameworks*, never private medical data. Every output carries an explicit disclaimer.

## 3. The demo's input: a device concept

The demo accepts a one-paragraph concept description. Examples to ship in the repo (each in `demos/concepts/`):

**Concept 1 — Wearable atrial fibrillation detector for post-stroke patients**

> A wrist-worn continuous ECG patch with on-device ML inference for paroxysmal atrial fibrillation detection, targeted at post-stroke outpatients during the 6-month high-risk window. Differentiates from existing wearables by focusing on this specific high-clinical-value population, with direct EHR integration and physician-alerting workflow.

**Concept 2 — Optical glucose monitoring patch for prediabetic adults**

> A non-invasive optical (Raman spectroscopy) skin patch for trend-only glucose monitoring in prediabetic adults, sold as a wellness device targeting lifestyle intervention rather than diagnostic-grade measurement. Subscription-based companion app provides personalized nutrition guidance.

**Concept 3 — Portable point-of-care echocardiography for primary care**

> A handheld ultrasound device with AI-assisted image acquisition and interpretation, designed to enable trained primary-care physicians (not cardiologists) to perform basic cardiac function assessments in a 15-minute visit. Targets early heart-failure detection in primary-care settings.

**Concept 4 — Implantable closed-loop neuromodulator for treatment-resistant depression**

> A second-generation implantable vagus nerve stimulator with closed-loop control based on real-time biomarker sensing, targeted at adult patients with treatment-resistant major depressive disorder who have failed at least three pharmacological regimens.

The four concepts span a deliberate spectrum:
- **Different regulatory pathways** — Class II 510(k) device (Concept 1), wellness/lifestyle device (Concept 2), Class II with AI/ML component (Concept 3), Class III implantable (Concept 4).
- **Different commercial models** — B2B clinical sales, D2C wellness subscription, B2B clinic equipment, payer-reimbursed therapy.
- **Different technical risk profiles** — Mature sensing tech with ML, novel sensing physics, mature imaging with AI assist, surgical implant with closed-loop algorithms.
- **Different security-pass implications** — Concept 4 (Class III implantable) should trigger the strongest security flags because the analysis margins for error are smallest.

This spectrum is what makes the demo memorable: the same engine produces *very different loadouts* for each concept, demonstrating that loadout selection is a meaningful capability.

## 4. The demo's output: a structured analyst memo

For each concept, the demo produces a markdown memo with the following sections (the loadout assembled by the engine determines which sub-agents and skills produce each section):

```
# Device Viability Analysis: [Concept Name]

**Generated by:** agent-loadout demo
**Date:** [generation date]
**Disclaimer:** This is a preliminary analyst review for educational and research
purposes. It is not a clinical recommendation, an investment recommendation, or a
substitute for professional regulatory, medical, or financial advice.

## 1. Concept Summary
[1-paragraph restatement of the concept, with key claims extracted]

## 2. Regulatory Pathway Assessment
[Produced by the regulatory sub-agent]
- Likely FDA classification and pathway (510(k) / De Novo / PMA / wellness exempt)
- Comparable cleared/approved predicates (if any)
- Estimated regulatory timeline and key inflection points
- Key submissions required and typical agency questions for this device class
- Notable risks from the regulatory perspective

## 3. Market & Reimbursement Analysis
[Produced by the market sub-agent]
- Target patient population sizing (US + global where appropriate)
- Reimbursement landscape (existing CPT codes / DRG categories that could apply)
- Adjacent and competing device categories and their commercial trajectories
- Commercial model fit (capital sale / subscription / per-procedure)
- Notable risks from the commercial perspective

## 4. Technical Feasibility
[Produced by the technical sub-agent — bioengineering-anchored]
- State of the underlying sensing/actuating technology
- Known engineering challenges for this specific application
- Comparable technical implementations (open-source projects, published research)
- Estimated R&D maturity required for first IDE/clinical study
- Notable risks from the technical perspective

## 5. IP & Freedom-to-Operate Snapshot
[Produced by the IP sub-agent]
- Notable patent families in adjacent technical areas (illustrative, not exhaustive)
- Common claim structures for this device category
- Likely white space and likely contested space
- Notable risks from the IP perspective

## 6. Comparable Companies & Outcomes
[Produced by the comparables sub-agent]
- 3-5 comparable companies (by stage, funding, exit or current status)
- Patterns across the comparables (what worked, what didn't)
- Distinguishing factors of this concept relative to the comparables

## 7. Synthesis: Top 3 Strategic Implications
[Produced by the synthesizer sub-agent, which reads sections 2-6]
- Three concrete, actionable implications a founder or investor would care about
- For each: what assumption it depends on, and what would invalidate it

## 8. Configuration Used (transparency block)
[Generated by agent-loadout itself, not by a sub-agent]
- Loadout decision: HIT / EVOLVED / COMPOSED / COLDSTART
- Sub-agents invoked, with role and contribution summary
- Skills used, with invocation context
- KB slice loaded (root paths only, not content)
- Security pass result: APPROVED / APPROVED_WITH_WARNINGS / BLOCKED, with warnings if any
- Total cost (USD), total tokens, total wall-clock time
```

The "Configuration Used" block at the end is the trick that makes the demo *about agent-loadout* and not just about clever AI memos. It exposes the machinery. People reading the memo see that the engine made deliberate, transparent choices about how to compose the analysis — that's the differentiator from "magic AI black box."

## 5. The required SkillOS-format components

The demo requires a SkillOS-format library at `demos/customer_skillos_bioeng/`. Components needed:

### 5.1 Sub-agents (`demos/customer_skillos_bioeng/agents/`)

Each is a markdown file with YAML frontmatter and a system prompt, in SkillOS format.

- `regulatory-analyst.md` — System prompt focused on FDA pathways (510(k), De Novo, PMA, wellness exemption), CE marking basics, and comparable predicates reasoning. Trained to produce the "Regulatory Pathway Assessment" section.
- `market-analyst.md` — System prompt focused on patient population sizing, CPT/DRG reimbursement reasoning, commercial model analysis. Trained to produce "Market & Reimbursement Analysis".
- `technical-analyst.md` — System prompt focused on sensing and actuating technologies, R&D maturity assessment, comparable technical implementations. This is the most bioengineering-anchored agent. Trained to produce "Technical Feasibility".
- `ip-analyst.md` — System prompt focused on patent landscape reasoning (illustrative, not exhaustive — the agent is explicit it is not running a real patent search). Trained to produce "IP & Freedom-to-Operate Snapshot".
- `comparables-analyst.md` — System prompt focused on identifying and analyzing comparable companies and their trajectories. Trained to produce "Comparable Companies & Outcomes".
- `synthesizer.md` — System prompt focused on reading sections 2-6 of a draft memo and producing the synthesis section with concrete implications. Distinct role from the other analysts.
- `clinical-domain-router.md` — A meta-agent invoked first that examines the concept and tags its clinical area (cardiology, endocrinology, neurology, etc.) and device-class hint. Used by the loadout router to specialize the loadout per clinical domain.

Note: each of these is a *type* of sub-agent. Multiple specializations may exist (e.g., `regulatory-analyst-class3.md` for implantables vs `regulatory-analyst-wellness.md` for wellness exemptions). The engine learns which specialization to load for which concept.

### 5.2 Skills (`demos/customer_skillos_bioeng/skills/`)

Each is a markdown file describing a procedural capability the sub-agents can invoke.

- `fda-pathway-classification/SKILL.md` — Step-by-step procedure for classifying a device into 510(k) / De Novo / PMA / exempt based on intended use, technology, and predicate availability.
- `cpt-code-reasoning/SKILL.md` — Procedure for reasoning about which existing CPT/HCPCS codes might apply or whether a new code application would be needed.
- `predicate-comparison/SKILL.md` — Structured procedure for comparing a device concept to potential predicates.
- `patient-population-sizing/SKILL.md` — Procedure for estimating addressable patient population using public epidemiological data sources (note: the skill describes the *reasoning approach*, not the data; data is in KB).
- `comparable-company-research/SKILL.md` — Procedure for identifying comparables based on therapeutic area, technology, and stage.
- `failure-mode-checklist/SKILL.md` — Procedure for surfacing common failure modes by device class (used by technical-analyst and synthesizer).

### 5.3 KB chunks (`demos/customer_skillos_bioeng/kb/`)

Markdown documents with hierarchical organization (Karpathy wiki pattern). All content is public-domain framework knowledge, no proprietary data.

```
kb/
├── regulatory/
│   ├── fda/
│   │   ├── 510k-pathway-overview.md
│   │   ├── de-novo-pathway-overview.md
│   │   ├── pma-pathway-overview.md
│   │   ├── wellness-exemption-criteria.md
│   │   └── ai-ml-device-considerations.md  # FDA's AI/ML guidance summary
│   └── eu/
│       └── ce-marking-mdr-overview.md
├── reimbursement/
│   ├── cpt-code-categories.md
│   ├── drg-categories-overview.md
│   └── new-technology-add-on-payment.md
├── therapeutic-areas/
│   ├── cardiology/
│   │   ├── arrhythmia-overview.md
│   │   ├── heart-failure-overview.md
│   │   └── interventional-cardiology-devices.md
│   ├── endocrinology/
│   │   ├── diabetes-overview.md
│   │   └── glucose-monitoring-landscape.md
│   ├── neurology/
│   │   ├── neuromodulation-overview.md
│   │   └── treatment-resistant-depression-overview.md
│   └── primary-care/
│       └── point-of-care-imaging-landscape.md
├── technologies/
│   ├── sensing/
│   │   ├── ecg-on-device-overview.md
│   │   ├── optical-spectroscopy-overview.md
│   │   ├── ultrasound-portable-overview.md
│   │   └── implantable-bio-sensing-overview.md
│   └── ai-ml/
│       └── on-device-inference-medical-overview.md
└── commercial/
    ├── medical-device-commercial-models.md
    ├── d2c-wellness-device-considerations.md
    └── b2b-clinical-sales-considerations.md
```

All KB content is written by the project authors as original synthesis of public-domain knowledge. Cite only public sources (FDA guidance documents, published academic literature, public company filings). No proprietary content.

## 6. The demo's loadout behavior

For Concept 1 (wearable A-fib detector), the engine should compose:

- `clinical-domain-router.md` (always invoked first)
- `regulatory-analyst.md` (specialized to 510(k) Class II if available, else generic)
- `market-analyst.md`
- `technical-analyst.md` invoking `fda-pathway-classification` skill and pulling from `kb/therapeutic-areas/cardiology/arrhythmia-overview.md` and `kb/technologies/sensing/ecg-on-device-overview.md`
- `ip-analyst.md`
- `comparables-analyst.md` invoking `comparable-company-research` skill
- `synthesizer.md`

For Concept 4 (Class III implantable), the engine should compose a *visibly different* loadout, with stronger emphasis on regulatory and IP specialists, and the security pass should flag the analysis with warnings about the limitations of automated reasoning for Class III devices.

The contrast between Concept 1 and Concept 4 loadouts — *visible side by side in the demo output's "Configuration Used" block* — is the core narrative beat.

## 7. Implementation order

If you implement after agent-loadout itself is at least at step 9 of its implementation order (router functional):

1. **Set up `demos/customer_skillos_bioeng/`** — directory structure, README explaining the demo's framing and disclaimers. ~1h.
2. **Write the 6 KB chunks needed for Concept 1** — start with cardiology + arrhythmia + ECG sensing + 510(k) pathway + CPT codes + commercial models. Quality matters more than coverage at this stage. ~6h.
3. **Write the 6 sub-agents needed for Concept 1** — system prompts that produce the right tone and structure for each section. Iterate against actual outputs. ~5h.
4. **Write the 4 skills needed for Concept 1** — procedural markdown for fda-pathway, predicate-comparison, patient-population-sizing, comparable-company-research. ~3h.
5. **Write `bioeng_device_viability_demo.py`** — the runner script that takes a concept file, calls agent-loadout's router, executes the returned loadout, and produces the structured memo. ~4h.
6. **End-to-end run on Concept 1** — generate memo, read it carefully, fix the loadout components based on what's missing. ~3h.
7. **Comparison output: vanilla Claude on the same concept** — produce a side-by-side memo for the README. ~2h.
8. **Add Concepts 2, 3, and 4** — add KB chunks, sub-agent specializations, and skills incrementally as needed. Re-run end-to-end for each. ~6h.
9. **Polish the "Configuration Used" block** — make it visually appealing, accurate, and honest about cost. This is the part that gets screenshotted. ~2h.
10. **Produce the demo's README** — narrative framing, the 4 concepts, side-by-side examples, link to the architecture doc. ~3h.

That is roughly 35 hours, distributed over 3-4 weeks at 10h/week. The demo is not blocking the benchmark and can be developed in parallel by Ismael while the benchmark is built, if labor splits work that way.

## 8. The launch artifact

The demo's outputs become the centerpiece of the v0.1 launch:

- README of agent-loadout opens with one of the four concept memos, with the "Configuration Used" block visible.
- Twitter/X thread shows side-by-side: "Vanilla Claude on this medical device concept" vs "agent-loadout on the same concept", with the configuration block exposed.
- A blog post on EvolvingAgentsLabs walks through one concept end-to-end, explaining how the loadout was selected and why it differs across concepts.
- Targeted outreach to med-tech-flavored accounts on social: bioengineering newsletters, MedTech Strategist, podcasts that cover medical-device startups.

The demo is also the artifact that gets shared in non-technical channels. Friends-of-friends in venture, product roles, or startups can read the memo and immediately understand what the engine does. The benchmark numbers are for technical credibility; the memo is for distribution.

## 9. Hard constraints to enforce

These are non-negotiable:

1. **Every output carries the disclaimer block at the top.** Not at the bottom, not in a footer — at the top, before any analysis content.
2. **No real patient data, no real PHI, no real proprietary clinical data ever enters the demo.** The KB is public-domain framework knowledge synthesized by the authors. The concepts are hypothetical.
3. **The IP analyst is explicit it is not running a real patent search.** It produces *reasoning about likely patent landscape*, not actual patent results. This is a critical legal distinction — running real patent searches and presenting them as guidance creates liability we do not want.
4. **The demo never produces investment recommendations or clinical recommendations.** Outputs are framed as analyst notes for educational and research purposes.
5. **The "Configuration Used" block is always present and always honest.** Including showing failures, security warnings, and cost. If the engine's loadout was suboptimal, the block reflects that.

## 10. Why this demo matters more than it looks

A purely technical benchmark wins credibility. A demo wins memes. The bioengineering demo does the second job specifically.

Most agent-framework demos in 2026 look the same: code generation, email drafting, SQL queries, web scraping. A demo that produces a structured medical-device viability memo *looks different on a feed*. It signals that the project author is not chasing the same problem as everyone else. It connects the project to a real technical identity (bioengineering) instead of generic "AI builder." It opens distribution channels (med-tech press, bioeng communities) that purely technical projects cannot reach.

For a project that needs distribution to capture value (the explicit lesson from LLMunix's failure to monetize), this kind of differentiating demo is not optional flair — it is the lever that makes the whole project legible to people outside the agent-infra bubble.

---

## Appendix A — Why bioengineering specifically over other "wow" domains

Considered alternatives:

- **Legal contract analysis** — overcrowded; mid-market legaltech is saturated with AI demos.
- **Investment memo generation** — touchy SEC implications; many existing demos.
- **Scientific paper triage** — reasonable alternative; could be added in v0.2 as a second showcase.
- **Patent analysis (standalone)** — overlaps with IP-analyst work in the medical device demo; standalone would be redundant.
- **Architecture review for software systems** — reverts to "demo for engineers."

Medical device viability sits at an intersection where (1) the project author has real credibility, (2) the audience is broad and curious, (3) there is no obvious crowded incumbent in AI-generated viability analysis, and (4) the output is intrinsically structured and shareable. None of the alternatives hit all four.

## Appendix B — How this composes with future bioengineering work

If the medical-device viability demo lands well in v0.1, v0.2 can add a second bioengineering showcase on the same KB foundation: clinical trial protocol analysis, scientific paper triage, or biotech competitive intelligence (which would also extend the C-4 plan family in the benchmark). The KB built for this demo is reusable, lowering the cost of subsequent bioengineering content. This compounds the differentiation rather than scattering it.
