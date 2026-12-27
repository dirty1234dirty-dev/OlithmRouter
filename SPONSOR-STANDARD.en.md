# OlithmRouter Sponsor Block Standard (v2.0)

> Applies to GitHub and Gitee repository READMEs participating in the [OlithmRouter Creator Sponsorship Program](CREATORS.en.md).
> Layout reference: the `## ❤️ Sponsors` block in the [Wei-Shaw/sub2api](https://github.com/Wei-Shaw/sub2api) README — a heading, a clickable banner, and a sponsor description paragraph. Nothing else.

This standard keeps OlithmRouter sponsor displays across creator repositories **consistent, readable, and verifiable**: one fixed H2 heading, one clickable official banner, and one fixed paragraph that opens with the brand name. Do not add a collapsible container, a sponsor inquiry line, an exclusive-offer paragraph, a divider, or a table of additional sponsors.

## 1. What the standard block contains

The standard block has **exactly three parts**, in this order:

| Order | Component | Notes |
| --- | --- | --- |
| 1 | Heading `## ❤️ 赞助商` / `## ❤️ Sponsors` | Use an H2 heading and keep the word "赞助商" or "Sponsors" |
| 2 | Clickable banner image | Clicking the banner opens the project-specific link. GitHub uses `<picture>` to switch light/dark artwork; Gitee uses a plain-Markdown image link |
| 3 | Sponsor description paragraph | The fixed paragraph that starts with `**[OlithmRouter](link)**`, see section 3 |

Do **not** add `<details>`, `<summary>`, dividers, a "Want to appear here?" inquiry line, a `🎁 Exclusive offer` paragraph, a table of other sponsors, or any extra text. The whole block is shown directly.

### 1.1 Placement in the README

Place the sponsor block after the title, badges, and one-line intro, and before the first body section:

```markdown
# Project name

[badges]
One-line tagline

## ❤️ Sponsors
(standard sponsor block)

## Overview
(body starts here)
```

Do not put it at the end of the README, only in `SPONSORS.md`, or under a vague heading such as "Friends", "Partners", or "Media picks".

## 2. Mandatory rules

1. **Both platforms**: The same project must display the block on both GitHub and Gitee. One platform is not enough.
2. **Matching language**: Use the Simplified Chinese version in Chinese READMEs and the English version in English READMEs. Bilingual repositories need both.
3. **Exactly three parts**: Keep only the heading, the clickable banner, and the sponsor description paragraph, in that order. Do not add or remove parts.
4. **Visible by default**: Both GitHub and Gitee show the block directly, without a collapsible container.
5. **Fixed copy**: Use the fixed paragraph in section 3 and replace only `{{OLITHM_LINK}}`. Do not remove or alter factual statements, qualifiers, or link destinations, and do not add slogans, offer text, or credit promises inside the block.
6. **One link**: The banner link and the name link must both point to the same project-specific link (section 5).
7. **Local assets**: Commit the official banner PNG files to the creator repository under `assets/sponsors/olithmrouter/` and reference them with relative paths. Do not hotlink `raw.githubusercontent.com` or another image host.
8. **Clear disclosure**: The heading and paragraph must make sponsorship obvious. Do not imply that OlithmRouter endorses the project through "officially recommended", "official partner", or "certified" claims.
9. **Retention**: Keep the block for at least 30 days from credit issuance. Remove it within 7 days after expiry without renewal or after termination.
10. **No fabrication**: Do not forge screenshots, repository status, star counts, or audience data, and do not add credit, discount, or earnings claims not confirmed by OlithmRouter. Do not use unconfirmed slogans such as "30+ models", "millisecond failover", or "no degradation".

## 3. Fixed copy

Replace `{{OLITHM_LINK}}` with the assigned project-specific link (once in the banner link and once in the name link) and keep everything else, including punctuation and bold, exactly as written.

### 3.1 Simplified Chinese

```markdown
**[OlithmRouter]({{OLITHM_LINK}})** —— 由 OLITHM 运营的统一 LLM API 中转网关，致力于为开发者提供统一、透明、省心的多模型接入体验。一个账号、一把 API Key、一个入口，即可调用 GPT、Claude、Gemini 等主流模型，无需为每个模型分别注册、充值或维护不同的接入方式；同一个网关支持 OpenAI 兼容、Anthropic Messages 与 Gemini 三种协议，适配 Claude Code、Codex、Gemini CLI、OpenCode 等 AI 编程工具，通常只需修改 Base URL 即可接入。同一模型可连接多个上游，在上游断线、报错或超时时自动尝试切换；请求默认对 API Key、私钥、邮箱、手机号等敏感信息脱敏（福利或明确标注记录数据的分组除外），调用用量、费用与耗时可在控制台逐条核对。无论是日常开发、团队协作还是企业生产环境，都能在一个控制台里管理 Key、分组、额度与账单。
```

### 3.2 English

```markdown
**[OlithmRouter]({{OLITHM_LINK}})** — a unified LLM API gateway operated by OLITHM, built to give developers a clear and hassle-free way to use leading models from one account. With one account, one API key, and one gateway, you can call models such as GPT, Claude, and Gemini without registering, topping up, and maintaining a separate integration for each provider. The same gateway supports OpenAI-compatible, Anthropic Messages, and Gemini protocols and works with AI coding tools such as Claude Code, Codex, Gemini CLI, and OpenCode, usually with nothing more than a Base URL change. A model can be connected to multiple upstreams, with automatic attempts to switch when an upstream disconnects, returns an error, or times out; API keys, private keys, email addresses, phone numbers, and other sensitive values are masked by default, except in welfare groups or groups explicitly marked as recording data. Usage, cost, and latency can be checked request by request in the console, and keys, groups, quotas, and billing can be managed in one place for individual development, team collaboration, or enterprise production.
```

> The fixed copy states only confirmed OlithmRouter capabilities (three protocols, multi-upstream failover, default masking of sensitive data, per-request usage and cost in the console). Qualifiers such as "except in welfare groups or groups explicitly marked as recording data" and "usually with nothing more than a Base URL change" must be kept and must not be turned into absolute claims. Do not put credit amounts, model counts, or failover speed claims into the block.

## 4. Asset rules

Copy the images from [sponsor/assets/](sponsor/assets/) into the **creator's own repository** at:

```text
assets/sponsors/olithmrouter/
├── banner-light.png   # Light / default banner, 1600 × 340; used on GitHub and Gitee (required)
├── banner-dark.png    # Dark banner, 1600 × 340; GitHub dark mode only (required for GitHub)
└── logo.png           # Square mark, 128 × 128; optional, not used by the standard block
```

| Asset | Spec | Use |
| --- | --- | --- |
| `banner-light.png` | 1600 × 340 PNG | Default GitHub banner; the only banner on Gitee |
| `banner-dark.png` | 1600 × 340 PNG | Dark-mode banner in GitHub `<picture>` |
| `logo.png` | 128 × 128 PNG | Optional; not used in the standard block, only for other pages that need a square mark |

- Commit at least `banner-light.png`; the GitHub version also needs `banner-dark.png`. `logo.png` is optional.
- Copy assets only from [sponsor/assets/](sponsor/assets/) in this repository. Do not screenshot, redraw, recolor, crop text, or add your own watermark.
- Always use the relative path `assets/sponsors/olithmrouter/...` so both GitHub and Gitee can load the assets.
- Use `OlithmRouter` as the GitHub banner `alt` text; on Gitee use `OlithmRouter — 统一 LLM API 中转网关` (or `OlithmRouter — unified LLM API gateway` in the English version).

## 5. Link and UTM rules

On approval, OlithmRouter assigns each project a campaign ID and provides the project-specific link for each platform:

| Platform | Standard link |
| --- | --- |
| GitHub | `https://olithm.com/?utm_source=github&utm_medium=sponsor&utm_campaign={{CAMPAIGN}}` |
| Gitee | `https://olithm.com/?utm_source=gitee&utm_medium=sponsor&utm_campaign={{CAMPAIGN}}` |

- `{{CAMPAIGN}}` is assigned by OlithmRouter. A lowercase project or repository name (for example `creator-demo`) with only lowercase letters, digits, and hyphens is preferred.
- If the approval notice provides a dedicated short link or registration link, use that link as provided and do not append UTM parameters yourself.
- In the same README on one platform, the banner link and the name link must match exactly.
- Do not replace the link with the bare `https://olithm.com/` URL or a personal referral link; doing so makes the project impossible to verify.
- Do not hide the destination behind a URL shortener and do not add other referral parameters.

## 6. GitHub vs. Gitee

### 6.1 GitHub version

Center the banner with `<p align="center">` and use `<picture>` to switch between `banner-dark.png` and `banner-light.png` with GitHub's light/dark theme:

```markdown
## ❤️ Sponsors

<p align="center"><a href="{{OLITHM_LINK}}"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/sponsors/olithmrouter/banner-dark.png"><img src="assets/sponsors/olithmrouter/banner-light.png" alt="OlithmRouter" width="100%"></picture></a></p>

**[OlithmRouter]({{OLITHM_LINK}})** — a unified LLM API gateway operated by OLITHM……
```

### 6.2 Gitee version

Gitee uses plain Markdown only and does not rely on `<details>`, `<picture>`, HTML tables, or external image hosts:

```markdown
## ❤️ Sponsors

[![OlithmRouter — unified LLM API gateway](assets/sponsors/olithmrouter/banner-light.png)]({{OLITHM_LINK}})

**[OlithmRouter]({{OLITHM_LINK}})** — a unified LLM API gateway operated by OLITHM……
```

### 6.3 Side by side

| Item | GitHub version | Gitee version |
| --- | --- | --- |
| Template | [templates/github.zh-CN.md](sponsor/templates/github.zh-CN.md) / [github.en.md](sponsor/templates/github.en.md) | [templates/gitee.zh-CN.md](sponsor/templates/gitee.zh-CN.md) / [gitee.en.md](sponsor/templates/gitee.en.md) |
| Heading | `## ❤️ 赞助商` / `## ❤️ Sponsors` | Same |
| Banner markup | `<p align="center">` + `<picture>` light/dark switch | `[![...](banner-light.png)](project-specific link)` |
| Assets needed | `banner-light.png`, `banner-dark.png` | `banner-light.png` |
| Image path | `assets/sponsors/olithmrouter/...` | `assets/sponsors/olithmrouter/...` |
| External images | No third-party image hosts | No `raw.githubusercontent.com` or third-party image hosts |

> Gitee uses a conservative, plain-Markdown version that does not depend on whether `<details>`, `<picture>`, or complex HTML is supported. Even if Gitee adds support later, keep this compatible version.

## 7. Self-check

Before committing, confirm every item:

- [ ] Both GitHub and Gitee repositories show the block, after the title/intro and before the first body section
- [ ] Chinese READMEs use the Simplified Chinese version and English READMEs use the English version; bilingual repositories have both
- [ ] Heading is `## ❤️ 赞助商` or `## ❤️ Sponsors`
- [ ] The block has exactly three parts — heading, clickable banner, description paragraph — with no `<details>`, `<summary>`, inquiry line, `🎁 Exclusive offer`, other-sponsors table, or divider
- [ ] All `{{...}}` placeholders are replaced; searching the file for `{{` returns nothing
- [ ] GitHub uses `<picture>` for light/dark banners; Gitee uses a plain-Markdown image link with no `<details>`, `<picture>`, or `raw.githubusercontent.com`
- [ ] The banner is committed under `assets/sponsors/olithmrouter/` and loads on both the GitHub and Gitee repository pages
- [ ] Banner and name links match exactly; `utm_source` matches the platform (`github` / `gitee`)
- [ ] The fixed paragraph is complete and not rewritten, shortened, or exaggerated
- [ ] The heading makes sponsorship obvious; there are no misleading "officially recommended" or "certified" claims
- [ ] The retention period (at least 30 days) and expiry date are recorded

## 8. Common mistakes

| Mistake | Why it fails | Correct approach |
| --- | --- | --- |
| Adding `<details>`, an inquiry line, `🎁 Exclusive offer`, or an other-sponsors table | The standard block is exactly three parts; extras make layouts inconsistent | Keep only the heading, banner, and description paragraph |
| Writing slogans such as "30+ models", "millisecond failover", or "no degradation" | Not confirmed OlithmRouter claims | Keep the fixed copy and add nothing |
| Deleting qualifiers such as "except in welfare groups or groups explicitly marked as recording data" | Turns conditional statements into absolute promises | Keep the fixed copy as written |
| GitHub only, no Gitee | Fails the two-platform requirement | Add the block to both; use the plain-Markdown Gitee version |
| At the bottom of the README or in a separate `SPONSORS.md` | Not visible from the repository home page | Place it after the title/intro and before the first body section |
| `raw.githubusercontent.com` images or HTML tags on Gitee | May fail to load or be restricted | Commit assets to the repository and use relative paths with plain Markdown |
| Missing `banner-dark.png` on GitHub | The banner may break in dark mode | Commit both banners under `assets/sponsors/olithmrouter/` |
| Replacing the project-specific link with `https://olithm.com/` | The project cannot be verified | Use the link assigned in the approval notice |
| Banner and name links differ, or `utm_source` names the wrong platform | Click sources cannot be verified | Make both identical; use `github` on GitHub and `gitee` on Gitee |
| Renaming the heading to "Partners" or "Friends" | Hides sponsorship and breaks disclosure | Keep "赞助商" / "Sponsors" in the heading |
| Adding text without committing the banner image | Images break and the layout is incomplete | Commit the banner PNG files under `assets/sponsors/olithmrouter/` |

## 9. Files

| File | Description |
| --- | --- |
| [sponsor/templates/github.zh-CN.md](sponsor/templates/github.zh-CN.md) | GitHub Simplified Chinese template with placeholders |
| [sponsor/templates/github.en.md](sponsor/templates/github.en.md) | GitHub English template |
| [sponsor/templates/gitee.zh-CN.md](sponsor/templates/gitee.zh-CN.md) | Gitee Simplified Chinese template (plain Markdown) |
| [sponsor/templates/gitee.en.md](sponsor/templates/gitee.en.md) | Gitee English template (plain Markdown) |
| [sponsor/examples/](sponsor/examples/) | Four complete README examples ready to preview (GitHub/Gitee × Chinese/English) |
| [sponsor/README.md](sponsor/README.md) | Asset list, four-step setup, and delivery check |
| [CREATORS.en.md](CREATORS.en.md) | Creator Sponsorship Program rules |

简体中文：[SPONSOR-STANDARD.md](SPONSOR-STANDARD.md)
