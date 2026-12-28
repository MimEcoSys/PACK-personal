---
id: PD.WP.016
name: Selection Criteria
name_ru: Критерии выбора
aliases: ["Критерии отбора"]
status: active
summary: "Персональные критерии для стратегического выбора приоритетных проектов, отражающие ценности и ресурсы"
created: 2026-02-19
last_updated: 2026-12-28
related:
  produced_by: [PD.METHOD.008, PD.METHOD.105]
---

# [PD.WP.016] Selection Criteria

---

## Definition

**Selection Criteria** are personal criteria for selecting priority projects and making strategic decisions. They reflect the agent's values, resources, and interests. Uses qualitative scale (Excellent/Good/Satisfactory/Unsatisfactory), NOT numeric weights. Must include what the agent refuses to do ("anti-criteria"). Updated at strategizing sessions. Selection criteria are the bridge between values (who I am) and projects (what I do).

Selection criteria are NOT:
- A values list (which names values abstractly; criteria operationalize them for decisions)
- A scoring rubric (which assigns numeric weights; criteria use qualitative scale)
- Goals (which describe desired outcomes; criteria describe decision filters)
- Preferences (which are situational; criteria are stable across strategizing sessions)

---

## Purpose

| Function | Description |
|----------|-------------|
| **Decision quality** | Replaces intuition-based selection with explicit criteria |
| **Consistency** | Same criteria applied across strategizing sessions prevent mood-driven shifts |
| **Values alignment** | Ensures projects serve personal values, not just external demands |
| **Downside protection** | Anti-criteria prevent catastrophic choices (maximum acceptable damage) |
| **Transparency** | Makes selection logic inspectable and revisable |

---

## Produced By

| Method | Notes |
|--------|-------|
| [PD.METHOD.008 Strategizing](../03-methods/PD.METHOD.008-strategizing.md) | Created and refined during strategizing sessions |

---

## Consumed By

| Consumer | How Used |
|----------|----------|
| [PD.METHOD.008 Strategizing](../03-methods/PD.METHOD.008-strategizing.md) | Applied to candidate projects to select priorities |
| [Learner](../02-domain-entities/02A-roles.md#learner) | References when making strategic decisions between sessions |

---

## Existence Criteria

| Criterion | Test |
|-----------|------|
| **Written list** | Criteria exist as a document, not "in my head" |
| **Positive criteria** | To start, 2–3 criteria describing what makes a project worth pursuing; more only when needed (author: «выберите для начала 2-3 и постепенно увеличивайте их при необходимости», «вполне достаточно иметь 2-3 основных рабочих критериев»)  |
| **Negative criteria** | At least 1 anti-criterion describing what the agent refuses |
| **Qualitative scale** | Uses Excellent/Good/Satisfactory/Unsatisfactory (not numeric) |
| **Updated at strategizing** | Reread and refined at strategizing sessions; the author's guide sets no fixed frequency  |

**Existence check**: Can another person read these criteria and evaluate a candidate project against them, arriving at a defensible accept/reject decision?

---

## Quality Criteria

| Criterion | Description | How to Verify |
|-----------|-------------|---------------|
| **Discriminating** | Criteria actually distinguish between projects (not "must be good") | Apply to 3 projects; different outcomes? |
| **Values-rooted** | Each criterion traces to a personal value or resource constraint | Value linkage explicit |
| **Anti-criteria present** | Refusal criteria limit maximum downside | At least 1 anti-criterion |
| **Qualitative scale** | No numeric weights or formulas | Scale is Excellent/Good/Satisfactory/Unsatisfactory |
| **Effect on other systems** | When relevant, a criterion covers how a project affects the agent's other roles and systems and whether it lets the agent act at a wider scope | Such a criterion is present or deliberately omitted |
| **Stable but evolving** | Core criteria persist; details refined at strategizing | Compare across sessions |
| **Actually used** | Priority projects were selected using these criteria | Selection rationale references criteria |

---

## Typical Form

| Form | Description |
|------|-------------|
| **Criteria list** | Named criteria with descriptions and qualitative scale definitions |
| **Evaluation table** | Rows: candidate projects. Columns: criteria. Cells: qualitative ratings |
| **Exocortex note** | Structured note with positive and negative criteria sections |

### Minimal Structure

```
## Positive Criteria
| # | Criterion | Description | Excellent | Good | Satisfactory | Unsatisfactory |
|---|-----------|-------------|-----------|------|--------------|----------------|
| 1 | [name] | [what it measures] | [definition] | [definition] | [definition] | [definition] |

## Anti-Criteria (Refusals)
| # | Anti-Criterion | Description | Red Line |
|---|---------------|-------------|----------|
| 1 | [name] | [what I refuse] | [specific boundary] |
```

---

## Anti-Patterns

| Anti-Pattern | Why Problematic |
|--------------|-----------------|
| Numeric weights | Creates illusion of precision; "7.3 vs 7.1" is noise, not signal |
| No anti-criteria | Without refusals, agent takes on catastrophic projects |
| Too many criteria | Author: «рекомендуем не закапываться сразу в большом числе критериев» — the session turns into bureaucracy; 2–3 working criteria are enough  |
| Criteria never applied | Written once, then projects selected by intuition anyway |
| Borrowed criteria | Using someone else's criteria without personalization |
| Only positive | "What I want" without "what I refuse" — missing downside protection |

---

## Related Work Products

| Work Product | Relationship |
|--------------|--------------|
| [PD.WP.007 Priority Projects List](./PD.WP.007-priority-projects-list.md) | Projects selected using these criteria |
| [PD.WP.005 Dissatisfaction List](./PD.WP.005-dissatisfaction-list.md) | Dissatisfactions inform what criteria to include |
| [PD.WP.006 Strategy](./PD.WP.006-strategy.md) | Strategy provides context for criteria formulation |

---

## Failure Modes

| Failure Mode | Link |
|--------------|------|
| Fatal strategic error — no downside limit | PD.FAIL.022 |
| Confusing artifact with description | [PD.FAIL.006](../05-failure-modes/PD.FAIL.006-work-product-is-description.md) |

---

## References

- Produced by: [PD.METHOD.008](../03-methods/PD.METHOD.008-strategizing.md); [PD.METHOD.105](../03-methods/PD.METHOD.105-priority-selection-by-criteria-scale.md) 
- Map: [PD.MAP.001](../07-map/PD.MAP.001.md)

> 2026-12-18 — по руководству автора «Методы саморазвития», раздел 8 (РП-600 Ф33): число критериев «для начала 2–3» вместо «не меньше 3» и «3–7»; снят пересмотр «раз в квартал» (в руководстве частота не задана); добавлен PD.METHOD.105 в produced_by. Текст агента, ждёт подтверждения автором.

> 2026-12-18 — текст, добавленный 18.12 (РП-600 Ф33), подтверждён автором 18.12.2026; пометки «текст агента» сняты.

> 2026-12-28 — добавлено влияние проекта на другие системы и рост охвата (РП-600 И-53). Текст составлен агентом, подтверждено автором 28.12.2026.
