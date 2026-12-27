# OlithmRouter 赞助商区块标准（v1.0）

> 适用对象：参与 [OlithmRouter 创作者赞助计划](CREATORS.md) 的 GitHub 与 Gitee 仓库 README。
> 版式参考：[Wei-Shaw/sub2api](https://github.com/Wei-Shaw/sub2api) README 的 `## ❤️ Sponsors` 区块，并针对 GitHub 与 Gitee 的渲染差异做了兼容处理。

本标准的目的是让每个创作者仓库中的 OlithmRouter 赞助展示**看起来一致、读得懂、可核验**：主赞助商固定在区块顶部，用横幅 + 官方介绍 + 专属福利呈现；其他赞助商放在下方表格中；标题与措辞必须明确标示「赞助商」。

## 1. 标准区块由什么组成

| 顺序 | 组成部分 | 是否必需 | 说明 |
| --- | --- | --- | --- |
| 1 | 标题 `## ❤️ 赞助商` / `## ❤️ Sponsors` | 必需 | 使用二级标题，保留「赞助商 / Sponsors」字样 |
| 2 | 赞助咨询行 `> [想成为赞助商？](...)` | 可选 | 由创作者决定是否招募其他赞助商；链接不能是 OlithmRouter 专属链接 |
| 3 | 展开容器 `<details open>`（仅 GitHub） | GitHub 必需 | 默认展开；Gitee 版不使用该标签 |
| 4 | 主赞助商横幅 | 必需 | 链接到项目专属链接，官方素材 |
| 5 | 主赞助商固定介绍 + 专属福利 | 必需 | 使用下方固定文案，不改事实性表述 |
| 6 | 分隔线 `---` 与其他赞助商表格 | 可选 | 只在确有其他赞助商时保留；没有则整段删除 |

### 1.1 在 README 中的位置

赞助商区块放在标题、徽章、一句话简介之后，正文第一节之前：

```markdown
# 项目名

[徽章]
一句话简介 / Project tagline

## ❤️ 赞助商
（标准赞助商区块）

## 项目简介
（正文从这里开始）
```

不要放在文末，不要只放在 `SPONSORS.md`，不要把标题改成「友情链接」「合作伙伴」「媒体推荐」。

## 2. 必须遵守的规则

1. **双平台一致**：GitHub 与 Gitee 的同一项目仓库都要按本标准展示，不能只放一个平台。
2. **语言匹配**：中文 README 用简体中文版，英文 README 用英文版；双语仓库两边都要放。
3. **主赞助商唯一**：OlithmRouter 固定为该区块的主赞助商。其他赞助商只能出现在下方表格中，不能与 OlithmRouter 并列争抢主位。
4. **默认可见**：GitHub 版使用 `<details open>`；Gitee 版直接展示，不折叠。
5. **固定文案不改写**：主赞助商的介绍与专属福利使用第 3 节的固定文案；不得删改其中的事实、福利条件说明或链接指向。
6. **链接统一**：横幅、名称、专属福利三处的 OlithmRouter 链接必须完全一致，均为项目专属链接（见第 5 节）。
7. **素材本地化**：三张官方 PNG 素材提交到创作者仓库的 `assets/sponsors/olithmrouter/`，使用相对路径引用。不要热链 `raw.githubusercontent.com`，不要外链其他图床。
8. **明确披露**：标题与正文要让读者看出这是赞助内容；不得用「官方推荐」「官方合作伙伴」「认证」等表述暗示 OlithmRouter 为项目背书。
9. **保留期**：自额度发放起至少 30 天；到期未续期或计划终止后 7 天内移除。
10. **不伪造**：不得伪造展示截图、仓库状态、Star 数或受众数据；不得在区块内加入未经 OlithmRouter 确认的返现、折扣或收益承诺。

## 3. 固定文案

以下文字中，只需把 `{{OLITHM_LINK}}` 替换为实际分配的项目专属链接；其余文字按原样保留。

### 3.1 简体中文

```markdown
**[OlithmRouter]({{OLITHM_LINK}})** 是 OLITHM 运营的统一 LLM API 中转网关：一个账号、一把 API Key、一个入口，即可调用 GPT、Claude、Gemini 等主流模型。同一个网关支持 OpenAI 兼容、Anthropic Messages 与 Gemini 三种协议，可接入 Claude Code、Codex、Gemini CLI、OpenCode 等工具；同一模型可连接多个上游，在上游断线、报错或超时时自动尝试切换，调用用量、费用与耗时可在控制台逐条核对。

🎁 **专属福利**：通过[本项目的专属链接]({{OLITHM_LINK}})注册，注册或绑定指定邮箱可能获得试用额度，金额与条件以注册页实时显示为准。
```

### 3.2 English

```markdown
**[OlithmRouter]({{OLITHM_LINK}})** is a unified LLM API gateway operated by OLITHM: one account, one API key, and one gateway for leading models such as GPT, Claude, and Gemini. The same gateway supports OpenAI-compatible, Anthropic Messages, and Gemini protocols, and works with tools such as Claude Code, Codex, Gemini CLI, and OpenCode. A model can be connected to multiple upstreams, with automatic attempts to switch when an upstream disconnects, returns an error, or times out; usage, cost, and latency can be checked request by request in the console.

🎁 **Exclusive offer**: Sign up through [this project's exclusive link]({{OLITHM_LINK}}). Trial credit may be available when you register or bind an eligible email address; the amount and conditions shown on the registration page prevail.
```

> 说明：注册试用额度的金额与条件由 OlithmRouter 官网实时决定，所以固定文案不写死具体金额；创作者也不应自行添加「注册必得 XX 美元」等说法。

## 4. 素材规范

创作者把 [sponsor/assets/](sponsor/assets/) 中的三张图片复制到**自己仓库**的下列位置：

```text
assets/sponsors/olithmrouter/
├── banner-light.png   # 浅色 / 默认横幅，1600 × 340
├── banner-dark.png    # 深色横幅，1600 × 340，仅 GitHub 版使用
└── logo.png           # 方形容器标志，128 × 128，用于表格或其他列表
```

| 素材 | 规格 | 用途 |
| --- | --- | --- |
| `banner-light.png` | 1600 × 340 PNG | GitHub 的默认横幅；Gitee 的唯一横幅 |
| `banner-dark.png` | 1600 × 340 PNG | GitHub `<picture>` 在深色模式下的横幅 |
| `logo.png` | 128 × 128 PNG | 需要方形标志时使用；官方标志原图为 128 px，不建议放大到 150 px 以上 |

- 素材只能从本仓库的 [sponsor/assets/](sponsor/assets/) 复制，不要截图、重绘、换色、裁剪文字或添加自己的水印。
- Markdown 中统一使用相对路径 `assets/sponsors/olithmrouter/...`，确保 GitHub 与 Gitee 都能加载。
- 图片 `alt` 文本统一为 `OlithmRouter`（可加简短中文说明，但不要写成其他品牌名）。

## 5. 链接与 UTM 规范

OlithmRouter 在审核通过时为每个项目分配 campaign 标识，并给出两个平台的专属链接：

| 平台 | 标准链接 |
| --- | --- |
| GitHub | `https://olithm.com/?utm_source=github&utm_medium=sponsor&utm_campaign={{CAMPAIGN}}` |
| Gitee | `https://olithm.com/?utm_source=gitee&utm_medium=sponsor&utm_campaign={{CAMPAIGN}}` |

- `{{CAMPAIGN}}`：由 OlithmRouter 分配，建议使用小写项目名或仓库名（如 `creator-demo`），只含小写字母、数字与连字符。
- 如果审核通知提供了专属短链或专属注册链接，以通知中的链接为准，不要自行拼接 UTM。
- 同一平台同一 README 中，横幅、名称、专属福利所有 OlithmRouter 链接必须逐字一致。
- 不要把链接换成 `https://olithm.com/` 裸链或个人普通邀请链接；这会导致项目无法核验。
- 不要使用短链平台隐藏最终地址，不要加其他推广参数。

## 6. 多赞助商表格规范

sub2api README 的表格用于在主赞助商下方列出其他赞助商。OlithmRouter 创作者仓库同样支持这种做法，但必须满足：

- 只有确实存在其他赞助商时才保留表格；没有就整段删除，不要留空表格或编造赞助商。
- 每个赞助商一行，第一列是标志（建议宽 150 px 以内），第二列是名称、真实介绍与链接。
- 所有其他赞助商必须明确是赞助商，不得使用「官方推荐」「最佳」等无法核实的表述。
- 不得把 OlithmRouter 从主赞助商横幅移到该表格中；表格只是附加展示。

**GitHub 版（HTML 表格，与 sub2api 一致）：**

```html
<table>
<tr>
<td width="180"><a href="{{SPONSOR_B_LINK}}"><img src="assets/sponsors/{{SPONSOR_B_SLUG}}/logo.png" alt="{{SPONSOR_B_NAME}}" width="150"></a></td>
<td><a href="{{SPONSOR_B_LINK}}">{{SPONSOR_B_NAME}}</a> — {{SPONSOR_B_DESC}}</td>
</tr>
</table>
```

**Gitee 版（Markdown 表格）：**

```markdown
| 赞助商 | 介绍 |
| --- | --- |
| [![{{SPONSOR_B_NAME}}](assets/sponsors/{{SPONSOR_B_SLUG}}/logo.png)]({{SPONSOR_B_LINK}}) | [{{SPONSOR_B_NAME}}]({{SPONSOR_B_LINK}}) — {{SPONSOR_B_DESC}} |
```

## 7. GitHub 版与 Gitee 版的差异

| 项目 | GitHub 版 | Gitee 版 |
| --- | --- | --- |
| 模板文件 | [templates/github.zh-CN.md](sponsor/templates/github.zh-CN.md) / [github.en.md](sponsor/templates/github.en.md) | [templates/gitee.zh-CN.md](sponsor/templates/gitee.zh-CN.md) / [gitee.en.md](sponsor/templates/gitee.en.md) |
| 折叠容器 | `<details open>` + `<summary>` | 不使用，直接显示 |
| 深浅色横幅 | `<picture>` 切换 `banner-dark.png` / `banner-light.png` | 只使用 `banner-light.png` 的 Markdown 图片 |
| 主赞助商横幅 | 居中 HTML `<p align="center">` + 图片 | `[![OlithmRouter](...)](专属链接)` |
| 其他赞助商 | HTML `<table>`，`<td width="180">` 标志列 | Markdown 表格 |
| 图片路径 | `assets/sponsors/olithmrouter/...` | `assets/sponsors/olithmrouter/...` |
| 外链限制 | 无额外限制 | 不使用 `raw.githubusercontent.com` 或第三方图床 |

> Gitee 采用保守的纯 Markdown 版本，不依赖 `<details>`、`<picture>` 或复杂 HTML 是否被支持；即使 Gitee 后续支持更多标签，也保持这个兼容版，避免两个平台维护两套复杂模板。

## 8. 自检清单

复制标准区块后，在提交前逐项确认：

- [ ] GitHub 与 Gitee 两个平台的对应仓库 README 都已加入，且都在标题/简介之后、正文第一节之前
- [ ] 中文 README 使用简体中文版，英文 README 使用英文版；双语仓库两边齐全
- [ ] 标题是 `## ❤️ 赞助商` 或 `## ❤️ Sponsors`
- [ ] 模板中的所有 `{{...}}` 占位符都已替换，全文搜索不到 `{{`
- [ ] GitHub 版有 `<details open>` 与 `<summary>`；Gitee 版没有 `<details>`、`<picture>`
- [ ] 三张图片已提交到 `assets/sponsors/olithmrouter/`，在 GitHub 与 Gitee 的仓库页面都能正常显示
- [ ] 横幅、名称、专属福利三处链接完全一致，UTM 的 `utm_source` 与平台一致（`github` / `gitee`）
- [ ] 固定文案中的 OlithmRouter 介绍与专属福利没有被改写、删减或夸大
- [ ] 如保留其他赞助商，均为真实赞助商且未遮挡、替代或混淆主赞助商
- [ ] README 顶部能明确看出「赞助商」字样，没有「官方推荐」「官方认证」等误导说法
- [ ] 已记录展示保留期（至少 30 天）与到期时间

## 9. 常见错误

| 错误做法 | 为什么不行 | 正确做法 |
| --- | --- | --- |
| 只放 GitHub，不放 Gitee | 未满足双平台要求 | 两个平台都放；Gitee 用纯 Markdown 兼容版 |
| 放在 README 最底部或单独的 `SPONSORS.md` | 首页不可见，不符合位置要求 | 放在标题/简介之后、正文第一节之前 |
| GitHub 写成 `<details>`（没有 `open`） | 默认折叠，读者看不到 | 写成 `<details open>` |
| Gitee 使用 `raw.githubusercontent.com` 图片 | 可能加载失败或被限制 | 素材提交到仓库，用相对路径 |
| 把专属链接换成 `https://olithm.com/` | 无法核对项目归属 | 使用审核通知中分配的专属链接 |
| 写「注册必得 20 美元」「永久免费」 | 与官方实时规则不符，属于未确认承诺 | 保留固定文案，不写死金额 |
| 标题改成「合作伙伴」或「友情链接」 | 隐藏赞助关系，违反披露要求 | 标题保留「赞助商 / Sponsors」 |
| 把 OlithmRouter 降级到其他赞助商表格里 | 不符合主赞助商要求 | OlithmRouter 保持横幅主位，其他赞助商放表格 |
| 只写标准区块但没提交素材 | 图片裂开，版式不完整 | 把三张 PNG 一并提交到 `assets/sponsors/olithmrouter/` |

## 10. 文件清单

| 文件 | 说明 |
| --- | --- |
| [sponsor/templates/github.zh-CN.md](sponsor/templates/github.zh-CN.md) | GitHub 简体中文模板（含占位符） |
| [sponsor/templates/github.en.md](sponsor/templates/github.en.md) | GitHub 英文模板 |
| [sponsor/templates/gitee.zh-CN.md](sponsor/templates/gitee.zh-CN.md) | Gitee 简体中文模板（纯 Markdown） |
| [sponsor/templates/gitee.en.md](sponsor/templates/gitee.en.md) | Gitee 英文模板（纯 Markdown） |
| [sponsor/examples/](sponsor/examples/) | 四个可直接预览的完整 README 示例（GitHub/Gitee × 中/英） |
| [sponsor/README.md](sponsor/README.md) | 素材清单、四步接入与交付检查 |
| [CREATORS.md](CREATORS.md) | 创作者赞助计划规则 |

English version: [SPONSOR-STANDARD.en.md](SPONSOR-STANDARD.en.md)