# OlithmRouter Sponsor Block Standard (v2.1)

> Applies to repository READMEs on GitHub or Gitee participating in the [OlithmRouter Creator Sponsorship Program](CREATORS.en.md) (either platform is enough to apply; both are not required).

This standard keeps OlithmRouter sponsor displays across creator repositories **consistent, readable, and verifiable**: one fixed H2 heading, one clickable official banner, and one fixed paragraph that opens with the brand name. Do not add a collapsible container, a sponsor inquiry line, an exclusive-offer paragraph, a divider, or a table of additional sponsors. Creators may also (optionally) add the invite link or invite code they obtained at [olithm.com/invite](https://olithm.com/invite) to the end of the description paragraph, and may make the banner open that invite link instead of the project-specific link.

## 1. What the standard block contains

The standard block has **exactly three parts**, in this order:

| Order | Component | Notes |
| --- | --- | --- |
| 1 | Heading `## ❤️ 赞助商` / `## ❤️ Sponsors` | Use an H2 heading and keep the word "赞助商" or "Sponsors" |
| 2 | Clickable banner image | Clicking the banner opens the project-specific link or your site invite link (section 5). GitHub uses a centered HTML image link; Gitee uses a plain-Markdown image link |
| 3 | Sponsor description paragraph | The fixed paragraph that starts with `**[OlithmRouter](link)**`, see section 3; an optional invite link or invite code sentence may be appended at the end (section 5.2) |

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

1. **Platforms**: Display the block to this standard on every platform where the project has a public repository — GitHub or Gitee alone is enough to apply; if the project has public repositories on both, show it on both.
2. **Matching language**: Use the Simplified Chinese version in Chinese READMEs and the English version in English READMEs. Bilingual repositories need both.
3. **Exactly three parts**: Keep only the heading, the clickable banner, and the sponsor description paragraph, in that order. Optional invite information may only be appended as one sentence at the end of the description paragraph.
4. **Visible by default**: The block is shown directly, without a collapsible container.
5. **Fixed copy**: Use the fixed paragraph in section 3. Do not remove or alter factual statements, qualifiers, or link destinations, and do not add slogans, offer text, or credit promises inside the block. An optional invite link or invite code may only be appended as described in section 5.2.
6. **Link rules**: The name link always uses the project-specific link. The banner link uses the same project-specific link by default, or may be replaced with the site invite link you obtained at https://olithm.com/invite (section 5).
7. **Local assets**: Commit the official banner `banner.png` to the creator repository under `assets/sponsors/olithmrouter/` and reference it with a relative path. Do not hotlink `raw.githubusercontent.com` or another image host.
8. **Clear disclosure**: The heading and paragraph must make sponsorship obvious. Do not imply that OlithmRouter endorses the project through "officially recommended", "official partner", or "certified" claims.
9. **Retention**: Keep the block for at least 30 days from credit issuance. Remove it within 7 days after expiry without renewal or after termination.
10. **No fabrication**: Do not forge screenshots, repository status, star counts, or audience data, and do not add credit, discount, or earnings claims not confirmed by OlithmRouter. Do not use unconfirmed slogans such as "30+ models", "millisecond failover", or "no degradation".

## 3. Fixed copy

Replace `{{OLITHM_LINK}}` with the assigned project-specific link (required in the name link; the banner link may use the same link or your site invite link) and keep everything else, including punctuation and bold, exactly as written.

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
├── banner.png   # Official banner, 2172 × 724; used on GitHub and Gitee (required)
└── logo.png     # Square mark, 128 × 128; optional, not used by the standard block
```

| Asset | Spec | Use |
| --- | --- | --- |
| `banner.png` | 2172 × 724 PNG | The only official banner for GitHub and Gitee |
| `logo.png` | 128 × 128 PNG | Optional; not used in the standard block, only for other pages that need a square mark |

- Commit `banner.png`; `logo.png` is optional.
- Use only the official artwork copied from [sponsor/assets/banner.png](sponsor/assets/banner.png). Do not screenshot, redraw, recolor, crop text, or add your own watermark.
- Always use the relative path `assets/sponsors/olithmrouter/banner.png` so both GitHub and Gitee can load the asset.
- Use `OlithmRouter` as the GitHub banner `alt` text; on Gitee use `OlithmRouter — 统一 LLM API 中转网关` (or `OlithmRouter — unified LLM API gateway` in the English version).

## 5. Link, invite, and UTM rules

### 5.1 Project-specific link

The program works display-first: before you apply, use the lowercase project or repository name as the `campaign`. OlithmRouter confirms or assigns each project's final campaign ID in the approval notice and provides the project-specific link for each platform:

| Platform | Standard link |
| --- | --- |
| GitHub | `https://olithm.com/?utm_source=github&utm_medium=sponsor&utm_campaign={{CAMPAIGN}}` |
| Gitee | `https://olithm.com/?utm_source=gitee&utm_medium=sponsor&utm_campaign={{CAMPAIGN}}` |

- `{{CAMPAIGN}}`: before applying, use the lowercase project or repository name (for example `creator-demo`, with only lowercase letters, digits, and hyphens); the approval notice confirms or assigns the final campaign, and you update the links if it differs.
- If the approval notice provides a dedicated short link or registration link, use that link as provided and do not append UTM parameters yourself.
- The **name link** (the `**[OlithmRouter](link)**` that opens the description) always uses the project-specific link, which is how the project is verified.
- The **banner link** defaults to the same project-specific link, or may be replaced with the site invite link you obtained at [https://olithm.com/invite](https://olithm.com/invite) (section 5.2).
- When both use the project-specific link, they must match exactly.
- Do not replace the link with the bare `https://olithm.com/` URL or someone else's invite link. Do not hide the destination behind a URL shortener and do not add other referral parameters.

### 5.2 Site invite link or invite code (optional)

- Sign in to the OlithmRouter website and get your own invite link or invite code at [https://olithm.com/invite](https://olithm.com/invite).
- Showing invite information is entirely up to you: **not showing it does not affect review, verification, or credit issuance**.
- If you want to show it, append one sentence at the end of the description paragraph (it stays part of the same paragraph; no new heading or separate block). Use either or both:

```markdown
邀请链接：[你的邀请链接](你的邀请链接)
```

```markdown
邀请码：你的邀请码
```

```markdown
邀请链接：[你的邀请链接](你的邀请链接) · 邀请码：你的邀请码
```

English wording:

```markdown
Invite link: [your invite link](your invite link) · Invite code: YOUR-CODE
```

- The invite link must come unchanged from the https://olithm.com/invite page, and the invite code must be the one actually generated for your account. Do not invent one and do not point to other sites or third-party referral links.
- When the banner opens your invite link, the name link still keeps the project-specific link. The invite link is only for the banner or the invite sentence, never a replacement for the name link.
- Invite information may only state the invitation itself. Do not promise cashback rates, earnings, or "guaranteed credit on signup"; referral and promotion rules follow the live website.
- With the optional invite sentence, the block is still three parts: heading, banner, description paragraph.

## 6. GitHub vs. Gitee

### 6.1 GitHub version

Center the banner with `<p align="center">` and link the image to the project-specific link or your site invite link:

```markdown
## ❤️ Sponsors

<p align="center"><a href="{{OLITHM_LINK}}"><img src="assets/sponsors/olithmrouter/banner.png" alt="OlithmRouter" width="100%"></a></p>

**[OlithmRouter]({{OLITHM_LINK}})** — a unified LLM API gateway operated by OLITHM……
```

### 6.2 Gitee version

Gitee uses plain Markdown only and does not rely on `<details>`, `<picture>`, HTML tables, or external image hosts:

```markdown
## ❤️ Sponsors

[![OlithmRouter — unified LLM API gateway](assets/sponsors/olithmrouter/banner.png)]({{OLITHM_LINK}})

**[OlithmRouter]({{OLITHM_LINK}})** — a unified LLM API gateway operated by OLITHM……
```

### 6.3 Side by side

| Item | GitHub version | Gitee version |
| --- | --- | --- |
| Template | [templates/github.zh-CN.md](sponsor/templates/github.zh-CN.md) / [github.en.md](sponsor/templates/github.en.md) | [templates/gitee.zh-CN.md](sponsor/templates/gitee.zh-CN.md) / [gitee.en.md](sponsor/templates/gitee.en.md) |
| Heading | `## ❤️ 赞助商` / `## ❤️ Sponsors` | Same |
| Banner markup | Centered `<p align="center">` + `<img>` image link | `[![...](banner.png)](link)` |
| Assets needed | `banner.png` | `banner.png` |
| Image path | `assets/sponsors/olithmrouter/banner.png` | `assets/sponsors/olithmrouter/banner.png` |
| External images | No third-party image hosts | No `raw.githubusercontent.com`, HTML tags, or third-party image hosts |

> Gitee uses a conservative, plain-Markdown version that does not depend on whether `<details>`, `<picture>`, or complex HTML is supported. Even if Gitee adds support later, keep this compatible version.

## 7. Self-check

Before committing, confirm every item:

- [ ] The README on each platform hosting the project (GitHub, Gitee, or both) shows the block, after the title/intro and before the first body section
- [ ] Chinese READMEs use the Simplified Chinese version and English READMEs use the English version; bilingual repositories have both
- [ ] Heading is `## ❤️ 赞助商` or `## ❤️ Sponsors`
- [ ] The block has exactly three parts — heading, clickable banner, description paragraph — with no `<details>`, `<summary>`, inquiry line, `🎁 Exclusive offer`, other-sponsors table, or divider
- [ ] All `{{...}}` placeholders are replaced; searching the file for `{{` returns nothing
- [ ] GitHub uses a centered `<p align="center">` + `<img>`; Gitee uses a plain-Markdown image link with no `<details>`, `<picture>`, or `raw.githubusercontent.com`
- [ ] The official banner is committed at `assets/sponsors/olithmrouter/banner.png` and loads on the repository page of the platform(s) where it is shown
- [ ] The name link is the project-specific link; the banner link is the same project-specific link or your site invite link; when both use the project-specific link they match exactly, and `utm_source` matches the platform (`github` / `gitee`)
- [ ] If invite information is shown: it comes from https://olithm.com/invite, is real, and makes no earnings promises; not showing it is also compliant
- [ ] The fixed paragraph is complete and not rewritten, shortened, or exaggerated
- [ ] The heading makes sponsorship obvious; there are no misleading "officially recommended" or "certified" claims
- [ ] The retention period (at least 30 days) and expiry date are recorded

## 8. Common mistakes

| Mistake | Why it fails | Correct approach |
| --- | --- | --- |
| Adding `<details>`, an inquiry line, `🎁 Exclusive offer`, or an other-sponsors table | The standard block is exactly three parts; extras make layouts inconsistent | Keep only the heading, banner, and description paragraph |
| Writing slogans such as "30+ models", "millisecond failover", or "no degradation" | Not confirmed OlithmRouter claims | Keep the fixed copy and add nothing |
| Deleting qualifiers such as "except in welfare groups or groups explicitly marked as recording data" | Turns conditional statements into absolute promises | Keep the fixed copy as written |
| The project has public repositories on both GitHub and Gitee, but only one shows the block | The other platform's README has no sponsor block | Show it on every platform that hosts the project; use the plain-Markdown Gitee version |
| At the bottom of the README or in a separate `SPONSORS.md` | Not visible from the repository home page | Place it after the title/intro and before the first body section |
| `raw.githubusercontent.com` images or HTML tags on Gitee | May fail to load or be restricted | Commit assets to the repository and use relative paths with plain Markdown |
| Not committing `banner.png`, or referencing old banner files | Broken banner or artwork that is no longer official | Commit the official `banner.png` under `assets/sponsors/olithmrouter/` |
| Replacing the name link with the invite link or `https://olithm.com/` | The project cannot be verified | Keep the project-specific link on the name; use the invite link only for the banner or the invite sentence |
| Pointing the banner at someone else's invite link or a third-party short link | Not your site invite link; cannot be verified | Use only the project-specific link or your own invite link from https://olithm.com/invite |
| Inventing an invite code or writing "guaranteed on signup" / "XX% cashback" | Conflicts with live official rules; unconfirmed promise | Use your real invite code; referral rules follow the website and amounts are not hard-coded |
| Renaming the heading to "Partners" or "Friends" | Hides sponsorship and breaks disclosure | Keep "赞助商" / "Sponsors" in the heading |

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
