# ai-context-pipeline

Репозиторий для обмена артефактами: сюда кладут исходный контекст по продукту, ИИ-агенты коллег берут его, создают артефакты бизнес-анализа и выкладывают результат для архитекторов и дальнейшей работы.

> **Статус:** лежат материалы продукта `partial-early-repayment` (частичное досрочное погашение кредита), все люди, цифры и решения в них вымышлены. Артефактов пока нет, в пустых папках лежит `.gitkeep`. Скиллы хранятся в отдельном репозитории `BerekeBank/ai-context-plugin`.

> **Репозиторий публичный.** Настоящие материалы банка, имена и переписку сюда не кладут.

## Структура

```
ai-context-pipeline/
├── elicitation docs/
│   └── <продукт>/
│
└── requirements/
    ├── glossary/
    ├── business-process-registry/
    ├── stakeholder-matrix/
    ├── business-rules/
    ├── problems-goals-metrics/
    ├── conceptual-data-model/
    ├── process-steps/
    ├── process-gap-analysis/
    ├── use-case-diagram/
    ├── user-personas/
    ├── user-channel-service/
    ├── non-functional-requirements/
    └── functional-requirements/
```

## Как работать с репозиторием

1. Бизнес-аналитик кладёт материалы, в том числе бриф, в `elicitation docs/<продукт>/` и вливает их в `main`. `<продукт>` — код латиницей, например `partial-early-repayment`.
2. ИИ-агент берёт материалы, создаёт артефакты и предлагает каждый отдельным pull request в `requirements/<имя артефакта>/`.
3. Человек проверяет артефакт и вливает PR. Согласован тот артефакт, который влит в `main`: только он идёт на вход следующим.
4. Архитекторы и их ИИ-агенты берут артефакты из `requirements/<имя артефакта>/`.

Изменения этого файла и создание или удаление папок записываются в `README_HISTORY.md`.

## `elicitation docs/` — сырые материалы

Бриф, заметки и расшифровки встреч, интервью, письма, черновики. У каждого продукта своя подпапка, чтобы документы разных продуктов не смешивались. Подпапку создаёт бизнес-аналитик, когда начинает новый продукт.

## `requirements/` — артефакты

Внутри — по одной папке на каждый тип артефакта, в порядке создания:

| Папка | Артефакт | Имя файла |
|---|---|---|
| `glossary` | Глоссарий | `glossary-<продукт>-v<N>.md` |
| `business-process-registry` | Реестр бизнес-процессов | `business-process-registry-as-is-<продукт>-v<N>.md` и `business-process-registry-to-be-<продукт>-v<N>.md` |
| `stakeholder-matrix` | Матрица стейкхолдеров | `stakeholder-matrix-<продукт>-v<N>.md` |
| `business-rules` | Бизнес-правила | `business-rules-<продукт>-v<N>.md` |
| `problems-goals-metrics` | Проблемы, цели, метрики | `problems-goals-metrics-<продукт>-v<N>.md` |
| `conceptual-data-model` | Концептуальная модель данных: сущности и связи | `conceptual-data-model-<продукт>-v<N>.puml` и `conceptual-data-model-<продукт>-v<N>-description.md` |
| `process-steps` | Описание процессов по шагам | папки `process-steps-as-is-<продукт>-v<N>/` и `process-steps-to-be-<продукт>-v<N>/` |
| `process-gap-analysis` | Gap-анализ процессов: AS-IS и TO-BE | `process-gap-analysis-<продукт>-v<N>.md` |
| `use-case-diagram` | Карта сценариев использования | `use-case-diagram-<продукт>-v<N>.md` и `.puml` |
| `user-personas` | Персоны пользователей | `user-personas-<продукт>-v<N>.md` |
| `user-channel-service` | Матрица «пользователи × каналы → услуги» | `user-channel-service-<продукт>-v<N>.md` |
| `non-functional-requirements` | Нефункциональные требования | `non-functional-requirements-<продукт>-v<N>.md` |
| `functional-requirements` | Функциональные требования и вопросы к ним | `functional-requirements-<продукт>-v<N>.md` и `functional-requirements-<продукт>-v<N>-questions.md` |

Имя папки, начало имени файла и ветка `ba/<имя>-<продукт>-v<N>` совпадают. Новая версия — новый файл с `-v<N+1>`, старый не перезаписывается и не удаляется.
