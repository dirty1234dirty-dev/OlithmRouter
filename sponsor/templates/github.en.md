# GitHub Template · English

Copy the block below into your English README after the title, badges, and one-line intro, and before the first body section. First copy `banner-light.png` and `banner-dark.png` from [../assets/](../assets/) into your repository at `assets/sponsors/olithmrouter/`, then replace both `{{OLITHM_LINK}}` occurrences with the GitHub project-specific link from your approval notice.

````markdown
<!--
  OlithmRouter Creator Sponsorship Program · GitHub English template
  Before you commit:
  1. Copy banner-light.png and banner-dark.png from sponsor/assets/ to assets/sponsors/olithmrouter/ in your repository
  2. Replace both OLITHM_LINK placeholders (banner and name) with the GitHub project-specific link from your approval notice (utm_source=github)
  3. Keep exactly three parts — heading, clickable banner, sponsor description. Do not add a collapsible container, inquiry line, exclusive-offer paragraph, or other-sponsors table
  4. Place this block after the README title, badges, and one-line intro, and before the first body section
  5. Confirm no placeholders remain, then delete this comment
  Standard: SPONSOR-STANDARD.en.md
-->

## ❤️ Sponsors

<p align="center"><a href="{{OLITHM_LINK}}"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/sponsors/olithmrouter/banner-dark.png"><img src="assets/sponsors/olithmrouter/banner-light.png" alt="OlithmRouter" width="100%"></picture></a></p>

**[OlithmRouter]({{OLITHM_LINK}})** — a unified LLM API gateway operated by OLITHM, built to give developers a clear and hassle-free way to use leading models from one account. With one account, one API key, and one gateway, you can call models such as GPT, Claude, and Gemini without registering, topping up, and maintaining a separate integration for each provider. The same gateway supports OpenAI-compatible, Anthropic Messages, and Gemini protocols and works with AI coding tools such as Claude Code, Codex, Gemini CLI, and OpenCode, usually with nothing more than a Base URL change. A model can be connected to multiple upstreams, with automatic attempts to switch when an upstream disconnects, returns an error, or times out; API keys, private keys, email addresses, phone numbers, and other sensitive values are masked by default, except in welfare groups or groups explicitly marked as recording data. Usage, cost, and latency can be checked request by request in the console, and keys, groups, quotas, and billing can be managed in one place for individual development, team collaboration, or enterprise production.
````

## Placeholders

| Placeholder | Replace with | Required |
| --- | --- | --- |
| `{{OLITHM_LINK}}` | GitHub project-specific link from the approval notice, e.g. `https://olithm.com/?utm_source=github&utm_medium=sponsor&utm_campaign=creator-demo` | Yes; replace both occurrences (banner and name) |

The block has no other placeholders or optional sections.

Preview the full example at [../examples/github-en/README.md](../examples/github-en/README.md).
