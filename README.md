# Hardening Autonomous AI Agents

Slides and hands-on labs from my session at the Faculty Development Programme
**"Emerging Frontiers in AI-Driven Cybersecurity"**, IIIT Kottayam (Day 2, 08 Dec 2026).

A beginner-friendly, two-hour walk-through of how AI agents are built, how they break,
and how to harden them.

## What's inside

| File | What it is |
|---|---|
| `slides/Hardening_AI_Agents.pdf` | Slides for all four parts |
| `Hardening_AI_Agents_AUDIENCE.ipynb` | Hands-on lab with exercises to try |
| `Hardening_AI_Agents_SOLUTIONS.ipynb` | Same lab, with answers and fixed code |

## Run the labs

No installs and no API keys needed. Open in Colab and run the cells from the top:

- Lab: [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/meenakshisl/hardening-ai-agents/blob/main/Hardening_AI_Agents_AUDIENCE.ipynb)
- Solutions: [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/meenakshisl/hardening-ai-agents/blob/main/Hardening_AI_Agents_SOLUTIONS.ipynb)

The "AI model" in the labs is simulated, so everyone sees the same results.
Optional: Part 2 can call a real model through LiteLLM if you add your own API key.

## Topics

1. **Evolution of agents**: from ChatGPT to RAG, tool calling, MCP, autonomous agents and A2A, and the trust boundary each step adds
2. **Building & securing agents**: fine-tuning vs LiteLLM; build a support bot, then attack, patch and fix it in five stages
3. **The AI supply chain**: typosquatting, SAST/SCA/malware scanners, unsafe model files, slopsquatting, model-card review
4. **Case studies**: Vanna.AI (CVE-2024-5565), the LiteLLM 1.107.0 compromise, and Shai-Hulud malware targeting AI scanners

## A note on safety

Every "malicious" example in these labs is harmless: payloads only print a message,
and the demo startup hook removes itself. Please use these for learning and teaching only.

## References

OWASP Top 10 for LLM Applications 2025 · MITRE ATLAS · NIST AI 600-1 · SLSA · OpenSSF.
Case-study sources are cited on the slides.

## License

[Choose one, e.g. CC BY 4.0 for the slides and MIT for the notebooks]

---
Made by **Meenakshi S L** · [LinkedIn](https://www.linkedin.com/in/meenakshisl)
