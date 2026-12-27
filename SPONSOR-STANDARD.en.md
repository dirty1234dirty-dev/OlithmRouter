# OlithmRouter Sponsor Block Standard (v1.0)

> Applies to GitHub and Gitee repository READMEs participating in the [OlithmRouter Creator Sponsorship Program](CREATORS.en.md).
> Layout reference: the `## ❤️ Sponsors` block in the [Wei-Shaw/sub2api](https://github.com/Wei-Shaw/sub2api) README, adapted for rendering differences between GitHub and Gitee.

This standard keeps OlithmRouter sponsor displays across creator repositories **consistent, readable, and verifiable**: the main sponsor stays at the top of the block with a banner, official description, and exclusive offer; additional sponsors go in a table below; the heading and wording must clearly disclose sponsorship.

## 1. What the standard block contains

| Order | Component | Required | Notes |
| --- | --- | --- | --- |
| 1 | Heading `## ❤️ 赞助商` / `## ❤️ Sponsors` | Yes | Use an H2 heading and keep the word "Sponsors" (or "赞助商") |
| 2 | Sponsor inquiry line `> [Want to appear here?](...)` | Optional | The creator decides whether to recruit other sponsors; this link must not be the OlithmRouter project-specific link |
| 3 | Expand container `<details open>` (GitHub only) | Required on GitHub | Expanded by default; the Gitee version does not use this tag |
| 4 | Main sponsor banner | Yes | Links to the project-specific link; official asset |
| 5 | Main sponsor fixed description + exclusive offer | Yes | Use the fixed copy below; do not change factual statements |
| 6 | Divider `---` and additional-sponsors table | Optional | Keep only when there are real additional sponsors; delete the whole section otherwise |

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
2. **Matching language**: Use the Simplified Chinese template in Chinese READMEs and the English template in English READMEs. Bilingual repositories need both.
3. **One main sponsor**: OlithmRouter is always the main sponsor of this block. Other sponsors may only appear in the table below and must not compete for the main position.
4. **Visible by default**: GitHub uses `<details open>`; Gitee displays the block directly without folding.
5. **Fixed copy**: Use the fixed description and exclusive offer in section 3. Do not remove or alter factual statements, offer conditions, or link destinations.
6. **One link**: The banner, name, and exclusive-offer links must all point to the same project-specific link (section 5).
7. **Local assets**: Commit the three official PNG files to the creator repository under `assets/sponsors/olithmrouter/` and reference them with relative paths. Do not hotlink `raw.githubusercontent.com` or another image host.
8. **Clear disclosure**: The heading and text must make sponsorship obvious. Do not imply that OlithmRouter endorses the project through "officially recommended", "official partner", or "certified" claims.
9. **Retention**: Keep the block for at least 30 days from credit issuance. Remove it within 7 days after expiry without renewal or after termination.
10. **No fabrication**: Do not forge screenshots, repository status, star counts, or audience data, and do not add cashback, discounts, or earnings claims not confirmed by OlithmRouter.

## 3. Fixed copy

Replace `{{OLITHM_LINK}}` with the assigned project-specific link and keep the rest exactly as written.

### 3.1 Simplified Chinese

```markdown
**[OlithmRouter]({{OLITHM_LINK}})** 是 OLITHM 运营的统一 LLM API 中转网关：一个账号、一把 API Key、一个入口，即可调用 GPT、Claude、Gemini 等主流模型。同一个网关支持 OpenAI 兼容、Anthropic Messages 与 Gemini 三种协议，可接入 Claude Code、Codex、Gemini CLI、OpenCode 等工具；同一模型可连接多个上游，在上游断线、报错或超时时自动尝试切换，调用用量、费用与耗时可在控制台逐条核对。

🎁 **专属福利**：通过[本项目的专属链接]({{OLITHM_LINK}})注册，注册或绑定指定邮箱可能获得试用额度，金额与条件以注册页实时显示为准。
```

### 3.2 English

```markdown
**[OlithmRouter]({{OLITHM_LINK}})** is a unified LLM API gateway operated by OLITHM: one account, one API key, and one gateway for leading models such as GPT, Claude, and Gemini. The same gateway supports OpenAI-compatible, Anthropic Messages, and Gemini protocols, and works with tools such as Claude Code, Codex, Gemini CLI, and OpenCode. A model can be connected to multiple upstreams, with automatic attempts to switch when an upstream disconnects, returns an error, or times out; usage, cost, and latency can be checked request by request in the console.

🎁 **Exclusive offer**: Sign up through [this project's exclusive link]({{OLITHM_LINK}}). Trial credit may be available when you register or bind an eligible email address; the amount and conditions shown on the registration page prevail.
```

> The amount and conditions of registration trial credit are set live by the OlithmRouter website, so the fixed copy does not hard-code an amount. Creators must not add claims such as "get $20 guaranteed on signup".

## 4. Asset rules

Copy the three files from [sponsor/assets/](sponsor/assets/) into the **creator's own repository** at:

```text
assets/sponsors/olithmrouter/
├── banner-light.png   # Light / default banner, 1600 × 340
├── banner-dark.png    # Dark banner, 1600 × 340, GitHub only
└── logo.png           # Square mark, 128 × 128, for tables or other lists
```

| Asset | Spec | Use |
| --- | --- | --- |
| `banner-light.png` | 1600 × 340 PNG | Default GitHub banner; the only banner on Gitee |
| `banner-dark.png` | 1600 × 340 PNG | Dark-mode banner in GitHub `<picture>` |
| `logo.png` | 128 × 128 PNG | Square mark when needed; the official source is 128 px, so do not enlarge it beyond 150 px |

- Copy assets only from [sponsor/assets/](sponsor/assets/) in this repository. Do not screenshot, redraw, recolor, crop text, or add your own watermark.
- Always use the relative path `assets/sponsors/olithmrouter/...` so both GitHub and Gitee can load the assets.
- Use `OlithmRouter` as the image `alt` text (a short description may be added, but do not use another brand name).

## 5. Link and UTM rules

On approval, OlithmRouter assigns each project a campaign ID and provides the project-specific link for each platform:

| Platform | Standard link |
| --- | --- |
| GitHub | `https://olithm.com/?utm_source=github&utm_medium=sponsor&utm_campaign={{CAMPAIGN}}` |
| Gitee | `https://olithm.com/?utm_source=gitee&utm_medium=sponsor&utm_campaign={{CAMPAIGN}}` |

- `{{CAMPAIGN}}` is assigned by OlithmRouter. A lowercase project or repository name (for example `creator-demo`) with only lowercase letters, digits, and hyphens is preferred.
- If the approval notice provides a dedicated short link or registration link, use that link as provided and do not append UTM parameters yourself.
- In the same README on one platform, every OlithmRouter link — banner, name, and exclusive offer — must match exactly.
- Do not replace the link with the bare `https://olithm.com/` URL or a personal referral link; doing so makes the project impossible to verify.
- Do not hide the destination behind a URL shortener and do not add other referral parameters.

## 6. Additional-sponsors table

The sub2api README uses a table to list other sponsors below the main sponsor. Creator repositories may do the same, provided that:

- Keep the table only when real additional sponsors exist. Delete it otherwise; do not leave an empty or invented table.
- One row per sponsor: logo in the first column (about 150 px wide or less), name, truthful description, and link in the second.
- Label additional sponsors clearly as sponsors; do not use unverifiable claims such as "officially recommended" or "the best".
- Never move OlithmRouter from the main banner into this table. The table is additional exposure only.

**GitHub version (HTML table, matching sub2api):**

```html
<table>
<tr>
<td width="180"><a href="{{SPONSOR_B_LINK}}"><img src="assets/sponsors/{{SPONSOR_B_SLUG}}/logo.png" alt="{{SPONSOR_B_NAME}}" width="150"></a></td>
<td><a href="{{SPONSOR_B_LINK}}">{{SPONSOR_B_NAME}}</a> — {{SPONSOR_B_DESC}}</td>
</tr>
</table>
```

**Gitee version (Markdown table):**

```markdown
| Sponsor | About |
| --- | --- |
| [![{{SPONSOR_B_NAME}}](assets/sponsors/{{SPONSOR_B_SLUG}}/logo.png)]({{SPONSOR_B_LINK}}) | [{{SPONSOR_B_NAME}}]({{SPONSOR_B_LINK}}) — {{SPONSOR_B_DESC}} |
```

## 7. GitHub vs. Gitee

| Item | GitHub version | Gitee version |
| --- | --- | --- |
| Template | [templates/github.zh-CN.md](sponsor/templates/github.zh-CN.md) / [github.en.md](sponsor/templates/github.en.md) | [templates/gitee.zh-CN.md](sponsor/templates/gitee.zh-CN.md) / [gitee.en.md](sponsor/templates/gitee.en.md) |
| Collapsible container | `<details open>` + `<summary>` | None; displayed directly |
| Theme-aware banner | `<picture>` switches between `banner-dark.png` / `banner-light.png` | Markdown image with `banner-light.png` only |
| Main sponsor banner | Centered HTML `<p align="center">` + image | `[![OlithmRouter](...)](project-specific link)` |
| Additional sponsors | HTML `<table>` with a `<td width="180">` logo column | Markdown table |
| Image path | `assets/sponsors/olithmrouter/...` | `assets/sponsors/olithmrouter/...` |
| External images | No extra restriction | No `raw.githubusercontent.com` or third-party image hosts |

> Gitee uses a conservative, plain-Markdown version that does not depend on whether `<details>`, `<picture>`, or complex HTML is supported. Even if Gitee adds support later, keep this compatible version so both platforms remain easy to maintain.

## 8. Self-check

Before committing, confirm every item:

- [ ] Both GitHub and Gitee repositories show the block, after the title/intro and before the first body section
- [ ] Chinese READMEs use the Simplified Chinese version and English READMEs use the English version; bilingual repositories have both
- [ ] Heading is `## ❤️ 赞助商` or `## ❤️ Sponsors`
- [ ] All `{{...}}` placeholders are replaced; searching the file for `{{` returns nothing
- [ ] GitHub version has `<details open>` and `<summary>`; Gitee version has no `<details>` or `<picture>`
- [ ] The three images are committed under `assets/sponsors/olithmrouter/` and load on both the GitHub and Gitee repository pages
- [ ] Banner, name, and exclusive-offer links match exactly; `utm_source` matches the platform (`github` / `gitee`)
- [ ] The fixed OlithmRouter description and exclusive offer are not rewritten, shortened, or exaggerated
- [ ] Any additional sponsors are real and do not hide, replace, or blur the main sponsor
- [ ] The heading makes sponsorship obvious; there are no misleading "officially recommended" or "certified" claims
- [ ] The retention period (at least 30 days) and expiry date are recorded

## 9. Common mistakes

| Mistake | Why it fails | Correct approach |
| --- | --- | --- |
| GitHub only, no Gitee | Fails the two-platform requirement | Add the block to both; use the plain-Markdown Gitee version |
| At the bottom of the README or in a separate `SPONSORS.md` | Not visible from the repository home page | Place it after the title/intro and before the first body section |
| `<details>` without `open` on GitHub | Collapsed by default and invisible | Use `<details open>` |
| `raw.githubusercontent.com` images on Gitee | May fail to load or be restricted | Commit assets to the repository and use relative paths |
| Replacing the project-specific link with `https://olithm.com/` | The project cannot be verified | Use the link assigned in the approval notice |
| Writing "guaranteed $20 on signup" or "free forever" | Conflicts with live official rules; unconfirmed promise | Keep the fixed copy and do not hard-code amounts |
| Renaming the heading to "Partners" or "Friends" | Hides sponsorship and breaks disclosure | Keep "赞助商" / "Sponsors" in the heading |
| Demoting OlithmRouter into the additional-sponsors table | Fails the main-sponsor requirement | Keep OlithmRouter in the main banner; put others in the table |
| Adding the block without committing assets | Images break and the layout is incomplete | Commit all three PNG files under `assets/sponsors/olithmrouter/` |

## 10. Files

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