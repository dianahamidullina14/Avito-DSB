# Решение: ранжирование объявлений (NDCG@10)

Репозиторий содержит воспроизводимый код решения: обучение ансамбля LightGBM,
формирование `submission.csv` с прогнозами и упаковку top-10 в формат отправки.

## Структура

```text
.
├── notebooks/
│   └── best_res.ipynb          # полный пайплайн обучения и предсказания
├── scripts/
│   └── pack_submission.py      # упаковщик top-10 из CSV в файл отправки
├── data/
│   └── README.md               # куда положить train/test
├── outputs/                    # создаётся при запуске (не хранится в Git)
├── requirements.txt
├── requirements-embeddings.txt
└── README.md
```

## Подготовка данных

Скачайте предоставленные организаторами файлы и положите их в `data/`:

- `data/train.csv.gz`
- `data/test.csv.gz`

Данные намеренно не включены в репозиторий: исходные CSV занимают сотни мегабайт.
`sample_submission.csv` отдельно не требуется — порядок пар берётся непосредственно из `test.csv.gz`.

## Запуск

Рекомендуется Python 3.10 или 3.11.

```bash
python -m venv .venv
# Windows:
.venv\\Scripts\\activate
# macOS/Linux:
source .venv/bin/activate

python -m pip install --upgrade pip
pip install -r requirements.txt
pip install -r requirements-embeddings.txt
jupyter notebook
```

Откройте `notebooks/best_res.ipynb` и выполните ячейки сверху вниз.

- `USE_EMB=True` использует `cointegrated/rubert-tiny2` через `sentence-transformers`.
  При первом запуске модель скачивается из Hugging Face; для этого нужен интернет.
  GPU ускоряет вычисления, но в коде предусмотрен CPU.
- Если нет возможности установить PyTorch/скачать модель, можно поставить
  `USE_EMB=False` в первой кодовой ячейке. Тогда будут использованы TF-IDF/LSA
  признаки без нейросетевых эмбеддингов; это уже другой вариант модели.
- `DEBUG=False` необходимо оставить для полного тестового набора и финального файла.
  `DEBUG=True` предназначен только для быстрой проверки пайплайна.

После выполнения ноутбука появятся:

- `outputs/submission.csv` — score для каждой пары `search_id, item_id`;
- `outputs/submission-top10.txt` — компактный файл для шага отправки решения.

## Проверка упаковки отдельно

Если `submission.csv` уже сформирован:

```bash
python scripts/pack_submission.py outputs/submission.csv \
  --candidates data/test.csv.gz \
  --output outputs/submission-top10.txt
```

Упаковщик проверяет совпадение всех пар `search_id, item_id`, отсутствие дублей,
конечность score и формирует top-10 в исходном порядке кандидатов.

## Что отправлять организаторам

В поле «Ссылка на код с решением» вставьте публичную ссылку на этот GitHub-репозиторий
(или ссылку на ZIP-архив). Сам `submission-top10.txt` / файл прогнозов отправляется
отдельно на предыдущем шаге «Отправка решения» и не заменяется ссылкой на код.

Перед отправкой проверьте, что репозиторий открыт для просмотра (Public), а в нём
есть ноутбук, скрипт упаковки и эта инструкция.
