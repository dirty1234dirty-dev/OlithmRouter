# Gitee Template · English

The Gitee version uses plain Markdown only: it does not rely on `<details>`, `<picture>`, HTML tables, or external image hosts. Copy the block below into your English README after the title, badges, and one-line intro, and before the first body section. First copy `banner.png` from [../assets/](../assets/) into `assets/sponsors/olithmrouter/` (`logo.png` is optional and not used by the standard block), then replace both `{{OLITHM_LINK}}` occurrences with the project-specific link (before applying, use the lowercase project or repository name as the campaign; the approval notice prevails if it confirms a different one).

````markdown
<!--
  OlithmRouter Creator Sponsorship Program · Gitee English template (plain Markdown)
  Before you commit:
  1. Copy banner.png from sponsor/assets/ to assets/sponsors/olithmrouter/ in your repository (logo.png is optional and not used by the standard block)
  2. Replace both OLITHM_LINK placeholders (banner and name) with the project-specific link (utm_source=gitee); before applying, use the lowercase project or repository name as campaign, and follow the approval notice if it differs
  3. The name link always keeps the project-specific link; the banner link uses the same link by default, or your own invite link from https://olithm.com/invite
  4. Keep exactly three parts — heading, clickable banner, sponsor description. Do not add a collapsible container, inquiry line, exclusive-offer paragraph, or other-sponsors table
  5. Optional: append one invite link or invite code sentence at the end of the description, e.g. Invite link: [your invite link](your invite link) or Invite code: YOUR-CODE; not showing it does not affect review (SPONSOR-STANDARD section 5.2)
  6. Place this block after the README title, badges, and one-line intro, and before the first body section
  7. Confirm no placeholders remain, then delete this comment
  Standard: SPONSOR-STANDARD.en.md
-->

## ❤️ Sponsors

[![OlithmRouter — unified LLM API gateway](assets/sponsors/olithmrouter/banner.png)]({{OLITHM_LINK}})

**[OlithmRouter]({{OLITHM_LINK}})** — a unified LLM API gateway operated by OLITHM, built to give developers a clear and hassle-free way to use leading models from one account. With one account, one API key, and one gateway, you can call models such as GPT, Claude, and Gemini without registering, topping up, and maintaining a separate integration for each provider. The same gateway supports OpenAI-compatible, Anthropic Messages, and Gemini protocols and works with AI coding tools such as Claude Code, Codex, Gemini CLI, and OpenCode, usually with nothing more than a Base URL change. A model can be connected to multiple upstreams, with automatic attempts to switch when an upstream disconnects, returns an error, or times out; API keys, private keys, email addresses, phone numbers, and other sensitive values are masked by default, except in welfare groups or groups explicitly marked as recording data. Usage, cost, and latency can be checked request by request in the console, and keys, groups, quotas, and billing can be managed in one place for individual development, team collaboration, or enterprise production.
````

## Placeholders

| Placeholder | Replace with | Required |
| --- | --- | --- |
| `{{OLITHM_LINK}}` | Project-specific link, e.g. `https://olithm.com/?utm_source=gitee&utm_medium=sponsor&utm_campaign=creator-demo`; before applying, use the lowercase project or repository name as `campaign`, and follow the approval notice if it differs | Yes; replace both occurrences (banner and name) |

The block has no other placeholders. The banner link may use your own invite link from https://olithm.com/invite, and one optional invite link or invite code sentence may be appended at the end of the description (see section 5.2 of [SPONSOR-STANDARD.en.md](../../SPONSOR-STANDARD.en.md)).

Preview the full example at [../examples/gitee-en/README.md](../examples/gitee-en/README.md).
