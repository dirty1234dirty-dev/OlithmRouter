<div align="center">

<img src="assets/hero.svg" alt="OlithmRouter — 一个账号、一把 API Key、一个入口调用主流大模型" width="100%">

<br>

[![Website](https://img.shields.io/badge/Website-olithm.com-0284c7?style=for-the-badge&logo=googlechrome&logoColor=white)](https://olithm.com/)
[![Models](https://img.shields.io/badge/Models-模型广场-6366f1?style=for-the-badge&logo=openai&logoColor=white)](https://olithm.com/models)
[![API Docs](https://img.shields.io/badge/API_Docs-接入文档-c026d3?style=for-the-badge&logo=readthedocs&logoColor=white)](https://olithm.com/docs)
[![Console](https://img.shields.io/badge/Console-控制台-0f766e?style=for-the-badge&logo=keycdn&logoColor=white)](https://www.olithm.com/)

**简体中文** · [English](README.en.md) · [官网](https://olithm.com/) · [模型广场](https://olithm.com/models) · [API 文档](https://olithm.com/docs) · [企业方案](https://olithm.com/enterprise) · [创作者赞助](CREATORS.md) · [客服](https://www.olithm.com/support)

</div>

OlithmRouter 是 OLITHM 运营的统一 LLM API 中转网关。它把多家模型上游聚合到同一个账户体系中，让开发者不必为每个模型分别注册、充值和维护不同的接入方式。只需修改 Base URL 并填入 OlithmRouter 的 API Key，即可在现有工具和应用中调用 GPT、Claude、Gemini 等主流模型。

> 本仓库只用于介绍 OlithmRouter，不包含网关服务端源码。模型、分组、倍率、价格与活动规则可能调整，请以官网和控制台的实时显示为准。

<div align="center">
  <img src="assets/architecture.svg" alt="OlithmRouter 架构：工具通过统一网关调用多个模型" width="100%">
</div>

## ✨ 为什么使用 OlithmRouter

- **一个入口，三种协议**：同时支持 OpenAI 兼容协议、Anthropic Messages 和 Gemini 协议。
- **一把 Key 管理多个模型**：在同一个控制台创建、分组、限额和撤销 API Key。
- **适配 AI 编程工具**：可接入 Claude Code、Codex、Gemini CLI、OpenCode 等工具，也可通过 Windows 一键配置客户端快速完成设置。
- **多上游故障转移**：同一模型可连接多个上游；上游断线、报错或总超时时自动尝试切换。
- **透明用量记录**：每次调用的模型、Token、费用和耗时可在用量日志中核对，并支持导出。
- **灵活的分组与倍率**：不同分组对应不同的模型范围、价格倍率和使用场景，可按开发、生产或福利需求选择。
- **团队与企业管理**：支持团队 Key、成员额度、预算、账本和审计日志；大用量用户可洽谈专属方案。
- **默认敏感信息脱敏**：请求发往上游前，系统默认对 API Key、私钥、邮箱、手机号等敏感值进行占位替换；福利或明确标注记录数据的分组除外，使用前请查看分组说明。

| 能力 | 说明 |
| --- | --- |
| 🔀 **三协议统一入口** | OpenAI、Anthropic、Gemini 协议共用一个网关 |
| 🔑 **一把 Key** | 统一管理模型、分组、额度与撤销 |
| 🛡️ **敏感信息脱敏** | 默认在请求发往上游前替换敏感值 |
| ♻️ **多上游故障转移** | 上游断线、报错或超时时自动尝试切换 |
| 📊 **透明用量** | Token、费用、耗时与错误均可核对 |
| 👥 **团队治理** | 成员额度、团队 Key、预算、账本与审计 |

## 🚀 快速接入

### OpenAI 兼容协议

```text
Base URL: https://hkbgp.olithm.com/v1
Authorization: Bearer sk-你的密钥
```

```bash
curl https://hkbgp.olithm.com/v1/chat/completions \
  -H "Authorization: Bearer sk-你的密钥" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "模型ID",
    "messages": [
      {"role": "user", "content": "你好，请简单介绍一下你自己。"}
    ]
  }'
```

Python 示例：

```python
from openai import OpenAI

client = OpenAI(
    base_url="https://hkbgp.olithm.com/v1",
    api_key="sk-你的密钥",
)

response = client.chat.completions.create(
    model="模型ID",
    messages=[{"role": "user", "content": "你好"}],
)

print(response.choices[0].message.content)
```

### Anthropic 协议

```text
POST https://hkbgp.olithm.com/v1/messages
```

适用于 Claude Code 及其他使用 Anthropic Messages 事件流的客户端。

### Gemini 协议

```text
POST https://hkbgp.olithm.com/v1beta/models/{model}:generateContent
```

适用于 Gemini CLI 和 Google GenAI SDK；流式请求可按 Gemini 协议添加 `?alt=sse`。

| 协议 | 入口 | 典型客户端 |
| --- | --- | --- |
| OpenAI 兼容 | `https://hkbgp.olithm.com/v1` | Codex、OpenCode、OpenAI SDK |
| Anthropic Messages | `https://hkbgp.olithm.com/v1/messages` | Claude Code |
| Gemini | `https://hkbgp.olithm.com/v1beta` | Gemini CLI、Google GenAI SDK |

具体模型 ID、可用分组和实时价格请查看[模型广场](https://olithm.com/models)。旧节点 `hk.olithm.com` 已停用，请使用 `hkbgp.olithm.com`。

## 💳 计费方式

OlithmRouter 主要按实际用量计费：

```text
费用 =（输入 Token 费用 + 输出 Token 费用 + 缓存命中 Token 费用）× 分组倍率
```

部分图片、视频模型按次计费。账户余额、Key 额度、调用费用和错误记录均可在控制台查询。注册或绑定指定邮箱可能获得试用额度，金额与条件以注册页实时显示为准。

## 🎁 支付、发票与福利

- 支持的支付方式以付款页为准，常见方式包括支付宝、微信支付，以及 Waffo Pancake 提供的银行卡、Apple Pay、Google Pay 等。
- 官网说明充值由 Waffo 监管并开具正式发票，依法纳税；具体以官网和付款页说明为准。
- **邀请返现**：好友每次充值，邀请人可获得 10% 返现进入独立返现钱包；返现可转入账户余额，满 $50 可申请提现。每月返现排名前 5 名，次月返现比例翻倍至 20%。好友退款时，对应返现会扣回。
- **幸运抽奖**：每累计充值满 $1 获得 1 次抽奖机会，奖金直接进入账户余额；奖池与概率以抽奖页为准。
- **模型降智反馈**：发现模型明显变笨、答非所问、截断重复或代码质量下降，可提交分组、模型、时间和问题说明；核实属实后，平台会按规则处理该时段扣款并视情况给予奖励。

## 🤝 创作者赞助计划

OlithmRouter 为公开项目的创作者提供免费模型额度，**单个项目需在所在平台（GitHub 或 Gitee）获得 100 Star 以上**。在自己项目的 **GitHub 或 Gitee 仓库 README** 中，按统一格式展示 OlithmRouter 赞助商区块，即可申请——任一平台都可以，不要求两个平台都有；两个平台都有公开仓库的，两边都展示。区块只有三部分：`## ❤️ 赞助商` 标题、可点击的横幅图，以及以品牌名开头的赞助商介绍段。GitHub 使用居中的 HTML 图片链接，Gitee 使用纯 Markdown 图片链接。介绍段末尾还可以（非强制）附上你在[站内邀请页](https://olithm.com/invite)获取的邀请链接或邀请码，横幅的跳转链接也可以用该邀请链接代替。

- **创作者获得**：完成展示并通过核验后，发放免费模型额度；模型范围、额度、有效期以审核通知为准。
- **需要做什么**：先在项目所在平台（GitHub 或 Gitee）的 README 中，以「赞助商」区块展示 OlithmRouter（标题 + 可点击横幅 + 固定介绍段），再提交申请。
- **申请方式**：完成展示后，通过[站内客服](https://www.olithm.com/support)提交项目与已展示平台的 README 链接。

| 文档 | 内容 |
| --- | --- |
| [创作者赞助计划](CREATORS.md) | 申请条件（含 100 Star 要求）、赞助内容、展示要求、审核与终止规则 |
| [赞助商区块标准](SPONSOR-STANDARD.md) | 版式、固定文案、素材、链接规范与常见错误 |
| [Creator Kit](sponsor/README.md) | 可复制的 GitHub / Gitee 模板、完整示例与自检清单 |

## 🎯 适合谁

- 希望用一个入口调用多个模型的个人开发者
- 使用 Claude Code、Codex、Gemini CLI、OpenCode 的 AI 编程用户
- 需要统一管理成员额度、Key、预算和账单的团队
- 需要大用量、专属通道、容量规划或技术支持的企业用户
- 希望通过邀请返现分享 API 服务的用户

## 🧭 开始使用

<div align="center">
  <img src="assets/quick-start.svg" alt="OlithmRouter 三步快速开始" width="100%">
</div>


1. 前往[注册页面](https://www.olithm.com/register)创建账户。
2. 在[模型广场](https://olithm.com/models)选择模型与分组。
3. 在控制台创建 API Key，并设置合适的分组和额度。
4. 将工具或 SDK 的 Base URL 改为 `https://hkbgp.olithm.com/v1`。
5. 发起第一次调用，并在用量日志中核对结果。

## 🔗 相关链接

- 官网：<https://olithm.com/>
- 控制台：<https://www.olithm.com/>
- 模型广场：<https://olithm.com/models>
- API 文档：<https://olithm.com/docs>
- 企业方案：<https://olithm.com/enterprise>
- 邀请返现：<https://www.olithm.com/invite>
- 模型降智反馈：<https://www.olithm.com/degrade>
- 幸运抽奖：<https://www.olithm.com/lottery>
- 站内客服：<https://www.olithm.com/support>
- Telegram：<https://t.me/OLITHM>
- 服务条款：<https://olithm.com/terms>
- 隐私政策：<https://olithm.com/privacy>

## 🔐 安全提醒

请勿把 API Key 写进前端网页、公开仓库或聊天记录。建议通过环境变量或密钥管理服务保存；如怀疑泄露，请立即在控制台撤销并重新创建。

---

<div align="center">

### OlithmRouter — One key. Multiple models. One gateway.

[立即开始](https://www.olithm.com/register) · [查看模型](https://olithm.com/models) · [阅读文档](https://olithm.com/docs)

</div>
