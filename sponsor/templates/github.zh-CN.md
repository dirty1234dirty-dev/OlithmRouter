# GitHub 模板 · 简体中文

把下方整段复制到 README 的标题、徽章、一句话简介之后，正文第一节之前；先把 [../assets/](../assets/) 的 `banner.png` 复制到仓库的 `assets/sponsors/olithmrouter/`。

````markdown
## ❤️ 赞助商

<p align="center"><a href="{{OLITHM_LINK}}"><img src="assets/sponsors/olithmrouter/banner.png" alt="OlithmRouter" width="100%"></a></p>

**[OlithmRouter]({{OLITHM_LINK}})** —— 由 OLITHM 运营的统一 LLM API 中转网关，致力于为开发者提供统一、透明、省心的多模型接入体验。一个账号、一把 API Key、一个入口，即可调用 GPT、Claude、Gemini 等主流模型，无需为每个模型分别注册、充值或维护不同的接入方式；同一个网关支持 OpenAI 兼容、Anthropic Messages 与 Gemini 三种协议，适配 Claude Code、Codex、Gemini CLI、OpenCode 等 AI 编程工具，通常只需修改 Base URL 即可接入。同一模型可连接多个上游，在上游断线、报错或超时时自动尝试切换；请求默认对 API Key、私钥、邮箱、手机号等敏感信息脱敏（福利或明确标注记录数据的分组除外），调用用量、费用与耗时可在控制台逐条核对。无论是日常开发、团队协作还是企业生产环境，都能在一个控制台里管理 Key、分组、额度与账单。
````

## 可改的地方（其余保持原样）

- 两处 `{{OLITHM_LINK}}`：换成项目专属链接，如 `https://olithm.com/?utm_source=github&utm_medium=sponsor&utm_campaign=creator-demo`。申请前 `campaign` 先用项目名或仓库名的小写形式，审核通知确认后如有不同再替换。
- 横幅跳转链接：可换成你在 https://olithm.com/invite 获取的本人邀请链接；名称链接仍保留项目专属链接。
- 介绍段末尾（非强制）：可加一句 `邀请链接：[你的邀请链接](你的邀请链接)` 或 `邀请码：你的邀请码`；不展示不影响审核。

完整示例见 [../examples/github-zh-CN/README.md](../examples/github-zh-CN/README.md)，规则见 [SPONSOR-STANDARD.md](../../SPONSOR-STANDARD.md)。
