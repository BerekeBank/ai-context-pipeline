# ai-context-pipeline

Репозиторий для обмена артефактами: сюда кладут исходный контекст по продукту, ИИ-агенты коллег берут его, генерируют 6 артефактов для проектирования архитектуры и выкладывают результат для дальнейшего использования.

> **Статус:** создана структура папок и добавлен тестовый бриф. Артефактов пока нет, в пустых папках лежит `.gitkeep`. Скиллы, которые создают артефакты, хранятся в отдельном репозитории `BerekeBank/ai-context-plugin`.

## Структура

```
ai-context-pipeline/
├── Product vision/
│   └── brief-debit-card-limit.md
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

## Как работать с репозиторием

1. Бизнес-аналитик кладёт исходный контекст по доработке в `Product vision/`.
2. ИИ-агент берёт контекст, создаёт артефакты и кладёт их в `requirements/raw/<тип артефакта>/`.
3. Человек проверяет артефакт. После апрува он переносится в `requirements/approved/<тип артефакта>/`.
4. Архитекторы и их ИИ-агенты берут артефакты только из `requirements/approved/`.

Изменения этого файла и создание или удаление папок записываются в `README_HISTORY.md`.

## `Product vision/` — исходный контекст продукта

Материалы, которые бизнес-аналитик собирает по доработке и передаёт на вход ИИ-агентам.

| Файл | Что внутри |
|---|---|
| `brief-debit-card-limit.md` | Тестовый бриф: лимит в 4 дебетовые карты на клиента и карта для супруга. Все люди, цифры и решения вымышлены |

## `requirements/` — артефакты

| Папка | Что хранится |
|---|---|
| `raw` | Сырые артефакты: результат ИИ-агентов до апрува |
| `approved` | Артефакты, которые человек апрувнул |

Внутри обеих папок — по одной папке на каждый тип артефакта:

| Папка | Артефакт |
|---|---|
| `documenting-problems-goals-metrics` | Проблемы, цели, гипотезы и метрики |
| `process-gap-analysis` | Gap-анализ процессов: As Is / To Be |
| `mapping-user-channel-services` | Матрица «пользователи × каналы → услуги» |
| `conceptual-data-model` | Концептуальная модель данных: сущности и связи |
| `functional-requirements` | Верхнеуровневые функциональные требования |
| `non-functional-requirements` | Нефункциональные требования: отклик, доступность |
