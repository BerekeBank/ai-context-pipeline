---
artifact: business-process-registry-to-be
project: partial-early-repayment
version: 2
date: 2026-12-31
sources:
  - elicitation docs/partial-early-repayment/01-celi-problemy-metriki.md
  - elicitation docs/partial-early-repayment/02-vstrecha-vladelec-produkta.md
  - elicitation docs/partial-early-repayment/03-vstrecha-riski-yuristy-komplaens.md
  - elicitation docs/partial-early-repayment/04-nablyudenie-otdelenie-kontakt-centr.md
  - elicitation docs/partial-early-repayment/05-vstrecha-it-ib.md
  - elicitation docs/partial-early-repayment/06-intervyu-klienty-persony.md
  - elicitation docs/partial-early-repayment/07-chernovik-processy-uchastniki.md
  - elicitation docs/partial-early-repayment/08-chernovik-process-po-shagam.md
  - elicitation docs/partial-early-repayment/09-chernovik-pravila-i-dannye.md
  - elicitation docs/partial-early-repayment/10-chernovik-kanaly-i-uslugi.md
  - decisions-partial-early-repayment.md
  - requirements/glossary/glossary-partial-early-repayment-v4.md
depends_on: []
---

# Реестр бизнес-процессов TO-BE: частичное досрочное погашение кредита «Простой»

| ID | Процесс | Суть |
|---|---|---|
| BP-01 | Расчёт ЧДП | Клиент или его представитель видит новый плановый платёж, срок кредита и экономию на процентах. |
| BP-02 | Оформление ЧДП | От подачи заявки на ЧДП с выбранным вариантом до нового графика платежей. |
| BP-03 | Проверка комплаенса | По крупной заявке на ЧДП выносится решение: одобрена или отклонена. |
| BP-04 | Получение графика платежей | Клиент или его представитель получает действующий график платежей. |
| BP-05 | Информирование о статусе заявки на ЧДП | Клиент или его представитель узнаёт, что происходит с заявкой на ЧДП. |
| BP-06 | Консультация по условиям ЧДП | Клиенту или его представителю объясняют условия и порядок ЧДП. |
| BP-07 | Разбор сбойных заявок на ЧДП | По сбойной заявке пересчитывается график платежей, клиент получает уведомление о результате. |

## Вопросы и пробелы

| ID | Тип | Где | Вопрос | Статус |
|---|---|---|---|---|
| 1 | Расхождение названий | BP-05 (07-chernovik-processy-uchastniki.md) и «Информирование о статусе заявления на ЧДП» (глоссарий) | В глоссарии это два процесса, в черновике один: это один процесс? | Отвечен |
| 2 | Расхождение названий | BP-05 (07-chernovik-processy-uchastniki.md) и «Информирование о статусе заявления на ЧДП» (глоссарий) | Процесс один, в реестрах название из черновика: оставить его, а второй термин убрать из глоссария? | Отвечен |
