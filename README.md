# analytics_zachet

Выполнил: Щепкин Александр Игоревич (М8О-203СВ-25)

## Поиск аномалий в телеметрии насоса

- [Ноутбук](anomaly_detection.ipynb) содержит анализ восьми датчиков, промпты этапов, графики и выводы
- Исходные данные находятся в `data/anomaly-free/`, `data/valve1/`, `data/valve2/` и `data/other/`
- [Описание опытов](data/README.md) и [задание](PROMPT.md)

## Запуск

- Запуск из корня проекта в PowerShell
- Проверено на Python 3.13.13 с ядром `analytics-zachet`

```powershell
python -m venv .venv
$env:IPYTHONDIR = Join-Path $PWD '.venv/ipython'
$env:JUPYTER_DATA_DIR = Join-Path $PWD '.venv/share/jupyter'
$env:JUPYTER_CONFIG_DIR = Join-Path $PWD '.venv/jupyter-config'
$env:JUPYTER_RUNTIME_DIR = Join-Path $PWD '.venv/jupyter-runtime'
$env:MPLCONFIGDIR = Join-Path $PWD '.venv/matplotlib'
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m ipykernel install --prefix .venv --name analytics-zachet --display-name 'Python (analytics_zachet)'
.\.venv\Scripts\python.exe -m jupyter nbconvert --to notebook --execute --inplace --ExecutePreprocessor.timeout=600 anomaly_detection.ipynb
```

- Для повторного запуска в готовой `.venv` нужны настройки путей и команда `nbconvert`
- Расчётные таблицы сохраняются в `results/`

## Протокол

- В 35 CSV всего 46 806 строк
- Из штатной записи удалили 572 измерения, совпавшие по времени и восьми датчикам с опытом `other/5.csv`
- Оставшиеся 8 833 строки разделили хронологически на обучение с 5 299 строками, калибровку с 1 767 и штатный контроль с 1 767
- Для итоговой проверки взяли все 34 размеченных опыта и повторили точечную оценку с маской конфликтующих меток
- Global MAD измеряет отклонение от постоянного штатного уровня
- Local MAD сравнивает текущий отсчёт с медианой строго предыдущих 30 секунд
- Isolation Forest оценивает окна по медиане, IQR, диапазону и скорости изменения восьми каналов
- Оконным моделям нужно покрытие от 80%, история сбрасывается при смене опыта или роли и при шаге больше 5 секунд
- Флаг требует строгого превышения 99-го перцентиля пригодных скоров калибровки, дополнительно проверены квантили 0,975 и 0,995
- Проверки охватывают границы окон, сброс, неизменность скоров при изменении будущего и сопоставление тревог с эпизодами

## Результаты

### Точечные метрики

- Общая выборка для сравнения включает 35 839 пригодных отсчётов, из них 12 702 с меткой аномалии

| Метод | AP | Precision | Recall | F1 |
|---|---:|---:|---:|---:|
| Global MAD | 0,495 | 0,376 | 0,969 | 0,542 |
| Local MAD | 0,368 | 0,720 | 0,009 | 0,018 |
| Isolation Forest | 0,390 | 0,361 | 0,989 | 0,529 |

### Событийные метрики

- События оценили на всём наблюдаемом горизонте, включая разогрев
- Пропуск секунды разделяет тревоги, задержку считаем до первого фактического флага сопоставленной тревоги внутри эпизода

| Метод | Обнаружено из 39 | Event precision | Медиана задержки, с | Ложных тревог в час на норме |
|---|---:|---:|---:|---:|
| Global MAD | 39 | 2,0% | 69 | 34,2 |
| Local MAD | 16 | 28,6% | 69 | 6,5 |
| Isolation Forest | 37 | 1,9% | 91 | 95,5 |

## Выводы

- Global MAD получил наибольший AP, но пометил все общие пригодные клапанные точки с нулевой меткой
- Медиана расхода в клапанных опытах на точках с меткой 0 равна 32, во всей штатной записи она равна 125,68
- Local MAD давал меньше всего ложных тревог на штатном контроле и пропустил 23 из 39 эпизодов
- На калибровке Local MAD 51 скор совпал с порогом и только 3 его превысили
- Isolation Forest сопоставил 37 эпизодов, но давал больше всего ложных тревог на штатном контроле
- Для устойчивого обнаружения длительных отклонений нужна норма из сравнимых рабочих режимов
- Проверка относится к одному стенду, одной штатной записи и частично зависимым опытам

## Артефакты

- Скоры, флаги, метки и причины отсутствия скора [scores.csv](results/scores.csv)
- Точечные метрики, чувствительность к порогу и покрытие [metrics.csv](results/metrics.csv), [quantile_sensitivity.csv](results/quantile_sensitivity.csv), [coverage.csv](results/coverage.csv)
- Интервалы, сопоставления, задержки и маркеры [events.csv](results/events.csv), [event_metrics.csv](results/event_metrics.csv), [truth_intervals.csv](results/truth_intervals.csv), [changepoints.csv](results/changepoints.csv)
- Аудит, разбиение, конфликты и параметры [run_audit.csv](results/run_audit.csv), [split_audit.csv](results/split_audit.csv), [overlaps.csv](results/overlaps.csv), [config.json](results/config.json)
