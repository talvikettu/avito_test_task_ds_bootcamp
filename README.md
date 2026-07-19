# Lead Prioritization Challenge

Проект по приоритизации лидов с использованием CatBoost.

Реализовано:
- исследовательский анализ данных (EDA);
- генерация признаков на основе истории событий;
- обучение модели CatBoost;
- подбор гиперпараметров с помощью Optuna;
- отбор наиболее значимых признаков;
- формирование файла `submission.csv`.

Структура проекта:

├── data/
│   ├── train.csv
│   ├── test.csv
│   └── events.csv
├── requirements.txt
├── lead_prioritization_challenge.ipynb
└── README.md

Все отсутсвующие необходимые зависимости устанавливаются при помощи requirements.txt
