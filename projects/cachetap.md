# cachetap: find the line that broke your prompt cache and what it cost

cachetap is a local proxy for the Claude API, the OpenAI API and OpenAI-compatible servers. It records your requests, shows the exact line that broke the prompt cache (a timestamp, a reordered tool list, an expired entry), prices the miss, and replays edited versions to find the cheapest fix. Your code stays unchanged and nothing is sent anywhere but the original destination.

## What it does
- Side-by-side diff of old and new prompt text at the exact character where the cache stopped
- Prices each miss and the amount lost to its cause
- cachetap plan replays fixes (remove the clock, stabilise tool order, move breakpoints, longer TTL) and picks the cheapest
- Validates its replay against your real bill before asking you to trust the savings

## When to use it
Use it when an agent bill is higher than expected and the usage numbers say cache reads are low but not why: Claude Code, Codex, or any agent loop with long repeated prompts.

## Install and try
```bash
uvx cachetap demo
uvx cachetap run -- claude
```

Python 3.10-3.13, MIT license.
- Live demo: https://lu666by.github.io/cachetap/
- GitHub: https://github.com/lu666by/cachetap
- PyPI: https://pypi.org/project/cachetap/

## cachetap：找出弄坏提示词缓存的那一行，以及它多花了多少钱

cachetap 是本地代理，支持 Claude API、OpenAI API 和 OpenAI 兼容服务。它记录请求，指出弄坏提示词缓存的确切一行（时间戳、工具顺序变化、缓存过期），算出这次未命中的代价，并回放修改后的版本找最省的改法。代码不用改，请求只发往原本的目的地。

- 在缓存断开的确切字符处并排对比新旧提示词
- 给每次未命中定价，并算出该原因造成的损失
- cachetap plan 回放各种改法（去掉时钟、固定工具顺序、移动断点、延长有效期）并选最省的
- 先用真实账单验证回放准确性，再谈能省多少

当 Agent 账单比预期高、用量只显示缓存命中低却不说原因时用它：Claude Code、Codex 或任何长提示词反复发送的 Agent 循环。
