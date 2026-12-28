---
id: PD.WP.013
name: My Leisure Practices
name_ru: Список практик досуга
aliases: ["Мои практики досуга"]
name_en: My Leisure Practices
status: active
summary: "Таблица личных практик досуга, организованных по временным горизонтам: от минут до лет"
created: 2026-02-19
last_updated: 2026-12-28
related:
  produced_by: [PD.METHOD.006]
  consumed_by: [PD.METHOD.069]
---

# [PD.WP.013] My Leisure Practices

---

## Definition

**My Leisure Practices** is a table of all personal leisure practices organized by time horizons (hour, day, week, month, quarter, year). Classes include: motor/sports, health maintenance, cultural-educational, passive rest, and "at least once" experiences. Updated during leisure organization practice. This is a personal inventory — not a prescription of what leisure should look like.

A leisure practices table is NOT:
- A schedule (which assigns time slots; this is an inventory of what exists)
- A wellness plan (which prescribes health interventions; this catalogs actual practices)
- A bucket list (which lists aspirations; this records what the agent actually does)
- A fitness program (which is one class of leisure practice, not the whole)

---

## Purpose

| Function | Description |
|----------|-------------|
| **Visibility** | Makes the full range of leisure practices explicit |
| **Balance check** | Reveals gaps in time horizons or practice classes |
| **Echeloned planning** | Enables planning leisure across multiple time horizons |
| **Anti-neglect** | Prevents leisure from being squeezed out by work expansion |

---

## Produced By

| Method | Notes |
|--------|-------|
| [PD.METHOD.006 Leisure Organization](../03-methods/PD.METHOD.006-leisure-organization.md) | Created and maintained during leisure planning sessions |

---

## Consumed By

