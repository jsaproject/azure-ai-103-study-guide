# Microsoft Azure AI Apps and Agents Developer (AI-103) — Study Guide

Focused exam guide, official domain weights, Azure AI Foundry patterns, and revision checklist for **Microsoft AI-103 (Azure AI Apps and Agents Developer)**.

> Want to check where you stand? Try **[20 free AI-103 practice questions on PassIT](https://passitstudy.com/en/certifications/msft_ai_103/)** (no sign-up, instant explanations and domain score breakdown). Also available in [Spanish](https://passitstudy.com/certifications/msft_ai_103/) and [Portuguese](https://passitstudy.com/pt-br/certifications/msft_ai_103/).

## Exam Snapshot

| Field | Details |
| :--- | :--- |
| Exam | Azure AI Apps and Agents Developer (`AI-103`) |
| Questions | ~50 (including case studies) |
| Time limit | 120 minutes |
| Passing score | 700 / 1000 (70%) |
| Official exam page | [Microsoft Learn — AI-103](https://learn.microsoft.com/en-us/credentials/certifications/exams/ai-103/) |

## Domain Weights

Building AI apps and AI agents in Azure AI Foundry accounts for **65%** of the exam.

| Domain | Weight | Core Topics |
| :--- | :---: | :--- |
| Develop AI apps by using Azure AI Foundry | 32.5% | Foundry SDK (`azure-ai-projects`), model catalog & deployments, prompt templates, RAG with Azure AI Search, multimodal & structured outputs |
| Develop AI agents by using Azure AI Foundry | 32.5% | Foundry Agent Service, threads/runs/messages, tools (Code Interpreter, File Search, OpenAPI, Function Calling, MCP), multi-agent orchestration |
| Plan and prepare for AI app and agent development | 17.5% | Foundry hubs & projects, RBAC & Managed Identity, private endpoints, networking, SKU/TPM quota planning, data connections |
| Monitor, optimize, and secure AI apps and agents | 17.5% | Evaluation SDK (groundedness, relevance, fluency, safety), OpenTelemetry tracing, Azure AI Content Safety, prompt shields, cost & token optimization |

See [CHEATSHEET.md](./CHEATSHEET.md) for SDK patterns, RBAC roles, evaluation metrics, and Content Safety configuration.

## Core Architecture Patterns Tested on AI-103

1. **Keyless authentication first**: Prefer `DefaultAzureCredential` + **Managed Identity** + least-privilege RBAC (`Azure AI Developer` / `Cognitive Services OpenAI User`) over static API keys stored in app settings.
2. **RAG indexing & grounding**: Use **Azure AI Search** with hybrid search (BM25 keyword + vector similarity + semantic ranker) and proper chunking strategies to ground responses in private enterprise documents.
3. **Agent tool selection**:
   - **File Search**: Ground an agent over uploaded files using managed vector stores.
   - **Code Interpreter**: Sandbox Python execution for math, charts, CSV analysis.
   - **OpenAPI / Function Calling / MCP**: Integrate external enterprise APIs and internal tools deterministically.
   - **Connected Agents / Multi-agent orchestration**: Split specialized responsibilities (triage, retrieval, action) across focused agents rather than stuffing everything into one giant prompt.
4. **Evaluation before release**: Combine deterministic checks with AI-assisted evaluators (groundedness, relevance, coherence, violence/hate/jailbreak safety) inside CI/CD pipelines.

## Quick Self-Check Questions

### 1. Blocking Harmful User-Uploaded Images
You are deploying an AI support agent where customers upload photos. You must classify uploaded images for harmful categories and block submissions above a configurable severity threshold. Which Azure service handles this directly?

- A) Azure AI Content Safety
- B) Azure AI Translator
- C) Azure Load Balancer
- D) Azure Data Factory

<details>
<summary>Show answer and explanation</summary>

**Correct answer: A — Azure AI Content Safety.**

Azure AI Content Safety provides dedicated text and image analysis APIs that classify hate, self-harm, sexual, and violence categories with configurable severity thresholds (0, 2, 4, 6) and integrates directly into Azure AI Foundry guardrails.

</details>

