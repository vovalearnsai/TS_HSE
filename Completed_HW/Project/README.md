# Сезонность в прогнозах спроса

Учебный эксперимент сравнивает CatBoost с простыми прогнозами и проверяет, что дают сезонные лаги, календарные признаки и признаки Фурье. Параметры эксперимента и отбор рядов задаются в `config.py`.

## Запуск

Нужен Python 3.10 или новее (проверено на Python 3.11).

1. Скачай `train.csv` со страницы [Kaggle Store Item Demand Forecasting](https://www.kaggle.com/c/demand-forecasting-kernels-only) и положи его рядом с `run_experiment.py`. Датасет в репозиторий не входит.
2. В окружении Python из папки `Completed_HW/Project` запусти:

   ```sh
   pip install -r requirements.txt
   python run_experiment.py
   ```

Скрипт запишет агрегированные метрики, метрики по рядам и оценку сезонности в CSV в папке `results/`. Готовые результаты и ноутбуки в эту версию не входят.
