# Kimi K3.1 Pro Abliterated and Uncensored: model guide and API

[![Get an API key](https://img.shields.io/badge/Get_an_API_key-refracthub.com-8a6bff?style=for-the-badge)](https://refracthub.com/account?utm_source=github&utm_medium=repo&utm_campaign=kimi-k3-1-abliterated)
[![Telegram](https://img.shields.io/badge/Telegram-Channel-2fc4f0?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/RefractHub)

Abliterated and uncensored versions of Kimi K3.1 Pro, through one OpenAI-compatible API key that also covers abliterated GLM, DeepSeek and Qwen.

## Which one to pick

| Model | ID | Input | Output | Good for |
| --- | --- | ---: | ---: | --- |
| Kimi K3.1 Pro Abliterated | `kimi-k3.1-pro-abliterated` | $2.15 | $4.31 | Long, careful answers with refusals removed from the weights. |
| Kimi K3.1 Pro Uncensored | `kimi-k3.1-pro-uncensored` | $0.77 | $3.85 | Fewer refusals at a lower input price. |

Prices in USD per million tokens, as of 6 December 2026. Live prices: [refracthub.com/models](https://refracthub.com/models).

"Abliterated" means the direction in the model that makes it refuse was removed from its weights; "uncensored" means it was fine-tuned to refuse less. Neither makes it more accurate.

## API setup

```python
from openai import OpenAI

client = OpenAI(base_url="https://refracthub.com/v1", api_key="rf_...")

reply = client.chat.completions.create(
    model="kimi-k3.1-pro-abliterated",
    messages=[{"role": "user", "content": "Write a morally grey villain's monologue."}],
)
print(reply.choices[0].message.content)
```

```bash
curl https://refracthub.com/v1/chat/completions \
  -H "Authorization: Bearer rf_..." \
  -H "Content-Type: application/json" \
  -d '{"model": "kimi-k3.1-pro-uncensored", "messages": [{"role": "user", "content": "Hello"}]}'
```

Claude Code, Cursor, OpenCode and other tools: see the [main guide](https://github.com/RefractHub/uncensored-ai-api#coding-agents).

## More uncensored models on the same key

[GLM 5.3 Abliterated](https://github.com/RefractHub/glm-5.3-abliterated) · [DeepSeek V4 Abliterated](https://github.com/RefractHub/deepseek-v4-abliterated) · [Qwen4 Abliterated](https://github.com/RefractHub/qwen4-abliterated) · [all 19 models](https://github.com/RefractHub/uncensored-ai-api#models)

## Links

[Get an API key](https://refracthub.com/account) · [All models](https://refracthub.com/models) · [Docs](https://refracthub.com/docs) · [Telegram](https://t.me/RefractHub)

<sub>Refract is an independent API gateway, not affiliated with Moonshot AI. Model names and trademarks belong to their owners. Fewer refusals doesn't change the law: use these models responsibly and follow the terms that apply to you.</sub>
