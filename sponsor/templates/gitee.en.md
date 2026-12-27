# Gitee Template · English

The Gitee version uses plain Markdown only: it does not rely on `<details>`, `<picture>`, HTML tables, or external image hosts. Copy the block below into your English README after the title, badges, and one-line intro, and before the first body section. First copy the assets from [../assets/](../assets/) into `assets/sponsors/olithmrouter/` and replace every placeholder.

````markdown
<!--
  OlithmRouter Creator Sponsorship Program · Gitee English template (plain Markdown)
  Before you commit:
  1. Copy banner-light.png, banner-dark.png, and logo.png from sponsor/assets/ to assets/sponsors/olithmrouter/ in your repository
  2. Replace {{OLITHM_LINK}} with the Gitee project-specific link from your approval notice (utm_source=gitee)
  3. Handle {{SPONSOR_CONTACT}} and the additional-sponsors table as needed; delete the whole optional table when there are no other sponsors
  4. Place this block after the README title, badges, and one-line intro, and before the first body section
  5. Search the file for "{{" to confirm no placeholders remain, then delete this comment
  Standard: SPONSOR-STANDARD.en.md
-->

## ❤️ Sponsors

<!-- Optional: delete the next line if you are not recruiting other sponsors -->
> Want to appear here? Contact [{{SPONSOR_CONTACT_LABEL}}]({{SPONSOR_CONTACT}}).

[![OlithmRouter — unified LLM API gateway](assets/sponsors/olithmrouter/banner-light.png)]({{OLITHM_LINK}})

**[OlithmRouter]({{OLITHM_LINK}})** is a unified LLM API gateway operated by OLITHM: one account, one API key, and one gateway for leading models such as GPT, Claude, and Gemini. The same gateway supports OpenAI-compatible, Anthropic Messages, and Gemini protocols, and works with tools such as Claude Code, Codex, Gemini CLI, and OpenCode. A model can be connected to multiple upstreams, with automatic attempts to switch when an upstream disconnects, returns an error, or times out; usage, cost, and latency can be checked request by request in the console.

🎁 **Exclusive offer**: Sign up through [this project's exclusive link]({{OLITHM_LINK}}). Trial credit may be available when you register or bind an eligible email address; the amount and conditions shown on the registration page prevail.

<!-- Optional: additional-sponsors table. Delete the header and all rows when there are no other sponsors. -->
| Sponsor | About |
| --- | --- |
| [![{{SPONSOR_B_NAME}}](assets/sponsors/{{SPONSOR_B_SLUG}}/logo.png)]({{SPONSOR_B_LINK}}) | [{{SPONSOR_B_NAME}}]({{SPONSOR_B_LINK}}) — {{SPONSOR_B_DESC}} |
````

## Placeholders

| Placeholder | Replace with | Required |
| --- | --- | --- |
| `{{OLITHM_LINK}}` | Gitee project-specific link from the approval notice, e.g. `https://olithm.com/?utm_source=gitee&utm_medium=sponsor&utm_campaign=creator-demo` | Yes; replace all 3 occurrences |
| `{{SPONSOR_CONTACT_LABEL}}` | Display text for the contact link, e.g. `project issues` or `maintainer email` | Optional; delete the whole line if you are not recruiting other sponsors |
| `{{SPONSOR_CONTACT}}` | Your sponsor inquiry link (issues, email, or another page) | Optional |
| `{{SPONSOR_B_LINK}}` | Link of the additional sponsor | Optional; only if you keep the table |
| `{{SPONSOR_B_SLUG}}` | Folder name under `assets/sponsors/<slug>/logo.png` for that sponsor | Optional |
| `{{SPONSOR_B_NAME}}` | Additional sponsor name | Optional |
| `{{SPONSOR_B_DESC}}` | Truthful description of the additional sponsor | Optional |

Preview the full example at [../examples/gitee-en/README.md](../examples/gitee-en/README.md).