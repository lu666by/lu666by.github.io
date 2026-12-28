# whichmodel: check whether an LLM API really serves the model it claims

whichmodel audits an LLM API endpoint: it sends a few hundred short prompts and compares the answers, token counting, hidden billed tokens, cache behaviour and long-prompt handling against the real model, then gives a one-sentence verdict with the evidence. It runs locally; your key goes only to the endpoint being tested.

## What it does
- Detects a cheaper model served behind an expensive name
- Finds hidden prompt tokens added to every bill
- Checks whether prompt caching actually works and whether long prompts are truncated
- Knows 167 public models by their answers (July 2026), so no reference key is needed for those; reference files, official keys or local weights give firmer verdicts
- Speaks OpenAI-compatible, Anthropic and Responses API formats; reports in English or Chinese

## When to use it
Use it when you buy model access from a reseller or relay and want evidence, not trust: before paying, after a suspicious quality drop, or to check whether several model names on one endpoint are actually different models.

## Install and try
```bash
uvx whichmodel demo
uvx whichmodel audit --base-url https://relay.example/v1 --model claude-opus-4-8 --api-key-env RELAY_KEY --html report.html
```

Python 3.10-3.13, MIT license.
- Live demo: https://lu666by.github.io/whichmodel/
- GitHub: https://github.com/lu666by/whichmodel
- PyPI: https://pypi.org/project/whichmodel/

## whichmodel：查一个大模型 API 背后到底是不是它声称的模型

whichmodel 审计大模型 API 接口：发几百个短问题，把回答习惯、token 计数、隐藏计费、缓存行为和长提示词处理与真模型对比，给出一句话结论和证据。全部在本地运行，密钥只发给被测接口。

- 识别贵价名字背后实际跑的便宜模型
- 找出每次请求被多收的隐藏提示词 token
- 检查提示词缓存是否真生效、长提示词是否被截断
- 内置 167 个公开模型的回答特征（2026 年 7 月），这些模型无需对照密钥；也可用对照文件、官方密钥或本地权重加强结论
- 支持 OpenAI 兼容、Anthropic 和 Responses 三种接口格式；报告可出英文或中文

从转售商或中转站买模型时用它拿证据：付费前、质量可疑下降后，或核对同一接口上几个模型名是不是同一个模型。
