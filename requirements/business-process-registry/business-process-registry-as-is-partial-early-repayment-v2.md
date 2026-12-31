---
artifact: business-process-registry-as-is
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

# Реестр бизнес-процессов AS-IS: частичное досрочное погашение кредита «Простой»

| ID | Процесс | Суть |
|---|---|---|
| BP-02 | Оформление ЧДП | От подачи заявления на ЧДП до нового графика платежей с уменьшенным плановым платежом. |
| BP-03 | Проверка комплаенса | По заявлению на ЧДП с крупной суммой выносится решение, можно ли его принять. |
| BP-04 | Получение графика платежей | Клиент получает действующий график платежей. |
| BP-05 | Информирование о статусе заявки на ЧДП | Клиент узнаёт, что происходит с его заявлением на ЧДП. |
| BP-06 | Консультация по условиям ЧДП | Клиенту объясняют условия и порядок ЧДП. |
| BP-08 | Ручная обработка заявлений на ЧДП | Заявление на ЧДП проверяется, деньги списываются, график платежей пересчитывается. |

## Вопросы и пробелы

| ID | Тип | Где | Вопрос | Статус |
|---|---|---|---|---|
| 1 | Расхождение названий | BP-05, прежний ID BP-09 (глоссарий) и «Информирование о статусе заявки на ЧДП» (07-chernovik-processy-uchastniki.md) | В глоссарии это два процесса, в черновике один: это один процесс? | Отвечен |
| 2 | Расхождение названий | BP-05 (07-chernovik-processy-uchastniki.md) и «Информирование о статусе заявления на ЧДП» (глоссарий) | Процесс один, в реестрах название из черновика: оставить его, а второй термин убрать из глоссария? | Отвечен |