### 2. Least-Privilege Authentication in Production
A Python web app running on Azure App Service calls a deployed GPT model in Azure AI Foundry. Security policy forbids storing API keys in environment variables or Key Vault secrets. What should you configure?

- A) Enable a System-Assigned Managed Identity on App Service, assign the `Cognitive Services OpenAI User` role, and authenticate with `DefaultAzureCredential`
- B) Hardcode the primary subscription key inside `settings.py`
- C) Assign the `Owner` role at the Azure subscription scope to the web app
- D) Disable HTTPS on the model endpoint

<details>
<summary>Show answer and explanation</summary>

**Correct answer: A.**

Managed Identity eliminates secret rotation and key leakage. Assigning `Cognitive Services OpenAI User` (or `Azure AI User` / `Azure AI Developer` depending on the resource model) grants the minimum permission needed for inference while `DefaultAzureCredential` acquires tokens automatically.

</details>

### 3. Choosing Hybrid Search for RAG
Users query your internal engineering assistant with exact product serial numbers (e.g., `XJ-9402-B`) as well as conceptual troubleshooting questions. Pure vector search misses exact serial matches. What search mode in Azure AI Search solves both?

- A) Keyword search only
- B) Hybrid search (keyword + vector) with semantic ranking
- C) Wildcard regex scan over Azure Blob Storage
- D) Increasing temperature on the chat completion model

<details>
<summary>Show answer and explanation</summary>

**Correct answer: B — Hybrid search (keyword + vector) with semantic ranking.**

Vector search captures conceptual meaning, while BM25 lexical search matches exact codes and identifiers. Hybrid search combines both via Reciprocal Rank Fusion (RRF), and semantic ranking re-orders the top candidates for higher relevance.

</details>

## Suggested 2-Week Study Plan

- **Days 1–3**: Plan & prepare: Foundry resources/projects, RBAC roles, Managed Identity, Private Endpoints, TPM quotas, Provisioned vs Standard deployments.
- **Days 4–7**: Build AI apps: Foundry SDK (`azure-ai-projects`, OpenAI client), structured JSON outputs, multimodal inputs, Azure AI Search RAG pipelines.
- **Days 8–11**: Build AI agents: Agent Service lifecycle (agent, thread, message, run), built-in tools, OpenAPI/Function tools, multi-agent workflows, state & memory.
- **Days 12–13**: Monitor, evaluate & secure: Azure AI Evaluation SDK, Prompt Shields, Content Safety, Application Insights + OpenTelemetry tracing, prompt caching & token cost optimization.
- **Day 14**: Timed 50-question mock exams and drilling missed domains.

## Practice More

- Explained sample questions (no sign-up): **[Read AI-103 practice questions](https://passitstudy.com/en/certifications/msft_ai_103/practice/)** ([ES](https://passitstudy.com/certifications/msft_ai_103/practice/) | [PT-BR](https://passitstudy.com/pt-br/certifications/msft_ai_103/practice/))
- Free 20-question timed mock exam: **[Start free AI-103 practice exam](https://passitstudy.com/en/demo/msft_ai_103/#demo)**
- Full AI-103 blueprint and study pack (2,187 explained questions, flashcards, cheatsheet, and guide in EN/ES/PT, €2.99 one-time for this certification): **[PassIT AI-103 page](https://passitstudy.com/en/certifications/msft_ai_103/)**

## Related Free Study Guides

[IAPP AIGP](https://github.com/jsaproject/iapp-aigp-study-guide) · [AWS AIF-C01](https://github.com/jsaproject/aws-aif-c01-study-guide) · [AWS AIP-C01](https://github.com/jsaproject/aws-aip-c01-study-guide) · [Anthropic Claude Architect (CCAR-F)](https://github.com/jsaproject/anthropic-claude-architect-study-guide) · [Google Cloud Generative AI Leader](https://github.com/jsaproject/gcp-generative-ai-leader-study-guide) · [NVIDIA NCA-GENL](https://github.com/jsaproject/nvidia-nca-genl-study-guide) · [Zabbix 7.0 ZCP](https://github.com/jsaproject/zabbix-7-zcp-study-guide)
