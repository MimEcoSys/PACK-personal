---
id: PD.FAIL.001
name: Time Accounting Confused with Pomodoro
category: distinction-confusion
type: methodological
severity: major
status: active
summary: \"Ошибка: считать учётом времени число «помидорок» или сам таймер; включение трекера как ритуал входа в роль — не ошибка\"
created: 2025-02-04
last_updated: 2026-12-15
related:
  violates: [D.003, D.009]
  applies_to: [PD.METHOD.001]
---

# [PD.FAIL.001] Time Accounting Confused with Pomodoro

---

## Definition

<!-- добавлено при доработке Ф33 15.12, текст агента: проверить автору -->
Ошибка — считать учётом времени число «помидорок» или сам таймер: «сделал 8 помидорок» вместо записи отрезков по делам и итога недели. Учёт — это регистрация: какие отрезки, над каким делом, сколько в сумме за неделю.

Не ошибка: включение трекера как ритуал входа в роль (какая роль, какой метод, какой рабочий продукт) помогает сосредоточиться. Руководство «Методы саморазвития» (в тексте курса — «Практики саморазвития», раздел 2) прямо описывает такой ритуал. Это соседний приём — вход в роль; его можно вести вместе с учётом, но сосредоточение — его результат, а не результат учёта.

---

## Error Type

**Type**: `methodological` — confusion between two different methods

| Error Type | Description |
|------------|-------------|
| ontological | Misidentifying the type of entity |
| **methodological** | Confusing one method with another |
| role-based | Misassigning responsibilities |
| instrumental | Confusing tool with method |
| deprecated-interpretation | Using outdated understanding |

---

## Detection Test

**How this error manifests in speech/text:**

| Symptom | Example |
|---------|---------|
| Work interval framing | "I'll do 25-minute accounting sessions" |
| Break structure | "After accounting, I take a 5-minute break" |
| Timer-centricity | "My accounting timer went off" |
| Session counting | "I did 8 accounting sessions today" |
| <!-- добавлено при доработке Ф33 15.12, текст агента: проверить автору --> Подсчёт помидорок вместо учёта | «Сегодня 8 помидорок» — без записи, над каким делом шли отрезки, и без итога недели |

**Test question**: Does the person describe accounting as a way to structure work, or as a way to record time?

<!-- добавлено при доработке Ф33 15.12, текст агента: проверить автору -->
**Не признак ошибки:** «включение трекера помогает мне войти в роль и сосредоточиться» — это соседний приём (вход в роль), а не смешение методов.

---

## Why This Is an Error

| Aspect | Pomodoro | Time Accounting |
|--------|----------|-----------------|
| **Purpose** | Structure work intervals | Register time allocation |
| **Orientation** | Future (next interval) | Past (what happened) |
| **Output** | Completed intervals | Allocation data |
| **Mechanism** | Prescribed duration | Observed duration |

Pomodoro prescribes how to work. Time accounting describes how time was spent. Confusing them means expecting registration to produce focus, which it cannot do.

---

## Correct Distinction

**Reference**: [D.003 Accounting vs. Planning](../01-domain-contract/01B-distinctions.md#d003-accounting-vs-planning), [D.009 Registration vs. Intervention](../01-domain-contract/01B-distinctions.md#d009-registration-vs-intervention)

Time accounting registers facts about past time allocation. Pomodoro prescribes future work intervals. They can coexist (one can account for Pomodoro sessions) but serve different functions.

---

## Risk / Harm

| Risk | Description |
|------|-------------|
| **Method abandonment** | <!-- добавлено при доработке Ф33 15.12, текст агента: проверить автору --> «Учёт не помогает сосредоточиться» — сосредоточение даёт вход в роль, а не сама запись; ожидание от учёта чужого результата ведёт к ложному выводу |
| **Data contamination** | Учёт подменяется подсчётом «помидорок»: число интервалов записано, а дела, категории и итог недели — нет <!-- добавлено при доработке Ф33 15.12, текст агента: проверить автору --> |
| **Misattribution** | Attributing focus failures to accounting method |

---

## Related Items

| Type | Item | Relationship |
|------|------|--------------|
| Method | [PD.METHOD.001](../03-methods/PD.METHOD.001-time-accounting.md) | Misapplied when this error occurs |
| Distinction | [D.003](../01-domain-contract/01B-distinctions.md#d003-accounting-vs-planning) | Clarifies the difference |
| Distinction | [D.009](../01-domain-contract/01B-distinctions.md#d009-registration-vs-intervention) | Registration does not intervene |

---

## Detection Methods

| Method | When to Apply |
|--------|---------------|
| Speech analysis | When agent describes "accounting sessions" with duration structure |
| Expectation check | <!-- добавлено при доработке Ф33 15.12, текст агента: проверить автору --> Когда человек ждёт сосредоточения от самой записи, а не от входа в роль |
| Подмена учёта таймером | Человек отчитывается числом «помидорок» без записи, на какое дело ушёл отрезок; запись отрезков в трекере «Помодоро» по руководству — допустимый способ учёта <!-- добавлено при доработке Ф33 15.12, текст агента: проверить автору --> |
