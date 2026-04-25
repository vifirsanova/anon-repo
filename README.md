# RAG система

## Описание

Система для построения генеративных ответов на основе поиска по пользовательским документам.

## Установка и запуск

### Требования

- Python 3.10+
- API ключи Yandex GPT, OpenRouter API

### Установка

```bash
git clone [URL_РЕПОЗИТОРИЯ]
cd [ПАПКА_ПРОЕКТА]
pip install -r requirements.txt
```

### Настройка

Скопируйте `.env.example` в `.env` и заполните переменные:

```
OPENAI_API_KEY=[ВАШ_КЛЮЧ]
[ДРУГИЕ_ПЕРЕМЕННЫЕ]
```

### Запуск в Colab

Откройте `run_experiment.ipynb` и последовательно выполните ячейки.

## Использование

Базовый пример:

```python
from rag_pipeline import RAGPipeline

pipeline = RAGPipeline.from_config("config.yaml")
answer = pipeline.query("[ВАШ_ЗАПРОС]")
```

Сравнение агентов:

```python
from agents import VanillaRAG, HyDEAgent
from evaluation import compare_agents

agents = {
    "vanilla": VanillaRAG(),
    "hyde": HyDEAgent()
}
results = compare_agents(agents, test_dataset)
```

## Данные

| Папка | Содержимое |
|-------|------------|
| data/raw_documents/ | Исходные документы (PDF, TXT, DOCX) |
| data/dataset/test_set.json | Тестовые вопросы и эталонные ответы |
| data/vector_store/ | Персистентное хранилище эмбеддингов |
| docs/examples_good.md | Примеры корректных ответов |
| docs/examples_bad.md | Примеры ошибок для анализа |

## Оценка качества

Метрики (RAGAS):

- faithfulness — отсутствие галлюцинаций
- answer_relevancy — релевантность ответа вопросу
- context_recall — полнота найденного контекста
- context_precision — точность найденного контекста

Запуск оценки:

```python
from evaluation import full_evaluation_pipeline

report = full_evaluation_pipeline(
    agents=all_agents,
    test_dataset=test_dataset
)
# Результат сохраняется в docs/evaluation_report.md
```

## Гардрейлы

Типы проверок (настраиваются в config.yaml):

- input_filter — фильтрация входящих запросов
- output_filter — фильтрация исходящих ответов
- pii_masking — маскировка персональных данных
- context_relevance — проверка релевантности контекста

## Структура репозитория

```
rag-project/
│
├── .env
├── .gitignore
├── README.md
├── requirements.txt
│
├── run_exeriment.ipynb
├── parsing.js
├── dataset_processing.py
├── retriever.py
├── generator.py
├── guardrails.py
├── rag_pipeline.py
├── agents.py
├── evaluation.py
├── run_experiments.py
│
├── config.yaml
├── utils.py
│
├── docs/
│   ├── examples_good.md
│   ├── examples_bad.md
│   └── evaluation_report.md
│
└── data/
    ├── raw_documents/
    ├── chunks/
    ├── vector_store/
    ├── dataset/
    │   ├── train_set.json
    │   ├── test_set.json
    │   └── golden_contexts.json
    └── evaluation_results/
```

## Лицензия

[ТИП_ЛИЦЕНЗИИ]

## Контакты

[АВТОР_ИЛИ_КОМАНДА] — [EMAIL_ДЛЯ_СВЯЗИ]
