---
id: PD.WP.010
name: Vanishing Notes
name_ru: Список исчезающих заметок
aliases: ["Исчезающие заметки"]
name_en: Vanishing Notes
status: active
summary: "Исчезающие заметки — сырой захват мыслей и резонансов в двух видах (мимолётные и образовательные), подлежащий обязательному разбору и удалению"
created: 2026-02-19
last_updated: 2026-12-28
related:
  produced_by: [PD.METHOD.003, PD.METHOD.004]
---

# [PD.WP.010] Vanishing Notes

---

## Definition

**Vanishing Notes** (исчезающие заметки) are the raw capture layer of the creative pipeline. Two kinds exist, as in the guide «Методы саморазвития» (chapter on the work products of thinking by writing):

1. **Fleeting** (мимолётные) — spontaneous: captured on smartphone during the day when ideas arise unexpectedly.
2. **Educational** (образовательные) — created during systematic slow reading at moments of cognitive resonance.

Key property: they are VANISHING — they must be sorted into drafts and then deleted. Accumulation of unsorted notes is a failure mode (PD.FAIL.015). Vanishing notes are not a knowledge base; they are a transit buffer.

Vanishing notes are NOT:
- Permanent notes (which are curated and organized)
- Drafts (which have structure and intent — drafts come after sorting vanishing notes)
- A journal (which records events chronologically)
- A knowledge base (which stores organized, cross-linked information)

> **Relation to PD.WP.003:** PD.WP.003 (Educational Notes) covers only the educational kind. This WP covers BOTH kinds (fleeting + educational) and formalizes the mandatory deletion property.

---

## Purpose

| Function | Description |
|----------|-------------|
| **Capture** | Prevents loss of spontaneous ideas and reading resonances |
| **Externalisation** | Moves thoughts from working memory to persistent medium |
| **Pipeline entry** | Feeds the creative pipeline (vanishing notes → draft → publication) |
| **Low friction** | Minimal format requirements enable rapid capture without interrupting flow |

---

## Produced By

| Method | Notes |
|--------|-------|
| [PD.METHOD.003 Systematic Slow Reading](../03-methods/PD.METHOD.003-systematic-slow-reading.md) | Educational notes at moments of cognitive resonance |
| [PD.METHOD.004 Thinking in Writing](../03-methods/PD.METHOD.004-thinking-in-writing.md) | Fleeting notes during the day |

---

## Consumed By

| Consumer | How Used |
|----------|----------|
| [PD.METHOD.004 Thinking in Writing](../03-methods/PD.METHOD.004-thinking-in-writing.md) | Sorted into drafts during writing sessions |
| [Learner](../02-domain-entities/02A-roles.md#learner) | Weekly review and sorting of accumulated notes |

---

## Existence Criteria

| Criterion | Test |
|-----------|------|
| **Notes exist in exocortex inbox** | Can be found in designated capture location |
| **Content is raw** | Unpolished thought, not edited prose |
| **Regular sorting** | Notes are sorted at least once per week |
| **Deletion after sorting** | Sorted notes are deleted from inbox (not accumulated) |
| **Two kinds present** | Both fleeting and educational captures occur |

**Existence check**: Can another person find the inbox, see raw captures, and verify that sorted notes are being deleted (not endlessly accumulated)?

---

## Quality Criteria

| Criterion | Description | How to Verify |
|-----------|-------------|---------------|
| **Capture speed** | Notes are captured within minutes of the thought | Low-friction tool available |
| **Sufficient context** | Each note has enough context to be understood a week later | Review after delay |
| **Inbox bounded** | Inbox does not grow beyond 1-2 weeks of unsorted notes | Count and date check |
| **Sorting regularity** | At least weekly sorting session occurs | Date of last sorting |
| **No permanent residence** | No note stays in inbox longer than 2 weeks | Age check |

---

## Typical Form

| Form | Description |
|------|-------------|
| **Smartphone note** | Quick capture in notes app or messenger (self-message) |
| **Margin annotation** | Highlight + short note in reading material |
| **Voice memo** | Spoken capture when writing is impractical |
| **Exocortex inbox entry** | Note in designated inbox folder |

### Minimal Structure

```
[date] [type: spontaneous | educational]
[raw thought / resonance / idea]
[optional: source reference for educational type]
```

### Subtype: Hypothesis Note

A vanishing note may carry a prediction about the world with a checkable verdict ("if X, then Y", "it must be true that Z"). Capture stays raw — same minimal structure above, no extra fields at capture time (over-formatting at capture is the anti-pattern this WP exists to prevent). The 4-field structure (claim, confidence %, falsification criterion, review date — [PD.FORM.083](../02-domain-entities/formalizations/PD.FORM.083-note-categories.md) §3) is filled during Note-Review as a draft, then confirmed by the pilot — not authored at capture. Distinguishing test: is there an answer to "what would prove this wrong?" — if yes, route to hypotheses-log.md as Hypothesis, not to WeekPlan/DayPlan as Task.

---

## Anti-Patterns

| Anti-Pattern | Why Problematic |
|--------------|-----------------|
| Accumulating without sorting | Inbox grows to hundreds of notes, becomes unusable (PD.FAIL.015) |
| Over-formatting at capture | High friction kills capture habit — notes should be raw |
| Treating vanishing notes as permanent | Defeats the pipeline; notes stay raw forever |
| Only one kind | Missing fleeting OR educational capture means incomplete pipeline |
| No deletion discipline | "Maybe I'll need it" hoarding — sorted notes must be deleted |

---

## Related Work Products

| Work Product | Relationship |
|--------------|--------------|
| [PD.WP.003 Educational Notes](./PD.WP.003-educational-notes.md) | Kind of this WP — covers only educational notes |
| [PD.WP.004 Draft](./PD.WP.004-draft.md) | Next stage — vanishing notes are sorted into drafts |
| [PD.WP.011 Draft List](./PD.WP.011-draft-list.md) | Collection of drafts produced from sorted vanishing notes |

---

## Failure Modes

| Failure Mode | Link |
|--------------|------|
| Unsorted vanishing notes accumulation | PD.FAIL.015 |
| Confusing artifact with description | [PD.FAIL.006](../05-failure-modes/PD.FAIL.006-work-product-is-description.md) |

---

## References

- Produced by: [PD.METHOD.003](../03-methods/PD.METHOD.003-systematic-slow-reading.md), [PD.METHOD.004](../03-methods/PD.METHOD.004-thinking-in-writing.md)
- Creative pipeline: [PD.FORM.005](../02-domain-entities/formalizations/PD.FORM.005-creative-pipeline.md) (stage 1)
- Map: [PD.MAP.001](../07-map/PD.MAP.001.md)
