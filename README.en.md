<div align="center">

<img src="assets/hero.svg" alt="OlithmRouter — one account, one API key, and one gateway for leading AI models" width="100%">

<br>

[![Website](https://img.shields.io/badge/Website-olithm.com-0284c7?style=for-the-badge&logo=googlechrome&logoColor=white)](https://olithm.com/)
[![Models](https://img.shields.io/badge/Models-Catalog-6366f1?style=for-the-badge&logo=openai&logoColor=white)](https://olithm.com/models)
[![API Docs](https://img.shields.io/badge/API_Docs-Guide-c026d3?style=for-the-badge&logo=readthedocs&logoColor=white)](https://olithm.com/docs)
[![Console](https://img.shields.io/badge/Console-Dashboard-0f766e?style=for-the-badge&logo=keycdn&logoColor=white)](https://www.olithm.com/)

[简体中文](README.md) · **English** · [Website](https://olithm.com/) · [Models](https://olithm.com/models) · [API Docs](https://olithm.com/docs) · [Enterprise](https://olithm.com/enterprise) · [Creator Program](CREATORS.en.md) · [Support](https://www.olithm.com/support)

</div>

OlithmRouter is a unified LLM API gateway operated by OLITHM. It brings multiple model providers together under one account, so developers do not need separate registrations, balances, and integrations for every model. Change the Base URL, add an OlithmRouter API key, and call leading models such as GPT, Claude, and Gemini from your existing tools and applications.

> This repository is an introduction to OlithmRouter and does not contain the gateway server source code. Models, groups, multipliers, prices, and promotions may change. Always refer to the live website and console.

<div align="center">
  <img src="assets/architecture.svg" alt="OlithmRouter architecture: tools call multiple models through one gateway" width="100%">
</div>

## ✨ Why OlithmRouter

- **One gateway, three protocols**: OpenAI-compatible, Anthropic Messages, and Gemini protocols are supported through one service.
- **One key for multiple models**: Create, group, limit, and revoke API keys from a single console.
- **Built for AI coding tools**: Works with tools such as Claude Code, Codex, Gemini CLI, and OpenCode. A Windows one-click setup client is also available.
- **Multi-upstream failover**: A model can be connected to multiple upstreams. If an upstream disconnects, returns an error, or times out, the gateway can try another route.
- **Transparent usage records**: Review the model, token usage, cost, and latency of each request, with export support.
- **Flexible groups and multipliers**: Groups provide different model coverage, pricing multipliers, and use cases for development, production, or promotional access.
- **Team and enterprise controls**: Team keys, member quotas, budgets, ledgers, and audit logs are available. High-volume users can discuss dedicated arrangements.
- **Sensitive-data masking by default**: Before a request is sent upstream, values such as API keys, private keys, email addresses, and phone numbers are masked by default. Welfare groups or groups explicitly marked as recording data are exceptions, so review the group description before use.

| Capability | What it means |
| --- | --- |
| 🔀 **Three protocols, one gateway** | OpenAI, Anthropic, and Gemini through one service |
| 🔑 **One API key** | Manage models, groups, quotas, and revocation centrally |
| 🛡️ **Sensitive-data masking** | Sensitive values are masked before requests go upstream by default |
| ♻️ **Multi-upstream failover** | Automatically try another route after disconnects, errors, or timeouts |
| 📊 **Transparent usage** | Review tokens, cost, latency, and errors for every request |
| 👥 **Team governance** | Member quotas, team keys, budgets, ledgers, and audit logs |

## 🚀 Quick Start

### OpenAI-compatible protocol

```text
Base URL: https://hkbgp.olithm.com/v1
Authorization: Bearer sk-your-key
```

```bash
curl https://hkbgp.olithm.com/v1/chat/completions \
  -H "Authorization: Bearer sk-your-key" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "MODEL_ID",
    "messages": [
      {"role": "user", "content": "Hello, please introduce yourself briefly."}
    ]
  }'
```

Python example:

```python
from openai import OpenAI

client = OpenAI(
    base_url="https://hkbgp.olithm.com/v1",
    api_key="sk-your-key",
)

response = client.chat.completions.create(
    model="MODEL_ID",
    messages=[{"role": "user", "content": "Hello"}],
)

print(response.choices[0].message.content)
```

### Anthropic protocol

```text
POST https://hkbgp.olithm.com/v1/messages
```

Use this endpoint for Claude Code and other clients that speak the Anthropic Messages event-stream protocol.

### Gemini protocol

```text
POST https://hkbgp.olithm.com/v1beta/models/{model}:generateContent
```

Use this endpoint with Gemini CLI and the Google GenAI SDK. For streaming, add `?alt=sse` as required by the Gemini protocol.

| Protocol | Endpoint | Typical clients |
| --- | --- | --- |
| OpenAI-compatible | `https://hkbgp.olithm.com/v1` | Codex, OpenCode, OpenAI SDK |
| Anthropic Messages | `https://hkbgp.olithm.com/v1/messages` | Claude Code |
| Gemini | `https://hkbgp.olithm.com/v1beta` | Gemini CLI, Google GenAI SDK |

See the [model catalog](https://olithm.com/models) for current model IDs, groups, and live pricing. The legacy `hk.olithm.com` node has been discontinued; use `hkbgp.olithm.com`.

## 💳 Pricing

OlithmRouter is primarily usage-based:

```text
Cost = (input-token cost + output-token cost + cached-token cost) × group multiplier
```

Some image and video models are billed per request. Account balance, key quotas, request costs, and error records are available in the console. Trial credit may be available when registering or binding an eligible email address; the amount and conditions shown on the registration page prevail.

## 🎁 Payments, Invoices, and Rewards

- Available payment methods are shown on the payment page and may include Alipay, WeChat Pay, and Waffo Pancake options such as bank cards, Apple Pay, and Google Pay.
- The official website states that top-ups are supervised by Waffo, with formal invoices issued and taxes handled according to applicable rules. Refer to the website and checkout page for details.
- **Referral cashback**: Earn 10% cashback into a separate cashback wallet whenever an invited friend tops up. Cashback can be transferred to the account balance, and withdrawals can be requested from $50. The top five referrers by monthly cashback receive a doubled 20% rate in the following month. Cashback is reversed if the friend's top-up is refunded.
- **Lucky draw**: Earn one draw for every full $1 topped up. Prizes are credited directly to the account balance; see the lottery page for the current prize pool and odds.
- **Model-degradation feedback**: If a model becomes noticeably less capable, goes off-topic, truncates or repeats output, or produces worse code, submit the group, model, time, and a description. Verified cases are handled under the platform rules, including reversal of charges for the affected period and a possible additional reward.

## 🤝 Creator Sponsorship Program

OlithmRouter offers free model credit to creators of public projects. **The single project needs at least 100 stars on its hosting platform (GitHub or Gitee).** Apply by displaying the OlithmRouter sponsor block in your project's README on **GitHub or Gitee** — either platform is enough, and if the project has public repositories on both, show it on both. The block has only three parts: a `## ❤️ 赞助商` / `## ❤️ Sponsors` heading, a clickable banner image, and a sponsor description that opens with the brand name. GitHub uses a centered HTML image link; Gitee uses a plain-Markdown image link. You may also (optionally) append the invite link or invite code you obtained at [olithm.com/invite](https://olithm.com/invite) to the end of the description, and the banner may open that invite link instead.

- **What creators receive**: free model credit after the display passes verification. The eligible models, amount, and validity period are stated in the approval notice.
- **What you need to do**: first show OlithmRouter under a Sponsors heading (heading + clickable banner + fixed description paragraph) in the project's README on its hosting platform (GitHub, Gitee, or both), then submit your application.
- **How to apply**: once the display is live, submit your project and the README link(s) for the platform(s) you submitted through [Support](https://www.olithm.com/support).

| Document | What it covers |
| --- | --- |
| [Creator Sponsorship Program](CREATORS.en.md) | Eligibility (including the 100-star requirement), credit terms, display requirements, review, and termination |
| [Sponsor Block Standard](SPONSOR-STANDARD.en.md) | Layout, fixed copy, assets, link rules, and common mistakes |
| [Creator Kit](sponsor/README.md) | Copy-paste templates for GitHub and Gitee, full examples, and a self-check list |

## 🎯 Who It Is For

- Individual developers who want one gateway for multiple models
- AI coding users of Claude Code, Codex, Gemini CLI, and OpenCode
- Teams that need shared control over member quotas, keys, budgets, and billing
- Enterprises that need high volume, dedicated routing, capacity planning, or technical support
- Users who want to share an API service through referral cashback

## 🧭 Get Started

<div align="center">
  <img src="assets/quick-start.svg" alt="Get started with OlithmRouter in three steps" width="100%">
</div>


1. Create an account on the [registration page](https://www.olithm.com/register).
2. Choose a model and group in the [model catalog](https://olithm.com/models).
3. Create an API key in the console and set an appropriate group and quota.
4. Point your tool or SDK to `https://hkbgp.olithm.com/v1`.
5. Make your first request and verify it in the usage log.

## 🔗 Links

- Website: <https://olithm.com/>
- Console: <https://www.olithm.com/>
- Model catalog: <https://olithm.com/models>
- API documentation: <https://olithm.com/docs>
- Enterprise: <https://olithm.com/enterprise>
- Referral cashback: <https://www.olithm.com/invite>
- Model-degradation feedback: <https://www.olithm.com/degrade>
- Lucky draw: <https://www.olithm.com/lottery>
- Support: <https://www.olithm.com/support>
- Telegram: <https://t.me/OLITHM>
- Terms of Service: <https://olithm.com/terms>
- Privacy Policy: <https://olithm.com/privacy>

## 🔐 Security

Never place an API key in frontend code, a public repository, or a chat message. Store it in an environment variable or a secrets manager. If you suspect a key has leaked, revoke it in the console immediately and create a new one.

---

<div align="center">

### OlithmRouter — One key. Multiple models. One gateway.

[Get started](https://www.olithm.com/register) · [Browse models](https://olithm.com/models) · [Read the docs](https://olithm.com/docs)

</div>