| Consumer | How Used |
|----------|----------|
| [PD.METHOD.009 Planning](../03-methods/PD.METHOD.009-planning.md) | Leisure practices are scheduled into daily/weekly plans |
| [PD.METHOD.006 Leisure Organization](../03-methods/PD.METHOD.006-leisure-organization.md) | Reviewed and updated quarterly |
| [PD.METHOD.069 Изменение стиля](../03-methods/PD.METHOD.069-style-change.md) | Раздел «Сложные удовольствия» — кандидаты нового метода при триггере тяги к «лёгкому» удовольствию |
| [Learner](../02-domain-entities/02A-roles.md#learner) | Selects specific leisure activities from the inventory |

---

## Existence Criteria

| Criterion | Test |
|-----------|------|
| **Written table** | Table exists with time horizons as organizing dimension |
| **At least 3 horizons** | Practices listed for at least 3 different time horizons |
| **Multiple classes** | At least 2 different practice classes represented |
| **Updated quarterly** | Last update within the past quarter |
| **Weekly state mark** | Each practice has its current state marked once a week, with a date (по PD.METHOD.006) |
| **Personal** | Contains the agent's actual practices, not generic recommendations |

**Existence check**: Can another person read this table and understand what specific leisure practices the agent engages in across different time horizons?

---

## Quality Criteria

| Criterion | Description | How to Verify |
|-----------|-------------|---------------|
| **All horizons covered** | From hourly breaks to annual experiences | 6 horizons present |
| **All classes represented** | Motor, health, cultural, passive, "at least once" | 5 classes present |
| **Actually practiced** | Items reflect real behavior, not aspirations | Cross-check with time budget |
| **Specific enough** | "Swimming, Tue/Thu 7am" not just "sports" | Details present |
| **Quarterly review** | Updated to reflect seasonal changes and new interests | Date freshness |

---

## Typical Form

| Form | Description |
|------|-------------|
| **Matrix table** | Rows: time horizons. Columns: practice classes. Cells: specific practices |
| **List by horizon** | Sections for each horizon with practices listed under each |
| **Exocortex note** | Structured note with tags for horizon and class |

### Minimal Structure

```
| Horizon | Motor/Sports | Health | Cultural | Passive | "At Least Once" |
|---------|-------------|--------|----------|---------|----------------|
| Hour | [stretch] | — | — | [tea break] | — |
| Day | [walk] | [sleep routine] | [reading] | [music] | — |
| Week | [gym ×3] | — | [museum] | [movie] | — |
| Month | [hike] | [massage] | [concert] | — | [new restaurant] |
| Quarter | [sports event] | [checkup] | [course] | [vacation] | [new city] |
| Year | [marathon] | — | [festival] | [long trip] | [new country] |
```

### Раздел «Сложные удовольствия» (список замен)

<!-- перенесено при проработке Ф33 11.12 из PD.METHOD.083 (снят решением пилота № 2, пачка 2): содержание — из материалов автора (учебная программа принципов, разбор B1; руководство мастерской МИМ; строка Б1 каталога практик досуга PD.CAT.002); формулировки — текст агентов 27.11 -->
Отдельный раздел таблицы: личный список «сложных» удовольствий — занятий, которые требуют усилия на входе и наполняют (например, до десяти; в учебной программе — «10 активностей, которые меня наполняют»). «Лёгкое» удовольствие — лента, бесконечный скроллинг, быстрая разрядка, не требующая усилия. В других материалах пары называются «быстрое / творческое» удовольствие ([D.096](../01-domain-contract/01B-distinctions.md)) или «пассивный / активный» досуг.

Список служит заготовкой замены, а не запретом: по тезису учебной программы принципов (разбор B1), «запрет не работает, замена работает» — запрет оставляет пустоту, которую «лёгкое» удовольствие снова заполняет (в своде FPF прямой опоры нет). Тяга к «лёгкому» удовольствию — повторяющийся триггер, и замена по нему идёт методом изменения стиля ([PD.METHOD.069](../03-methods/PD.METHOD.069-style-change.md)): новый метод берётся из этого раздела, запись случая — «что сделал, наполненность до и после по одной шкале от 1 до 5», случаи тяги без замены тоже записываются. Отметки «до и после» — подсказка самому человеку, а не доказательство длительного результата.


Человек сам выбирает занятия для списка и сам делает замену; ИИ-среда может хранить список и записи, посчитать итог недели, но удовольствие за человека не выбирает.

**Снято при проработке, место не решено (автору).** Из PD.METHOD.083 сюда не перенесены:
- недельный итог замен;
- черновой сигнал «бесконтрольный скроллинг больше двух часов в день три и более дней за неделю» (реестр методов стиля жизни пилота, 07.08.2026; построчно пилотом не подтверждён);
- критерий пересмотра: по записям за 28 дней доля случаев тяги, закончившихся заменой, в последние 7 дней ниже, чем в первые 7, и при учёте времени — время в «лёгких» занятиях в последние 7 дней не ниже, чем в первые 7;
- четыре искажения: «Запрет вместо замены», «Замена ради галочки», «Учёт только удач», «Отметка как доказательство»;
- сила «Отдых ↔ усилие»: в сильной усталости «сложное» удовольствие может быть неподъёмным, тогда нужен отдых, а не замена;
- граница с контролем внимания ([PD.METHOD.082](../03-methods/PD.METHOD.082-attention-control.md)): там — отвлечения во время работы;
- типичные сбои [PD.FAIL.041](../05-failure-modes/PD.FAIL.041-quick-pleasure-displacement-cycle.md) «Цикл вытеснения быстрыми удовольствиями» и [PD.FAIL.020](../05-failure-modes/PD.FAIL.020-passive-leisure-default.md) «Досуг по умолчанию — пассивный»;
- различение [D.066](../01-domain-contract/01B-distinctions.md) «Прямое удовольствие ≠ удовольствие через создание систем»;
- опора на свод принципов (сверка 27.11.2026: прямой опоры на замену удовольствий в своде нет; CB.12 — слабая аналогия для заранее составленного списка; A.3.1.WT и SYSE.46 — основание критерия пересмотра и искажений).

Все эти разделы остаются только в тексте снятого PD.METHOD.083.

---

## Anti-Patterns

| Anti-Pattern | Why Problematic |
|--------------|-----------------|
| Only one class | All leisure is "Netflix" — no motor, cultural, or health practices |
| Only short horizons | Hourly/daily practices exist but no quarterly or annual — no anticipation |
| Aspirational list | Lists what agent wants to do but doesn't actually do |
| Never updated | Same list from 2 years ago despite changed interests |
| Work disguised as leisure | "Educational" practices that are actually professional tasks |

---

## Related Work Products

| Work Product | Relationship |
|--------------|--------------|
| [PD.WP.014 Daily Routine](./PD.WP.014-daily-routine.md) | Daily routine allocates time blocks for leisure practices |
| [PD.WP.001 Time Budget](./PD.WP.001-time-budget.md) | Time budget verifies leisure time is actually spent |

---

## Failure Modes

| Failure Mode | Link |
|--------------|------|
| Confusing artifact with description | [PD.FAIL.006](../05-failure-modes/PD.FAIL.006-work-product-is-description.md) |

---

## References

- Produced by: [PD.METHOD.006](../03-methods/PD.METHOD.006-leisure-organization.md)
- Leisure classification: PD.FORM.009 (Leisure Practice Classification)
- Principle: PD.PRINC.011 (Echeloned Leisure)
- Map: [PD.MAP.001](../07-map/PD.MAP.001.md)

> 2026-12-17 — текст подтверждён автором (РП-600 Ф33, пачки 1, 2 и П1-3б): оставшиеся пометки «текст агента» сняты.

> 2026-12-26 — текст, добавленный 26.12 (РП-600 Ф32), подтверждён автором 26.12.2026 после независимой проверки; пометки «текст агента» сняты.
