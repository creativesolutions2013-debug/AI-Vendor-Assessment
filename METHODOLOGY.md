# Methodology

This note explains the reasoning behind the fictional sample. It is original portfolio work, not employer work, not a certification artifact, and not a reproduction of ISO/IEC 42001 or any third-party template.

## Start with the use, not the model

An inventory that only names a model and vendor misses the risk. The useful questions are: who uses the system, who is affected, what data enters it, what comes out, what decision can change because of that output, and who can stop or override it?

That is why both sample systems have an explicit decision boundary. The vendor evidence assistant drafts cited summaries; an analyst makes the disposition. The knowledge copilot drafts answers; it does not approve requests or complete transactions.

## Impact assessment is separate from risk scoring

Impact assessment is a structured look at context and affected people. This workbook uses eight categories for every system:

- Accountability
- Transparency
- Fairness
- Privacy
- Reliability
- Safety
- Explainability
- Environmental Impact

Each row records possible benefit and harm, existing safeguards and the evidence behind the judgement. No score is assigned at this stage.

A category can deserve careful thought without becoming a risk-register entry. In the sample, neither system controls a physical process, so Safety is considered and monitored rather than inflated into a scored risk. Environmental impact is also recorded honestly: current volume is modest, provider allocation data is limited, and a material change in volume or model size would trigger another look.

Only warranted findings are promoted. The link from impact ID to risk ID preserves why each risk exists.

## Writing the risk

A useful risk statement has three parts:

> Because **[cause]**, **[event]** may happen, leading to **[consequence]**.

"AI hallucination" is a topic, not a risk. A better statement says that because retrieval can miss or misread evidence, an unsupported vendor finding may be recorded, including treating absent evidence as a failed control.

That distinction matters in assurance work. **Absence of evidence is not proof of control failure.** It means the control has not been demonstrated with the material available. The correct next step may be a better search, a clarification request, a different document, or an analyst judgement that the gap itself matters. The workbook keeps "evidence not found" separate from failure.

## Scoring

Consequence is assessed across five dimensions:

1. People
2. Legal / regulatory
3. Financial
4. Reputational
5. Operational

Overall consequence is the **maximum** of the five. Averaging is tempting and wrong for this purpose: a severe privacy or people impact should not become moderate because the expected financial loss is small.

```text
Overall consequence = MAX(people, legal, financial, reputational, operational)
Score = overall consequence x likelihood
```

Both scales run from 1 to 5.

| Score | Level | Response |
|---:|---|---|
| 1–4 | Low | Monitor and keep the record current |
| 5–9 | Medium | Owner review and a dated treatment or acceptance decision |
| 10–16 | High | Treatment required, with a senior owner and evidence |
| 17–25 | Critical | Immediate escalation; pause or constrain use unless an authorised executive accepts the exposure in writing |

The sample has no Critical risk. That is deliberate. A credible register does not need a red item to look serious, and inflating likelihood to create one would weaken the exercise.

## Human review that can actually work

"Human in the loop" can become a slogan. A reviewer needs time, competence, source access, authority to disagree and a record of the decision.

For the vendor assistant, the treatment therefore requires:

- a precise citation or an explicit "evidence not found" outcome;
- an independent analyst disposition and rationale;
- second review for high-risk vendors;
- sampling for rubber-stamping and analyst overrides;
- document version, passage, prompt version and model version in the audit trail.

For the knowledge copilot, oversight sits mainly with content owners and the platform team: source ownership, review dates, feedback routing, citation sampling and permission tests.

## Evidence discipline

A policy, plan or screenshot may show intent. It does not always show that a control operated.

Each treatment names the evidence required: a regression pack, negative access tests, an owner register, a clean-up report, a reperformance test, or sampled quality results. The evidence log links that record to the risk and states its review status and retention.

Evidence should also be proportionate. Collecting more personal or confidential data than the control needs creates the next risk.

## Residual risk and acceptance

Residual consequence often stays high even when likelihood falls. Restricted information leaking to the wrong employee would still be serious after better labels and access tests; it should simply be less likely. Two sample residual risks therefore remain High and are only conditionally accepted.

Acceptance is not the absence of objection. The record needs:

- the treatment and evidence relied on;
- residual consequence, likelihood and level;
- an authorised decision-maker;
- the decision and date;
- conditions, if any;
- the event or date that forces reassessment.

Pending is an honest status. It is better than recording acceptance nobody gave.

## Statement of Applicability

The SoA uses original generic control themes organised by A.2–A.10 reference. It does not reproduce licensed standard text or titles. Before real audit use, every row must be mapped to a licensed copy of ISO/IEC 42001, and the scope must be checked against the organisation's actual AI management system.

Exclusions need reasons tied to scope. The sample excludes controls specific to physical or robotic systems because neither fictional system controls equipment, and controls specific to in-house foundation-model training because both systems use hosted models and approved retrieval sources. Provider due diligence still applies.

## Reassessment triggers

Do not wait for an anniversary if the system changes. Reassess after:

- an incident or serious wrong output;
- a material model, provider, prompt, data-source or access-model change;
- a new user or affected group;
- expanded decision authority or automation;
- a new data type or retention period;
- repeated feedback, overrides or citation errors;
- a vendor, legal or regulatory change that affects the use;
- the scheduled review date.

## Limits

Excel is good for a transparent sample and a small register. It is not, by itself, access control, workflow enforcement, model monitoring or an audit system. A real programme should connect the register to identity, document management, ticketing, testing, logging and incident processes, and should calibrate scales and acceptance authority before use.
