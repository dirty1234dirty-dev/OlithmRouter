# Gitee 模板 · 简体中文

Gitee 版只使用纯 Markdown：不依赖 `<details>`、`<picture>`、HTML 表格或外部图床。复制下方整段到中文 README 的标题、徽章、一句话简介之后，正文第一节之前；先把 [../assets/](../assets/) 中的 `banner.png` 复制到 `assets/sponsors/olithmrouter/`（`logo.png` 可选，标准区块不使用），再把两处 `{{OLITHM_LINK}}` 换成项目专属链接（申请前先用项目名或仓库名的小写形式，审核通知确认后以通知为准）。

````markdown
<!--
  OlithmRouter 创作者赞助计划 · Gitee 简体中文模板（纯 Markdown）
  使用前：
  1. 将 sponsor/assets/ 下的 banner.png 复制到本仓库 assets/sponsors/olithmrouter/（logo.png 可选，标准区块不使用）
  2. 把 OLITHM_LINK 占位符（横幅与名称共 2 处）替换为项目专属链接（utm_source=gitee）；申请前先用项目名或仓库名的小写形式，审核通知确认后如有不同以通知为准
  3. 名称链接始终保留项目专属链接；横幅链接默认相同，也可以替换为你在 https://olithm.com/invite 获取的本人邀请链接
  4. 区块只保留标题、可点击横幅、赞助商介绍三部分，不要添加折叠容器、咨询行、专属福利段或其他赞助商表格
  5. 可选：在介绍段末尾追加一句邀请链接或邀请码，例如 邀请链接：[你的邀请链接](你的邀请链接) 或 邀请码：你的邀请码；不展示也不影响审核，详见 SPONSOR-STANDARD 第 5.2 节
  6. 把本区块放在 README 标题、徽章、一句话简介之后，正文第一节之前
  7. 提交前确认没有残留占位符，并删除本注释
  标准：SPONSOR-STANDARD.md
-->

## ❤️ 赞助商

[![OlithmRouter — 统一 LLM API 中转网关](assets/sponsors/olithmrouter/banner.png)]({{OLITHM_LINK}})

**[OlithmRouter]({{OLITHM_LINK}})** —— 由 OLITHM 运营的统一 LLM API 中转网关，致力于为开发者提供统一、透明、省心的多模型接入体验。一个账号、一把 API Key、一个入口，即可调用 GPT、Claude、Gemini 等主流模型，无需为每个模型分别注册、充值或维护不同的接入方式；同一个网关支持 OpenAI 兼容、Anthropic Messages 与 Gemini 三种协议，适配 Claude Code、Codex、Gemini CLI、OpenCode 等 AI 编程工具，通常只需修改 Base URL 即可接入。同一模型可连接多个上游，在上游断线、报错或超时时自动尝试切换；请求默认对 API Key、私钥、邮箱、手机号等敏感信息脱敏（福利或明确标注记录数据的分组除外），调用用量、费用与耗时可在控制台逐条核对。无论是日常开发、团队协作还是企业生产环境，都能在一个控制台里管理 Key、分组、额度与账单。
````

## 占位符

| 占位符 | 替换为 | 是否必需 |
| --- | --- | --- |
| `{{OLITHM_LINK}}` | 项目专属链接，如 `https://olithm.com/?utm_source=gitee&utm_medium=sponsor&utm_campaign=creator-demo`；申请前 `campaign` 先用项目名或仓库名的小写形式，审核通知确认后以通知为准 | 必需，出现 2 次（横幅、名称）都要替换 |

区块内不保留其他占位符。横幅链接可换成你在 https://olithm.com/invite 获取的本人邀请链接；介绍段末尾可（非强制）附一句邀请链接或邀请码，详见 [SPONSOR-STANDARD.md](../../SPONSOR-STANDARD.md) 第 5.2 节。

完整可预览示例见 [../examples/gitee-zh-CN/README.md](../examples/gitee-zh-CN/README.md)。
