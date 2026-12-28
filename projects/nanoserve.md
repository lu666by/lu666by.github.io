# nanoserve: a small readable LLM inference engine that shows every scheduling decision

nanoserve is an LLM inference engine in about 1,440 lines of plain PyTorch with PagedAttention, prefix caching, continuous batching and speculative decoding. Every scheduling decision is recorded with its reason and replayed on a web page. It serves Llama, Qwen2 and Qwen3 models through an OpenAI-compatible API on a laptop CPU or a GPU.

## What it does
- Shows why each request waited: token budget, full batch, no free KV blocks, or preemption
- Visualises KV cache block ownership, prefix sharing and eviction step by step
- Reports what prefix caching and speculative decoding actually saved
- Finds the longest pause between tokens and the step that caused it
- Full-precision greedy decoding matches Hugging Face transformers token for token

## When to use it
Use it to learn how vLLM-style serving works, to teach inference systems, or to see why one long document stalls eight chat answers and how chunked prefill fixes it.

## Install and try
```bash
pip install nanoserve
nanoserve demo
nanoserve serve HuggingFaceTB/SmolLM2-360M-Instruct --trace
```

Python 3.10-3.13, MIT license.
- Live demo: https://lu666by.github.io/nanoserve/
- GitHub: https://github.com/lu666by/nanoserve
- PyPI: https://pypi.org/project/nanoserve/

## nanoserve：小到能读完的大模型推理引擎，每一步调度决定都看得见

nanoserve 是约 1440 行纯 PyTorch 写的大模型推理引擎，带 PagedAttention、前缀缓存、连续批处理和投机解码。每个调度决定都记录原因并能在网页上回放。通过 OpenAI 兼容接口服务 Llama、Qwen2、Qwen3 模型，笔记本 CPU 或 GPU 都能跑。

- 说明每个请求为什么等：token 预算用完、批次满、KV 块不够或被抢占
- 逐步可视化 KV 缓存块归属、前缀共享与淘汰
- 统计前缀缓存和投机解码实际省了多少计算
- 定位 token 间最长停顿及其成因步骤
- 全精度贪心解码与 Hugging Face transformers 逐 token 一致

用来学 vLLM 式服务的原理、教学推理系统，或看清一份长文档为什么卡住八个聊天回答、分块预填充如何解决。
