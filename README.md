# AI Impact and Risk Assessment — Portfolio Sample

An original, Excel-based sample showing how I would take an AI system from inventory through impact assessment, risk scoring, treatment, residual-risk acceptance, applicability decisions and linked evidence.

The organisation is **Northstar Consumer Goods (fictional)**. Its two systems, people, dates, findings and evidence are invented for this portfolio exercise.

## Honest scope

- This is a portfolio sample applying my governance, risk, compliance and third-party risk experience to AI systems.
- It is **not employer work**, does not contain employer or client information, and is not a certification artifact.
- I do not claim ISO/IEC 42001 certification from this sample.
- The workbook is ISO/IEC 42001-*aligned in workflow only*. It does not reproduce the standard's licensed text or control titles. Before audit use, map the Statement of Applicability to a licensed copy of the standard and calibrate the criteria to the organisation.

## What it demonstrates

Two systems are carried through the workbook by ID:

1. **AI-001 — Vendor Evidence Review Assistant.** A human-in-the-loop pilot that helps analysts locate and cite vendor assurance evidence. It does not make the vendor decision. A central rule is that absence of evidence is not proof of control failure: "not found" and "failed" are different outcomes.
2. **AI-002 — Internal Knowledge Copilot.** A permission-aware staff copilot whose main exposures are restricted-source leakage, stale guidance, weak citations and unclear content ownership.

The completed sample contains 2 systems, 16 impact rows (eight categories for each system), 11 warranted risks (6 High, 5 Medium), 11 treatment rows, 14 evidence records, and 29 Statement of Applicability rows, including two reasoned exclusions.

## Workflow

```mermaid
flowchart LR
    A[AI asset inventory] --> B[Eight-category impact assessment]
    B --> C{Warranted finding?}
    C -- No --> D[Record reasoning and monitor]
    C -- Yes --> E[Risk register]
    E --> F[Highest consequence x likelihood]
    F --> G[Treatment, owner and evidence]
    G --> H[Residual risk acceptance]
    H --> I[Statement of Applicability]
    I --> J[Evidence log and dashboard]
    J --> K{Material change, incident<br/>or review date?}
    K -- Yes --> B
```

## Workbook guide

| Sheet | Purpose |
|---|---|
| `Dashboard` | Live counts and the workflow at a glance |
| `AI_Asset_Inventory` | Purpose, owners, users, data, decision boundary, oversight and review triggers |
| `Impact_Assessment` | Accountability, Transparency, Fairness, Privacy, Reliability, Safety, Explainability and Environmental Impact, assessed before scoring |
| `Risk_Register` | Cause → event → consequence statements; five consequence dimensions; overall consequence is the maximum |
| `Risk_Treatment` | Actions, owners, dates, evidence required, residual score and explicit acceptance |
| `SoA` | Original generic control themes organised by A.2–A.10 reference, with justified exclusions |
| `Evidence_Log` | Evidence linked back to systems and risks by ID |
| `Risk_Criteria` | Consequence and likelihood scales, score bands and operating rules |
| `Lists` | Controlled dropdown values |

Score bands are consistent throughout: **1–4 Low** (monitor), **5–9 Medium** (owner review), **10–16 High** (treatment required), and **17–25 Critical** (immediate escalation).

## How to use

1. Start with `AI_Impact_and_Risk_Assessment_Template.xlsx`.
2. Give every system a stable ID and define what it may and may not decide.
3. Complete all eight impact categories before assigning any score.
4. Promote only warranted findings. Keep the reasoning for findings you do not promote.
5. Write each risk as a cause, event and consequence. Score people, legal/regulatory, financial, reputational and operational consequence separately.
6. Let the formulas calculate overall consequence, score, level and dashboard counts.
7. Name a treatment owner, due date and the evidence that will prove the control operated.
8. Record who accepted residual risk, on what date, and what event forces reassessment.
9. Map the SoA to a licensed standard before relying on it for an audit.

To rebuild both workbooks:

```bash
python3 -m pip install openpyxl
python3 scripts/build_workbooks.py --out .
```

## Design decisions

- **Impact is not scored.** Scoring too early turns a broad discussion about people and context into a number hunt.
- **Overall consequence is the maximum, not an average.** Severe harm to people should not be diluted by low financial impact.
- **Not every impact becomes a risk.** Five sample findings stay in the impact sheet with monitoring reasoning.
- **Human oversight must be specific.** "Human in the loop" is only useful when the workbook says who decides, what they check and what they can override.
- **A planned action is not evidence.** Treatment rows name the artifact or test result required.
- **Residual acceptance is a decision.** It needs an authorised person, a date and a trigger, not just a lower score.
- **IDs carry the lineage.** System, impact, risk, treatment and evidence records can be traced without relying on row order.

## Skills demonstrated

AI governance design, impact assessment, risk register design, third-party risk judgement, evidence discipline, human oversight, control applicability, residual-risk governance, Excel formulas and validation, and reproducible Python generation with `openpyxl`.

## Suggested repository structure

```text
ai-risk-management-sample/
├── README.md
├── METHODOLOGY.md
├── AI_Impact_and_Risk_Assessment_Sample.xlsx
├── AI_Impact_and_Risk_Assessment_Template.xlsx
└── scripts/
    └── build_workbooks.py
```

## Inspiration

The general idea of presenting an AI assessment as a connected workbook was inspired by this public video: https://youtube.com/watch?v=x4LRXkKuUJs

The wording, fictional data, criteria, control themes and implementation here are original. The link is a credit for inspiration, not a claim of endorsement by the video creator.

## Author

Francis Aboagye — cybersecurity governance, risk, compliance and third-party risk professional.
