# Akhil Shekkari

AI Engineer · MS in Applied Machine Learning, University of Maryland

I build and evaluate tool-using agents, retrieval systems, and LLMs. At Atrium, I built a document-generation system for a Pfizer engagement that reduced first-draft creation from days to minutes. The work was published in *Clinical Trials*. Before that, I spent three years building machine-learning and data systems at Tezo.

[Portfolio](https://shekkari1999.github.io/) · [Résumé](https://shekkari1999.github.io/resume/)

**Selected projects**

- [Clinical AI Agent & Eval Harness](https://github.com/shekkari1999/clinical-agent-harness) · LangGraph agents for FHIR tasks reached 93.7% success versus 78.4% for the reference agent on 205 held-out MedAgentBench v2 tasks using the same model.
- [RAG for SEC Filings](https://github.com/shekkari1999/FinanceBench-RAG) · 75% accuracy on FinanceBench at 90% lower cost per query than providing the full document to the LLM.
- **LLM Post-Training** · [Tool-calling fine-tuning](https://github.com/shekkari1999/qwen-fc-sft) improved Qwen2.5-3B tool-call accuracy from 58% to 82%. [Math reasoning post-training](https://github.com/shekkari1999/reasoning) raised GSM8K accuracy from 63.2% to 78.2% using SFT and Dr. GRPO.
- [Mini-vLLM](https://github.com/shekkari1999/minivllm) · Paged KV caching and continuous batching delivered 2.6× the throughput of sequential decoding on an H100.

[All projects](https://shekkari1999.github.io/projects/)

**Writing**

- [Building GPT from First Principles](https://pub.towardsai.net/building-gpt-from-first-principles-code-and-intuition-87b12ee0ec3d) on Towards AI
- [GPU Fundamentals & LLM Inference Mental Models](https://gist.github.com/shekkari1999/7a528cb092c21c256068823390ebb510) — roofline model, memory estimation, arithmetic intensity, latency
- [Context in LLMs: What Determines It, What It Costs, and What Actually Works](https://gist.github.com/shekkari1999/d70f2572267c30b99747791bfab00eb9) — architecture, extension methods, agent strategies
- [Serving LLMs with vLLM on RunPod](https://gist.github.com/shekkari1999/3beea10ade914e62a8b41313f06719c0) — PagedAttention, continuous batching, cost benchmarks
- [A Guide to Fine-tuning Methods in LLMs](https://gist.github.com/shekkari1999/cbcfa06f8ff14138188794ce1686dbc6) — LoRA, QLoRA, PEFT, SVD intuition
- [Understanding Quantization in Deep Learning](https://gist.github.com/shekkari1999/70e8213716c1898b80defdd9c14f6237) — INT4/INT8, QAT, weight vs activation quantization
- [ML Training Optimization: FLOPs, Profiling, and Learning Strategies](https://gist.github.com/shekkari1999/8d791fa7d1c098d43285aba4ffa07118) — Chinchilla, I/O bottlenecks, gradient accumulation

**Contact** — [shekkari.akhil@gmail.com](mailto:shekkari.akhil@gmail.com) · [Website](https://shekkari1999.github.io) · [LinkedIn](https://www.linkedin.com/in/akhilshekkari/)
