# omen_ai

LLM для бота Minecraft-сервера **2k2f**. Дообучение Qwen2.5 (0.5B / 1.5B) под стиль сервера.

## Релизы моделей

Каждая версия публикуется как GitHub Release `vX.Y` с двумя ассетами:

- `omenX.Y-<size>.bin` — веса модели (полный GGUF q8_0; для старых 0.2–0.4 — LoRA-адаптер);
- `omenX.Y-Modelfile.zip` — Modelfile для сборки в Ollama.

Список версий: https://github.com/stalker99699/omen_ai/releases

```bash
# скачать последнюю версию (пример)
gh release download v1.0 -R stalker99699/omen_ai --pattern '*'
unzip omen1.0-Modelfile.zip
ollama create omen1.0:1.5b -f Modelfile
```

## Датасет и системный промпт

- `dataset/omen_dataset.json` — обучающий датасет (JSONL);
- `dataset/system_prompt.txt` — системный промпт.

Обновляются автоматически при старте обучения.

## Базовые модели

Мелкие файлы (config, tokenizer, chat template) лежат в репозитории:
`base-model/0.5b/` и `base-model/1.5b/`.

Веса баз (GGUF q8_0) — в отдельном релизе `base-models`:

```bash
gh release download base-models -R stalker99699/omen_ai --dir base-model
```

## Обучение

```bash
./run.sh              # версия инкрементируется автоматически (+0.1)
./run.sh 1.1          # явная версия
./run.sh 1.1 3        # явная версия и число эпох
./run.sh --epochs 3   # только эпохи (версия +0.1)
```

Требования: `ollama`, `python3` (torch, transformers, peft, accelerate, safetensors),
`llama.cpp` в `~/llama.cpp`, >= 12 ГБ RAM, >= 14 ГБ диска.

Пайплайн: `run.sh` → `train.sh` → `train.py` (LoRA) → merge в GGUF → `ollama create` → автотест.
В начале обучения `train.sh` публикует датасет/промпт, в конце — релиз версии
(`gh_publish.sh`; при недоступности GitHub обучение продолжается).

## Скрипты

| файл | назначение |
| --- | --- |
| `run.sh` | проверка ресурсов, инкремент версии, фоновый запуск |
| `train.sh` | подготовка базы, обучение, merge, публикация релиза, автотест |
| `train.py` | LoRA-обучение (CPU) |
| `build.sh` | пересборка версии в Ollama из сохранённого GGUF |
| `gh_publish.sh` | публикация датасета и релизов в GitHub |
| `cleanup.sh` | удаление старых сборок из Ollama |
