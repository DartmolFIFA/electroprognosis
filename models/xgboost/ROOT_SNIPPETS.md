# Вставки для корневых README.md и RESULTS.md (метод XGBoost)

Все числа взяты из `models/xgboost/results/metrics.csv` и `metrics_summary.csv` и совпадают с ними.

## Для RESULTS.md. Строки сводной таблицы «метод × участник × метрики»
| Метод | Участник | Период оценки | MAE, МВт·ч | RMSE, МВт·ч | MAPE, % | R² | Top-1, % | Top-3, % | Top-5, % | MAPE пиковых часов, % | Ссылка на результаты |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| XGBoost локальная, без плана (retrain каждые сутки) | Боже | 2025, год (среднее по 5 областям) | 45.28 | 59.38 | 2.12 | 0.958 | 27.8 (18.1–37.8) | 60.5 (45.2–69.0) | 76.5 (63.0–86.0) | 2.33 | [`metrics.csv`](models/xgboost/results/metrics.csv) |
| XGBoost локальная, с планом (retrain каждые сутки) | Боже | 2025, год (среднее по 5 областям) | 31.67 | 40.27 | 1.71 | 0.974 | 26.5 (16.2–37.8) | 59.9 (45.2–73.7) | 75.1 (61.6–83.6) | 1.90 | [`metrics.csv`](models/xgboost/results/metrics.csv) |
| XGBoost + соседи, с планом (retrain раз в 7 суток) | Боже | 2025, год (среднее по 5 областям) | 31.48 | 40.00 | 1.69 | 0.975 | 26.9 (16.2–35.9) | 60.1 (44.9–71.2) | 75.3 (62.7–82.5) | 1.89 | [`metrics.csv`](models/xgboost/results/metrics.csv) |
| XGBoost общая, с планом (retrain раз в 7 суток) | Боже | 2025, год (среднее по 5 областям) | 31.93 | 40.65 | 1.71 | 0.974 | 26.5 (15.9–39.5) | 59.6 (44.1–71.8) | 75.8 (60.8–83.3) | 1.90 | [`metrics.csv`](models/xgboost/results/metrics.csv) |
| План диспетчера (опорная линия) | Боже | 2025, год (среднее по 5 областям) | 31.83 | 40.48 | 1.76 | 0.973 | 26.0 (14.2–38.4) | 57.6 (43.0–72.3) | 74.7 (61.1–83.3) | 1.87 | [`metrics.csv`](models/xgboost/results/metrics.csv) |

В скобках у Top-N диапазон по пяти областям (min–max).

## Для RESULTS.md. Задача 1: соответствие единому протоколу
| Метод | Использует lib/split.py, preprocessing.py, metrics.py | Соответствие единому протоколу | Комментарий |
| --- | --- | --- | --- |
| XGBoost (`xgboost_forecast.ipynb`, `run_strict_all.py`) | да | да | 365 суточных прогнозов, переобучение каждые сутки, 5 областей |
| XGBoost, пространственное сравнение (`xgboost_spatial.ipynb`) | да | частично | те же split, предобработка и метрики; переобучение раз в 7 суток (`STEP_DAYS = 7`), строгий режим: `STEP_DAYS = 1`. Для локальной модели оба режима дают практически одинаковый результат: MAPE 2.115 % (каждые сутки) и 2.120 % (раз в 7 суток) |

## Для RESULTS.md. Задача 2: локально и пространственно (XGBoost, среднее по 5 областям)
| Метод | Режим | Локально: MAPE, % / Top-3, % | + соседи: MAPE, % / Top-3, % | Общая: MAPE, % / Top-3, % |
| --- | --- | --- | --- | --- |
| XGBoost | без плана | 2.120 / 59.4 | 2.112 / 59.2 | 2.128 / 55.5 |
| XGBoost | с планом | 1.707 / 60.1 | 1.689 / 60.1 | 1.707 / 59.6 |

Вывод для RESULTS.md: пространственная связь почти ничего не даёт. «+ соседи» с планом снижает MAPE на 0.018 п.п. (95 % ДИ -0.025 … -0.007), значимо, но практически ничтожно; «общая» модель без плана ухудшает Top-3 на 3.9 п.п. и Top-5 на 3.2 п.п. (значимо). Источник: [`spatial_diff_vs_local.csv`](models/xgboost/results/spatial_diff_vs_local.csv).

## Для README.md. Команда и роли
`Боже Игорь — XGBoost — models/xgboost/`

## Для README.md. Результаты между контрольными точками (заполнить дату)
```
## Контрольная точка <ДАТА>
- XGBoost, retrain каждые сутки на 2025 (5 областей, среднее): MAE 45.28 (без плана) / 31.67 (с планом), MAPE 2.12% / 1.71%; Top-1 16.2–37.8%, Top-3 45.2–73.7%, Top-5 61.6–83.6% (с планом, диапазон по областям) -> models/xgboost/results/metrics.csv
- Пространственный аспект (локально против «+ соседи» и «общая»): эффект ничтожен, см. models/xgboost/report.docx
- План диспетчера (опорная линия): MAE 31.83, MAPE 1.76% -> models/xgboost/results/dispatcher_plan_values.csv
```

## Для README.md. Таблица «результат → ссылка»
| Результат | Метод | Файл | Ссылка |
| --- | --- | --- | --- |
| MAE/RMSE/MAPE/R², Top-1/3/5, MAPE пиков 2025 | XGBoost | `models/xgboost/results/metrics.csv` | [`metrics.csv`](models/xgboost/results/metrics.csv) |
| Среднее по областям | XGBoost | `models/xgboost/results/metrics_summary.csv` | [`metrics_summary.csv`](models/xgboost/results/metrics_summary.csv) |
| Локально против пространственного | XGBoost | `models/xgboost/results/spatial_diff_vs_local.csv` | [`spatial_diff_vs_local.csv`](models/xgboost/results/spatial_diff_vs_local.csv) |
| Сравнение с планом диспетчера | XGBoost | `models/xgboost/results/spatial_diff_vs_dispatcher.csv` | [`spatial_diff_vs_dispatcher.csv`](models/xgboost/results/spatial_diff_vs_dispatcher.csv) |
| Плановые значения диспетчера | опорная линия | `models/xgboost/results/dispatcher_plan_values.csv` | [`dispatcher_plan_values.csv`](models/xgboost/results/dispatcher_plan_values.csv) |
| Отчёт | XGBoost | `models/xgboost/report.docx` | [`report.docx`](models/xgboost/report.docx) |

## Для README.md. Как воспроизвести (XGBoost)
```
pip install -r models/xgboost/requirements.txt
cd models/xgboost && python run_strict_all.py && python make_metrics.py
```
Для корневого `requirements.txt` нужны строки из `models/xgboost/requirements.txt` (в первую очередь `xgboost==3.4.1`).

## Замечание
Старый `models/xgboost/xgboost.ipynb` не использует общие модули `lib/` и по требованиям считается нарушением протокола: его лучше удалить или перенести в архивную папку.
