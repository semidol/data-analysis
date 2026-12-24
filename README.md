# data-analysis

## Установка

```bash
uv venv --python 3.12 .venv
uv pip install --python .venv/bin/python -r requirements.txt
```

## Запуск

```bash
.venv/bin/jupyter lab --no-browser --ip=0.0.0.0 --port=8888
```

Открой в браузере ссылку с токеном из вывода (например, `http://localhost:8888/lab?token=...`).

## Colab

Ноутбуки `.ipynb` открываются в Colab как есть; стандартные пакеты там уже установлены.
