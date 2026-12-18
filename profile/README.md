# Kelyk · 刻灵

Kelyk builds AI infrastructure and lightweight tools for engineers working with multiple models.

- **AI API Gateway** provides a unified, OpenAI-compatible interface for accessing multiple models through `api.kelyk.com`.
- **Signal** publishes hands-on evaluations of frontier models and technical briefings on model selection, routing, and trade-offs.
- **Developer Utilities** focuses on lightweight tools for building and testing AI workflows.

## Python Quickstart (Early Access / Preview)

Install the `openai` Python package. Set `KELYK_API_KEY` and `KELYK_MODEL` to the API key and model ID available to your preview account.

```python
import os
from openai import OpenAI

client = OpenAI(api_key=os.environ["KELYK_API_KEY"], base_url="https://api.kelyk.com/v1")
messages = [{"role": "user", "content": "Hello from Python!"}]
response = client.chat.completions.create(model=os.environ["KELYK_MODEL"], messages=messages)
print(response.choices[0].message.content)
```

## Planned Repositories

- `kelyk/ai-benchmarks` — reproducible model evaluation scripts and methodologies.
- `kelyk/gateway-examples` — examples of using the gateway from common SDKs.
- `kelyk/awesome-ai-signal` — curated references on model evaluation, routing, and AI infrastructure.

## 关于刻灵（Kelyk）

刻灵面向 AI 工程师与开发者，建设统一的多模型 API 网关，发布前沿模型实测和技术情报，并开发用于构建和测试 AI 工作流的轻量工具。

[Website](https://kelyk.com) · [Frontier Signal](https://kelyk.com/signal/) · [Signal No. 01](https://kelyk.com/signal/01) · [YouTube (@kelykhq)](https://www.youtube.com/@kelykhq) · [Contact](mailto:hi@kelyk.com)

[Privacy](https://kelyk.com/privacy) | [Terms](https://kelyk.com/terms)
