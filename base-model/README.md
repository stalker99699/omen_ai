# Базовые модели

Здесь лежат только небольшие файлы (config, tokenizer, chat template) для баз:
- `0.5b/` — omen-base 0.5B (Qwen2.5-0.5B-Instruct + спецтокены, без CJK);
- `1.5b/` — omen-base 1.5B (Qwen2.5-1.5B-Instruct + спецтокены, без CJK).

Веса баз в формате GGUF q8_0 приложены к релизу [`base-models-v3`](https://github.com/stalker99699/omen_ai/releases#release-base-models-v3):
- [`omen-base-0.5b-q8_0.gguf`](https://github.com/stalker99699/omen_ai/releases/download/base-models-v3/omen-base-0.5b-q8_0.gguf)
- [`omen-base-1.5b-q8_0.gguf`](https://github.com/stalker99699/omen_ai/releases/download/base-models-v3/omen-base-1.5b-q8_0.gguf)

Скачать в эту папку:

```bash
gh release download base-models-v3 -R stalker99699/omen_ai --dir base-model
```
