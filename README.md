# ai-context-pipeline

Репозиторий плагина, который превращает контекст от Product Engineer / Product Builder в 6 артефактов для проектирования архитектуры.

> **Статус:** создана только структура папок. Скиллов и требований пока нет, в каждой конечной папке лежит пустой `.gitkeep`.

## Структура

```
ai-context-pipeline/
├── plugin/
│   └── skills/
│       ├── orchestrator/
│       ├── documenting-problems-goals-metrics/
│       ├── process-gap-analysis/
│       ├── mapping-user-channel-services/
│       ├── conceptual-data-model/
│       ├── functional-requirements/
│       └── non-functional-requirements/
│
└── requirements/
    ├── raw/
    │   ├── documenting-problems-goals-metrics/
    │   ├── process-gap-analysis/
    │   ├── mapping-user-channel-services/
    │   ├── conceptual-data-model/
    │   ├── functional-requirements/
    │   └── non-functional-requirements/
    │
    └── approved/
        ├── documenting-problems-goals-metrics/
        ├── process-gap-analysis/
        ├── mapping-user-channel-services/
        ├── conceptual-data-model/
        ├── functional-requirements/
        └── non-functional-requirements/
```

## `plugin/skills/` — скиллы плагина

Одна папка на скилл: оркестратор и 6 скиллов, каждый из которых отвечает за свой артефакт.

| Папка | Назначение |
|---|---|
| `orchestrator` | Запускает скиллы, передаёт данные между ними, размещает результаты в git и запрашивает апрув |
| `documenting-problems-goals-metrics` | Проблемы, цели, гипотезы и метрики |
| `process-gap-analysis` | Gap-анализ процессов: As Is / To Be |
| `mapping-user-channel-services` | Матрица «пользователи × каналы → услуги» |
| `conceptual-data-model` | Концептуальная модель данных: сущности и связи |
| `functional-requirements` | Верхнеуровневые функциональные требования |
| `non-functional-requirements` | Нефункциональные требования: отклик, доступность |

## `requirements/` — требования

| Папка | Что хранится |
|---|---|
| `raw` | Сырые требования: результаты скиллов до апрува |
| `approved` | Требования, которые пользователь апрувнул |

Внутри обеих папок — по одной папке на каждый из 6 скиллов, с тем же именем. У `orchestrator` такой папки нет: своего артефакта он не создаёт.
