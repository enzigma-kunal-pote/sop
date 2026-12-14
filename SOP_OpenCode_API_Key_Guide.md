# SOP-OpenCode API Key Setup & User Guide

| Document control | |
|---|---|
| **Title** | SOP-OpenCode API Key Setup & User Guide |
| **Version** | 1.5 |
| **Effective date** | 12/12/2026 |
| **Recommended by** | IT Team |

> Converted from `SOP_OpenCode_API_Key_Guide.docx` (version 1.0), updated with the approved paid model pricing list and the Scripting QA free-model list on 2026-12-14.

## Contents

1. [Overview, Credit Policy & Security Rules](#1-overview-credit-policy--security-rules)
2. [Recommended AI Models ($1/Week Budget)](#2-recommended-ai-models-1week-budget)
3. [Scripting QA — Approved Free Models](#3-scripting-qa--approved-free-models)
4. [Setup (OpenCode Desktop)](#4-setup-opencode-desktop)

---

## 1. Overview, Credit Policy & Security Rules

> [!IMPORTANT]
> **This API access is for backup use only — it is not for daily/primary work.**
> Use it only for secondary, work-related tasks when your primary tools are unavailable.

| At a glance | |
|---|---|
| **Usage** | Backup / secondary only — **not** for daily use |
| **Budget** | **$1.00 per week** (may be increased depending on organisational needs) |
| **Billing** | Paid, per-token OpenRouter usage — every request counts against the weekly limit |
| **Privacy** | Only data-retention-safe models are approved (no training on prompts, no prompt retention) |
| **Intended users** | Developers |
| **Key location** | Epassword Safe → **team-it** vault → **AI-model-key** folder |
| **Key access** | Shared with all users — if you cannot get it, contact **Team IT** |

### Policy details

- **IT-Team Provided Key:** The IT Team provides a shared OpenRouter API key (`sk-or-v1-...`) for all users. The key is available in **Epassword Safe**, in the **team-it** vault under the **AI-model-key** folder. **If you cannot access the key, contact Team IT.**
- **Backup-Only Usage Policy:** This key is strictly for backup/secondary work-related usage when primary tools are unavailable. **It is not intended for daily use.**
- **Credit Limit:** Initial limit is **$1.00 / week**. This limit may be increased depending on the organisation's needs and approval.
- **Paid, privacy-safe models only:** The approved models are paid endpoints selected because they are **data-retention safe** — the provider does not train on your prompts and does not retain prompt data (OpenRouter shows these with a green shield, **Privacy: Private**). Free (`:free`) models are **not** approved for work data.
- **Security Rules:** Never share the API key outside the team, and never commit the key, `.env` files, or `auth.json` to Git repositories.

## 2. Recommended AI Models ($1/Week Budget)

Prioritize cost-effective, tool-calling models to stay within the $1.00/week budget. Reserve flagship models only for hard blockers. New models will be added and updated as they are discovered and approved.

> [!NOTE]
> The approved model list is reviewed and **will be updated based on security and price** — models may be added, replaced, or removed as their privacy/data-retention posture or pricing changes.

All models below are **paid** and **data-retention safe** (no training on prompts, no prompt retention). Prices are OpenRouter list prices in USD per 1M tokens (input / output), verified 2026-12-14.

| # | Model ID | Input $/1M | Output $/1M |
|---:|---|---:|---:|
| 1 | `openai/gpt-oss-120b` | $0.03 | $0.15 |
| 2 | `openai/gpt-oss-20b` | $0.017 | $0.085 |
| 3 | `qwen/qwen3-coder-30b-a3b-instruct` | $0.07 | $0.28 |
| 4 | `amazon/nova-lite-v1` | $0.06 | $0.24 |
| 5 | `amazon/nova-micro-v1` | $0.035 | $0.14 |
| 6 | `openai/gpt-oss-safeguard-20b` | $0.07 | $0.20 |
| 7 | `meta-llama/llama-3.1-70b-instruct` | $0.72 | $0.72 |
| 8 | `~deepseek/deepseek-flash-latest` | $0.026 | $0.26 |
| 9 | `meta-llama/llama-3.1-8b-instruct` | $0.02 | $0.04 |
| 10 | `openai/gpt-6-luna-20260922` | $0.10 | $0.50 |

**Best for:** coding, file edits, tool calling, and debugging — within the backup-use policy above. Usage is billed per token and counts against the **$1.00/week** limit.

> **Note:** `~deepseek/deepseek-flash-latest` is a latest/auto-updating alias; pricing shown is for the endpoint it currently resolves to (`deepseek/deepseek-v4.1-flash-1017`).

## 3. Scripting QA — Approved Free Models

Scripting QA users may use the following **free** (`:free`) models for QA scripting, test automation, and prompt experimentation. They cost **$0** and therefore do not consume the $1.00/week budget. Like the paid list, this list **will be updated based on security and price**.

| # | Model ID | Type |
|---:|---|---|
| 1 | `nvidia/nemotron-3.5-super-vl:free` | Vision-language |
| 2 | `google/gemma-4-31b-it:free` | Text |
| 3 | `google/gemma-4-26b-a4b-it:free` | Text |
| 4 | `nvidia/nemotron-3.5-lightning:free` | Text |
| 5 | `nvidia/nemotron-3-ultra-550b-a55b:free` | Text |
| 6 | `nvidia/nemotron-3.5-embed-1b:free` | Embedding |
| 7 | `nvidia/nemotron-3.5-embed-8b:free` | Embedding |
| 8 | `nvidia/nemotron-3.5-rerank-8b:free` | Reranker |
| 9 | `nvidia/nemotron-3-nano-omni-30b-a3b-reasoning:free` | Multimodal reasoning |

> [!CAUTION]
> Free endpoints are for **test data only**. They can be rate-limited, may be withdrawn at any time, and their providers may train on or retain prompts. **Never send work, customer, or confidential data to a `:free` model.**

> **Note:** `deepseek/deepseek-v4.1-flash-1017` (priced $0.15 / $0.60 per 1M at list price) is **not** free. It is the paid model behind the approved alias `~deepseek/deepseek-flash-latest` in the paid list above; QA should use it only under the paid, backup-use policy.

## 4. Setup (OpenCode Desktop)

### Step 1 — Open Settings

Open OpenCode Desktop and click **Settings** on the Home screen.

![Step 1 – Open Settings from the Home screen](SOP_OpenCode_API_Key_Guide_images/01-open-settings.png)

### Step 2 — Open Providers

In the Settings sidebar, click **Providers**.

![Step 2 – Click Providers in the Settings sidebar](SOP_OpenCode_API_Key_Guide_images/02-providers.png)

### Step 3 — Connect OpenRouter

Locate **OpenRouter** in the Popular providers list and click **+ Connect**.

![Step 3 – Locate OpenRouter and click + Connect](SOP_OpenCode_API_Key_Guide_images/03-connect-openrouter.png)

### Step 4 — Paste Your API Key

Paste the shared OpenRouter API key (`sk-or-v1-...`) — copy it from **Epassword Safe** (**team-it** vault → **AI-model-key** folder). If you cannot get the key, contact **Team IT**. Then click **Continue**.

![Step 4 – Paste the IT-provided OpenRouter API key](SOP_OpenCode_API_Key_Guide_images/04-paste-api-key.png)

### Step 5 — Confirm the Connection

Once connected (**"OpenRouter connected"**), you can search and enable the approved OpenRouter models.

![Step 5 – OpenRouter connected](SOP_OpenCode_API_Key_Guide_images/05-connected.png)

### Step 6 — Open the Model Selector

Open a session and click the model selector dropdown in the prompt bar.

![Step 6 – Open the model selector dropdown](SOP_OpenCode_API_Key_Guide_images/06-model-selector.png)

### Step 7 — Select a Model

Select your preferred OpenRouter model from the approved list above — paid, data-retention-safe models for work. Scripting QA may use the free test models in [Section 3](#3-scripting-qa--approved-free-models) with non-confidential data only.

![Step 7 – Select an OpenRouter model from the list](SOP_OpenCode_API_Key_Guide_images/07-select-model.png)

---

*End of document — SOP-OpenCode API Key Setup & User Guide, v1.5 (effective 12/12/2026).*
