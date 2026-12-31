---
artifact: process-steps-as-is
project: partial-early-repayment
version: 1
date: 2026-12-31
sources:
  - requirements/glossary/glossary-partial-early-repayment-v4.md
  - elicitation docs/partial-early-repayment/03-vstrecha-riski-yuristy-komplaens.md
  - elicitation docs/partial-early-repayment/04-nablyudenie-otdelenie-kontakt-centr.md
  - elicitation docs/partial-early-repayment/08-chernovik-process-po-shagam.md
  - ответы пользователя, 2026-12-31
depends_on:
  - requirements/business-process-registry/business-process-registry-as-is-partial-early-repayment-v2.md
  - requirements/stakeholder-matrix/stakeholder-matrix-partial-early-repayment-v2.md
  - requirements/business-rules/business-rules-partial-early-repayment-v2.md
---

# BP-03. Проверка комплаенса

**Режим:** AS-IS
**Статус:** ✅ Готов, пропущено вопросов: 1
**Источники:** business-process-registry-as-is-partial-early-repayment-v2.md; stakeholder-matrix-partial-early-repayment-v2.md; business-rules-partial-early-repayment-v2.md; glossary-partial-early-repayment-v4.md; 03-vstrecha-riski-yuristy-komplaens.md (шаг 1); 04-nablyudenie-otdelenie-kontakt-centr.md (триггер); 08-chernovik-process-po-shagam.md (шаги 2, А1.1); ответы пользователя, 2026-12-31
**Триггер:** комплаенс получил по почте скан заявления на ЧДП с крупной суммой
**Результат:** комплаенс ответил кредитному специалисту, что заявление на ЧДП можно принять
**Участники:** Сотрудник комплаенса

## Happy path

| № | Роль | Шаг | Правило |
|---|---|---|---|
| 1 | Сотрудник комплаенса | Проверить заявление на ЧДП | — |
| 2 | Сотрудник комплаенса | Сообщить кредитному специалисту письмом, что заявление на ЧДП можно принять | — |

## Ответвления

| ID | Откуда (шаг) | Условие | № | Роль | Шаг | Правило | Куда ведёт |
|---|---|---|---|---|---|---|---|
| А1 | на шаге 1 | Комплаенс не одобрил | А1.1 | Сотрудник комплаенса | Сообщить кредитному специалисту письмом, что заявление на ЧДП нельзя принять | — | завершение: ЧДП не одобрено |

## Схема

Файл: [BP-03-proverka-komplaensa.puml](BP-03-proverka-komplaensa.puml)

## Открытые вопросы

| ID | Шаг | Вопрос | Статус | Ответ |
|---|---|---|---|---|
| Q-01 | 2, А1.1 | Шаги 2 и А1.1 взяты только из черновика 08-chernovik-process-po-shagam.md («отвечает письмом, можно ли принять»). Верны? | Отвечен | Да, ответ комплаенса приходит письмом. (со слов пользователя, 2026-12-31) |
| Q-02 | 2, А1.1 | Кому сотрудник комплаенса отправляет ответ: кредитному специалисту или отделу сопровождения кредитов? Кто передаёт решение дальше? | Отвечен | Ответ приходит письмом кредитному специалисту, он сообщает его отделу сопровождения. (со слов пользователя, 2026-12-31) |
| Q-03 | 1 | Запрашивает ли комплаенс сейчас документы о происхождении денег до решения или после отказа и через кого? В 03 и в BR-124 документы описаны, но BR-124 относится к новому порядку. | Пропущен |  |

## Замечания

- Каталог бизнес-правил описывает порядок после запуска ЧДП в мобильном приложении. В колонке «Правило» стоят только те правила, действие которых сейчас подтверждают материалы.
- Крупная сумма сейчас — от 3 000 000 ₸ по одному заявлению (03, 04). BR-74 описывает новый способ подсчёта.
- На проверку у комплаенса 1 рабочий день (03), в каталоге новый срок — BR-76.
- Скан приходит по почте. АРМ «Комплаенс» в этом процессе появится только после запуска (07-chernovik-processy-uchastniki.md).
- Как ответ доходит до отдела сопровождения кредитов и что бывает при отказе, описано в BP-02 (А4, А6) и BP-08 (А4, А5).

Цифры вида 04 — номера файлов из `elicitation docs/partial-early-repayment/`.
