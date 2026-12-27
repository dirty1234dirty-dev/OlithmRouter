# GitHub 模板 · 简体中文

复制下方整段到中文 README 的标题、徽章、一句话简介之后，正文第一节之前。使用前先把 [../assets/](../assets/) 中的三张图片复制到你的仓库 `assets/sponsors/olithmrouter/`，并把所有 `{{...}}` 占位符换成实际内容。

````markdown
<!--
  OlithmRouter 创作者赞助计划 · GitHub 简体中文模板
  使用前：
  1. 将 sponsor/assets/ 下的 banner-light.png、banner-dark.png、logo.png 复制到本仓库 assets/sponsors/olithmrouter/
  2. 把 {{OLITHM_LINK}} 替换为审核通知中的 GitHub 项目专属链接（utm_source=github）
  3. 按需处理 {{SPONSOR_CONTACT}} 与其他赞助商表格；没有其他赞助商时，删除「可选」表格整段
  4. 把本区块放在 README 标题、徽章、一句话简介之后，正文第一节之前
  5. 提交前全文搜索「{{」，确认没有残留占位符，并删除本注释
  标准：SPONSOR-STANDARD.md
-->

## ❤️ 赞助商

<!-- 可选：不招募其他赞助商时，删除下一行 -->
> [想成为赞助商？]({{SPONSOR_CONTACT}})

<details open>
<summary>点击收起</summary>

<p align="center"><a href="{{OLITHM_LINK}}"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/sponsors/olithmrouter/banner-dark.png"><img src="assets/sponsors/olithmrouter/banner-light.png" alt="OlithmRouter" width="100%"></picture></a></p>

**[OlithmRouter]({{OLITHM_LINK}})** 是 OLITHM 运营的统一 LLM API 中转网关：一个账号、一把 API Key、一个入口，即可调用 GPT、Claude、Gemini 等主流模型。同一个网关支持 OpenAI 兼容、Anthropic Messages 与 Gemini 三种协议，可接入 Claude Code、Codex、Gemini CLI、OpenCode 等工具；同一模型可连接多个上游，在上游断线、报错或超时时自动尝试切换，调用用量、费用与耗时可在控制台逐条核对。

🎁 **专属福利**：通过[本项目的专属链接]({{OLITHM_LINK}})注册，注册或绑定指定邮箱可能获得试用额度，金额与条件以注册页实时显示为准。

---

<!-- 可选：以下是其他赞助商的表格示例。没有其他赞助商时，请把 <table> 到 </table> 整段删除。 -->
<table>
<tr>
<td width="180"><a href="{{SPONSOR_B_LINK}}"><img src="assets/sponsors/{{SPONSOR_B_SLUG}}/logo.png" alt="{{SPONSOR_B_NAME}}" width="150"></a></td>
<td><a href="{{SPONSOR_B_LINK}}">{{SPONSOR_B_NAME}}</a> — {{SPONSOR_B_DESC}}</td>
</tr>
</table>

</details>
````

## 占位符

| 占位符 | 替换为 | 是否必需 |
| --- | --- | --- |
| `{{OLITHM_LINK}}` | 审核通知中的 GitHub 项目专属链接，如 `https://olithm.com/?utm_source=github&utm_medium=sponsor&utm_campaign=creator-demo` | 必需，出现 3 次都要替换 |
| `{{SPONSOR_CONTACT}}` | 你的赞助咨询链接（Issue、邮箱或表单） | 可选；不招募其他赞助商就删除整行 |
| `{{SPONSOR_B_LINK}}` | 其他赞助商的链接 | 可选；只在保留表格时需要 |
| `{{SPONSOR_B_SLUG}}` | 其他赞助商素材目录名，素材放在 `assets/sponsors/<slug>/logo.png` | 可选 |
| `{{SPONSOR_B_NAME}}` | 其他赞助商名称 | 可选 |
| `{{SPONSOR_B_DESC}}` | 其他赞助商的真实介绍 | 可选 |

完整可预览示例见 [../examples/github-zh-CN/README.md](../examples/github-zh-CN/README.md)。