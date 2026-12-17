# Microsoft AI-103 — Technical Cheatsheet

High-frequency Azure AI Foundry SDK patterns, RBAC roles, safety controls, and evaluation metrics for **AI-103**.

## 1. Python SDK Quick Patterns (`azure-ai-projects`)

```python
from azure.identity import DefaultAzureCredential
from azure.ai.projects import AIProjectClient

# Keyless client initialization (preferred in production)
project_client = AIProjectClient(
    endpoint="https://<resource>.services.ai.azure.com/api/projects/<project>",
    credential=DefaultAzureCredential(),
)

# Obtain an authenticated OpenAI / inference client from the project
openai_client = project_client.get_openai_client(api_version="2024-10-21")
```

## 2. Foundry Agent Service Lifecycle

1. **Create Agent**: Define `model`, `instructions`, and `tools` (`code_interpreter`, `file_search`, `bing_grounding`, `openapi`, custom functions).
2. **Create Thread**: Holds conversation state across turns.
3. **Add Message**: Appends user input (text, attachments) to the thread.
4. **Create & Process Run**: Executes the model + invokes tools; if `requires_action`, app executes local function calls and submits tool outputs back to the run.
5. **Read Messages / Clean Up**: Retrieve assistant output and inspect trace telemetry.

## 3. Deployment Types & Quota Planning

| Deployment Type | Billing & Latency | Use Case |
| :--- | :--- | :--- |
| **Global Standard** | Pay-per-token, highest default TPM quota | General production & variable traffic without strict regional residency |
| **Data Zone Standard** | Pay-per-token, processed within EU or US data zone | Regional compliance requirements (e.g., EU data residency) |
| **Standard (Regional)** | Pay-per-token, pinned to one Azure region | Strict single-region residency |
| **Provisioned (PTU)** | Reserved capacity, predictable low latency | High-throughput latency-sensitive production apps |
| **Global Batch** | Async 24h turnaround, ~50% lower token cost | Bulk classification, summarization, offline evals |

## 4. Key RBAC Roles

| Role | Scope / What it allows |
| :--- | :--- |
| `Cognitive Services OpenAI User` | Call chat/embedding inference APIs (no model deployment or key management) |
| `Cognitive Services OpenAI Contributor` | Deploy models and manage Azure OpenAI resources |
| `Azure AI Developer` / `Azure AI User` | Build apps, run evaluations, and manage agents inside a Foundry project |
| `Search Index Data Reader` | Query indexes in Azure AI Search for RAG grounding |

## 5. Security & Responsible AI Controls

- **Azure AI Content Safety**: Filters Hate, Violence, Self-Harm, Sexual content (severity levels `0`, `2`, `4`, `6`).
- **Prompt Shields**:
  - *User Prompt Attack detection* (direct jailbreaks)
  - *Document Attack detection* (indirect prompt injection hidden inside retrieved RAG documents or web pages)
- **Groundedness Detection**: Checks whether model output makes claims unsupported by source context.
- **Protected Material Detection**: Flags copyrighted text or code matches.
- **Network Isolation**: Disable public network access, attach Private Endpoints, and use Azure DNS private zones.

## 6. Evaluation & Observability

### Quality Evaluators (`azure-ai-evaluation`)
- **Groundedness**: Does the response stick to the provided RAG context?
- **Relevance**: Does it directly answer the user's question?
- **Coherence**: Is the reasoning logically structured?
- **Fluency**: Is grammar and phrasing natural?
- **Task Adherence / Tool Call Accuracy**: Did the agent pick the right tool with valid arguments and follow instructions?

### Tracing
- Enable **OpenTelemetry** tracing (`azure-monitor-opentelemetry`) wired to **Application Insights** in Foundry to inspect latency, token consumption, tool invocations, and failure spans across multi-step agent runs.

---

Drill these concepts with **[20 free AI-103 practice questions on PassIT](https://passitstudy.com/en/demo/?cert=msft_ai_103&tab=exam#demo)**.
