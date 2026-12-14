# ai-context-pipeline

Репозиторий плагина, который превращает контекст от Product Engineer / Product Builder в 6 артефактов для проектирования архитектуры.

> **Статус:** создана структура папок и добавлен тестовый бриф. Загружены архивы двух скиллов: `documenting-problems-goals-metrics` и `mapping-user-channel-services`. Остальных скиллов и требований пока нет, в пустых папках лежит `.gitkeep`.

## Структура

```
ai-context-pipeline/
├── Product vision/
│   └── brief-debit-card-limit.md
│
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

## `Product vision/` — исходный контекст продукта

Материалы, которые бизнес-аналитик собирает по доработке и передаёт на вход плагину.

| Файл | Что внутри |
|---|---|
| `brief-debit-card-limit.md` | Тестовый бриф: лимит в 4 дебетовые карты на клиента и карта для супруга. Все люди, цифры и решения вымышлены |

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
