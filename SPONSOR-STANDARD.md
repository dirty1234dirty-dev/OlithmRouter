# OlithmRouter 赞助商区块标准（v2.0）

> 适用对象：参与 [OlithmRouter 创作者赞助计划](CREATORS.md) 的 GitHub 与 Gitee 仓库 README。
> 版式参考：[Wei-Shaw/sub2api](https://github.com/Wei-Shaw/sub2api) README 的 `## ❤️ 赞助商` 区块——标题、可点击横幅、赞助商介绍段，只此三部分。

本标准让每个创作者仓库中的 OlithmRouter 赞助展示**看起来一致、读得懂、可核验**：固定一个二级标题、一张可点击的官方横幅、一段以品牌名开头的固定介绍。区块内不再放折叠容器、赞助咨询行、专属福利段、分隔线或其他赞助商表格。

## 1. 标准区块由什么组成

标准区块**只有三部分**，按顺序出现：

| 顺序 | 组成部分 | 说明 |
| --- | --- | --- |
| 1 | 标题 `## ❤️ 赞助商` / `## ❤️ Sponsors` | 二级标题，保留「赞助商 / Sponsors」字样 |
| 2 | 可点击横幅图 | 点击横幅打开项目专属链接；GitHub 用 `<picture>` 切换深浅色，Gitee 用纯 Markdown 图片链接 |
| 3 | 赞助商介绍段 | 以 `**[OlithmRouter](链接)**` 开头的固定段落，见第 3 节 |

区块内**不得**添加 `<details>`、`<summary>`、分隔线、「想成为赞助商？」咨询行、「🎁 专属福利」段、其他赞助商表格或任何额外说明。整块默认直接显示。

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
3. **三部分固定**：只保留标题、可点击横幅、赞助商介绍段，顺序不变，不多不少。
4. **默认可见**：GitHub 与 Gitee 都直接显示区块，不使用折叠容器。
5. **固定文案不改写**：介绍段使用第 3 节的固定文案，只替换 `{{OLITHM_LINK}}`；不得删改其中的事实、限定说明或链接指向，也不要在区块内另加宣传语、福利说明或额度承诺。
6. **链接统一**：横幅与名称两处的 OlithmRouter 链接必须完全一致，均为项目专属链接（见第 5 节）。
7. **素材本地化**：把官方横幅 PNG 提交到创作者仓库的 `assets/sponsors/olithmrouter/`，使用相对路径引用。不要热链 `raw.githubusercontent.com`，不要外链其他图床。
8. **明确披露**：标题与介绍要让读者看出这是赞助内容；不得用「官方推荐」「官方合作伙伴」「认证」等表述暗示 OlithmRouter 为项目背书。
9. **保留期**：自额度发放起至少 30 天；到期未续期或计划终止后 7 天内移除。
10. **不伪造**：不得伪造展示截图、仓库状态、Star 数或受众数据；不得加入未经 OlithmRouter 确认的额度、折扣、收益承诺，也不要写「30+ 模型」「毫秒级切换」「不降智」等官方未确认的宣传语。

## 3. 固定文案

以下文字中，只需把 `{{OLITHM_LINK}}` 替换为实际分配的项目专属链接（横幅与名称链接各替换一次）；其余文字、标点与加粗按原样保留。

### 3.1 简体中文

```markdown
**[OlithmRouter]({{OLITHM_LINK}})** —— 由 OLITHM 运营的统一 LLM API 中转网关，致力于为开发者提供统一、透明、省心的多模型接入体验。一个账号、一把 API Key、一个入口，即可调用 GPT、Claude、Gemini 等主流模型，无需为每个模型分别注册、充值或维护不同的接入方式；同一个网关支持 OpenAI 兼容、Anthropic Messages 与 Gemini 三种协议，适配 Claude Code、Codex、Gemini CLI、OpenCode 等 AI 编程工具，通常只需修改 Base URL 即可接入。同一模型可连接多个上游，在上游断线、报错或超时时自动尝试切换；请求默认对 API Key、私钥、邮箱、手机号等敏感信息脱敏（福利或明确标注记录数据的分组除外），调用用量、费用与耗时可在控制台逐条核对。无论是日常开发、团队协作还是企业生产环境，都能在一个控制台里管理 Key、分组、额度与账单。
```

### 3.2 English

```markdown
**[OlithmRouter]({{OLITHM_LINK}})** — a unified LLM API gateway operated by OLITHM, built to give developers a clear and hassle-free way to use leading models from one account. With one account, one API key, and one gateway, you can call models such as GPT, Claude, and Gemini without registering, topping up, and maintaining a separate integration for each provider. The same gateway supports OpenAI-compatible, Anthropic Messages, and Gemini protocols and works with AI coding tools such as Claude Code, Codex, Gemini CLI, and OpenCode, usually with nothing more than a Base URL change. A model can be connected to multiple upstreams, with automatic attempts to switch when an upstream disconnects, returns an error, or times out; API keys, private keys, email addresses, phone numbers, and other sensitive values are masked by default, except in welfare groups or groups explicitly marked as recording data. Usage, cost, and latency can be checked request by request in the console, and keys, groups, quotas, and billing can be managed in one place for individual development, team collaboration, or enterprise production.
```

> 说明：固定文案只陈述 OlithmRouter 已确认的功能（三种协议、多上游故障切换、默认敏感信息脱敏、用量与费用核对等）。其中的限定语「福利或明确标注记录数据的分组除外」「通常只需修改 Base URL」必须保留，不能删减成绝对化说法；额度金额、模型数量、切换速度等未确认信息一律不写进区块。

## 4. 素材规范

创作者把 [sponsor/assets/](sponsor/assets/) 中的图片复制到**自己仓库**的下列位置：

```text
assets/sponsors/olithmrouter/
├── banner-light.png   # 浅色 / 默认横幅，1600 × 340；GitHub 与 Gitee 都使用（必需）
├── banner-dark.png    # 深色横幅，1600 × 340；仅 GitHub 深浅色切换使用（GitHub 必需）
└── logo.png           # 方形标志，128 × 128；可选，标准区块不使用
```

| 素材 | 规格 | 用途 |
| --- | --- | --- |
| `banner-light.png` | 1600 × 340 PNG | GitHub 的默认横幅；Gitee 的唯一横幅 |
| `banner-dark.png` | 1600 × 340 PNG | GitHub `<picture>` 在深色模式下的横幅 |
| `logo.png` | 128 × 128 PNG | 可选；标准区块不使用，其他页面需要方形标志时再用 |

- 至少提交 `banner-light.png`；GitHub 版还需要 `banner-dark.png`。`logo.png` 可选。
- 素材只能从本仓库的 [sponsor/assets/](sponsor/assets/) 复制，不要截图、重绘、换色、裁剪文字或添加自己的水印。
- Markdown 中统一使用相对路径 `assets/sponsors/olithmrouter/...`，确保 GitHub 与 Gitee 都能加载。
- GitHub 横幅的 `alt` 统一为 `OlithmRouter`；Gitee 横幅的 `alt` 用 `OlithmRouter — 统一 LLM API 中转网关`（英文版用 `OlithmRouter — unified LLM API gateway`）。

## 5. 链接与 UTM 规范

OlithmRouter 在审核通过时为每个项目分配 campaign 标识，并给出两个平台的专属链接：

| 平台 | 标准链接 |
| --- | --- |
| GitHub | `https://olithm.com/?utm_source=github&utm_medium=sponsor&utm_campaign={{CAMPAIGN}}` |
| Gitee | `https://olithm.com/?utm_source=gitee&utm_medium=sponsor&utm_campaign={{CAMPAIGN}}` |

- `{{CAMPAIGN}}`：由 OlithmRouter 分配，建议使用小写项目名或仓库名（如 `creator-demo`），只含小写字母、数字与连字符。
- 如果审核通知提供了专属短链或专属注册链接，以通知中的链接为准，不要自行拼接 UTM。
- 同一平台同一 README 中，横幅与名称两处 OlithmRouter 链接必须逐字一致。
- 不要把链接换成 `https://olithm.com/` 裸链或个人普通邀请链接；这会导致项目无法核验。
- 不要使用短链平台隐藏最终地址，不要加其他推广参数。

## 6. GitHub 版与 Gitee 版

### 6.1 GitHub 版

横幅用 `<p align="center">` 居中，内部用 `<picture>` 按 GitHub 深浅色主题切换 `banner-dark.png` / `banner-light.png`：

```markdown
## ❤️ 赞助商

<p align="center"><a href="{{OLITHM_LINK}}"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/sponsors/olithmrouter/banner-dark.png"><img src="assets/sponsors/olithmrouter/banner-light.png" alt="OlithmRouter" width="100%"></picture></a></p>

**[OlithmRouter]({{OLITHM_LINK}})** —— 由 OLITHM 运营的统一 LLM API 中转网关……
```

### 6.2 Gitee 版

Gitee 只使用纯 Markdown，不依赖 `<details>`、`<picture>`、HTML 表格或外部图床：

```markdown
## ❤️ 赞助商

[![OlithmRouter — 统一 LLM API 中转网关](assets/sponsors/olithmrouter/banner-light.png)]({{OLITHM_LINK}})

**[OlithmRouter]({{OLITHM_LINK}})** —— 由 OLITHM 运营的统一 LLM API 中转网关……
```

### 6.3 差异对照

| 项目 | GitHub 版 | Gitee 版 |
| --- | --- | --- |
| 模板文件 | [templates/github.zh-CN.md](sponsor/templates/github.zh-CN.md) / [github.en.md](sponsor/templates/github.en.md) | [templates/gitee.zh-CN.md](sponsor/templates/gitee.zh-CN.md) / [gitee.en.md](sponsor/templates/gitee.en.md) |
| 标题 | `## ❤️ 赞助商` / `## ❤️ Sponsors` | 同左 |
| 横幅写法 | `<p align="center">` + `<picture>` 切换深浅色 | `[![...](banner-light.png)](专属链接)` |
| 需要的素材 | `banner-light.png`、`banner-dark.png` | `banner-light.png` |
| 图片路径 | `assets/sponsors/olithmrouter/...` | `assets/sponsors/olithmrouter/...` |
| 外链限制 | 不使用第三方图床 | 不使用 `raw.githubusercontent.com` 或第三方图床 |

> Gitee 采用保守的纯 Markdown 版本，不依赖 `<details>`、`<picture>` 或复杂 HTML 是否被支持；即使 Gitee 后续支持更多标签，也保持这个兼容版。

## 7. 自检清单

复制标准区块后，在提交前逐项确认：

- [ ] GitHub 与 Gitee 两个平台的对应仓库 README 都已加入，且都在标题/简介之后、正文第一节之前
- [ ] 中文 README 使用简体中文版，英文 README 使用英文版；双语仓库两边齐全
- [ ] 标题是 `## ❤️ 赞助商` 或 `## ❤️ Sponsors`
- [ ] 区块只有三部分：标题、可点击横幅、介绍段；没有 `<details>`、`<summary>`、咨询行、`🎁 专属福利`、其他赞助商表格或分隔线
- [ ] 所有 `{{...}}` 占位符都已替换，全文搜索不到 `{{`
- [ ] GitHub 版用 `<picture>` 切换深浅色横幅；Gitee 版是纯 Markdown 图片链接，没有 `<details>`、`<picture>`、`raw.githubusercontent.com`
- [ ] 横幅已提交到 `assets/sponsors/olithmrouter/`，在 GitHub 与 Gitee 的仓库页面都能正常显示
- [ ] 横幅与名称两处链接完全一致，UTM 的 `utm_source` 与平台一致（`github` / `gitee`）
- [ ] 固定文案完整保留，没有被改写、删减或夸大
- [ ] README 顶部能明确看出「赞助商 / Sponsors」字样，没有「官方推荐」「官方认证」等误导说法
- [ ] 已记录展示保留期（至少 30 天）与到期时间

## 8. 常见错误

| 错误做法 | 为什么不行 | 正确做法 |
| --- | --- | --- |
| 在区块里加 `<details>`、咨询行、`🎁 专属福利` 或其他赞助商表格 | 标准区块固定为三部分，额外内容会造成版式不一致 | 只保留标题、横幅、介绍段 |
| 写「30+ 模型」「毫秒级切换」「不降智」等宣传语 | 不是 OlithmRouter 已确认的说法 | 保留固定文案，不自行添加 |
| 删掉「福利或明确标注记录数据的分组除外」等限定语 | 把有条件的说明改成了绝对化承诺 | 固定文案按原样保留 |
| 只放 GitHub，不放 Gitee | 未满足双平台要求 | 两个平台都放；Gitee 用纯 Markdown 兼容版 |
| 放在 README 最底部或单独的 `SPONSORS.md` | 首页不可见，不符合位置要求 | 放在标题/简介之后、正文第一节之前 |
| Gitee 使用 `raw.githubusercontent.com` 图片或 HTML 标签 | 可能加载失败或被限制 | 素材提交到仓库，用相对路径 + 纯 Markdown |
| 缺少 `banner-dark.png`（GitHub） | 深色模式下横幅可能裂图 | 两张横幅都提交到 `assets/sponsors/olithmrouter/` |
| 把专属链接换成 `https://olithm.com/` | 无法核对项目归属 | 使用审核通知中分配的专属链接 |
| 横幅与名称链接不一致，或 `utm_source` 写错平台 | 无法核对点击来源 | 两处逐字一致，GitHub 用 `github`、Gitee 用 `gitee` |
| 标题改成「合作伙伴」或「友情链接」 | 隐藏赞助关系，违反披露要求 | 标题保留「赞助商 / Sponsors」 |
| 只贴文字没提交横幅图片 | 图片裂开，版式不完整 | 把横幅 PNG 一并提交到 `assets/sponsors/olithmrouter/` |

## 9. 文件清单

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
