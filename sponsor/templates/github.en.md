# GitHub Template · English

Copy the block below into your English README after the title, badges, and one-line intro, and before the first body section. First copy the three images from [../assets/](../assets/) into your repository at `assets/sponsors/olithmrouter/` and replace every `{{...}}` placeholder.

````markdown
<!--
  OlithmRouter Creator Sponsorship Program · GitHub English template
  Before you commit:
  1. Copy banner-light.png, banner-dark.png, and logo.png from sponsor/assets/ to assets/sponsors/olithmrouter/ in your repository
  2. Replace {{OLITHM_LINK}} with the GitHub project-specific link from your approval notice (utm_source=github)
  3. Handle {{SPONSOR_CONTACT}} and the additional-sponsors table as needed; delete the whole optional table when there are no other sponsors
  4. Place this block after the README title, badges, and one-line intro, and before the first body section
  5. Search the file for "{{" to confirm no placeholders remain, then delete this comment
  Standard: SPONSOR-STANDARD.en.md
-->

## ❤️ Sponsors

<!-- Optional: delete the next line if you are not recruiting other sponsors -->
> [Want to appear here?]({{SPONSOR_CONTACT}})

<details open>
<summary>Click to collapse</summary>

<p align="center"><a href="{{OLITHM_LINK}}"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/sponsors/olithmrouter/banner-dark.png"><img src="assets/sponsors/olithmrouter/banner-light.png" alt="OlithmRouter" width="100%"></picture></a></p>

**[OlithmRouter]({{OLITHM_LINK}})** is a unified LLM API gateway operated by OLITHM: one account, one API key, and one gateway for leading models such as GPT, Claude, and Gemini. The same gateway supports OpenAI-compatible, Anthropic Messages, and Gemini protocols, and works with tools such as Claude Code, Codex, Gemini CLI, and OpenCode. A model can be connected to multiple upstreams, with automatic attempts to switch when an upstream disconnects, returns an error, or times out; usage, cost, and latency can be checked request by request in the console.

🎁 **Exclusive offer**: Sign up through [this project's exclusive link]({{OLITHM_LINK}}). Trial credit may be available when you register or bind an eligible email address; the amount and conditions shown on the registration page prevail.

---

<!-- Optional: additional-sponsors table. Delete the whole <table>...</table> block when there are no other sponsors. -->
<table>
<tr>
<td width="180"><a href="{{SPONSOR_B_LINK}}"><img src="assets/sponsors/{{SPONSOR_B_SLUG}}/logo.png" alt="{{SPONSOR_B_NAME}}" width="150"></a></td>
<td><a href="{{SPONSOR_B_LINK}}">{{SPONSOR_B_NAME}}</a> — {{SPONSOR_B_DESC}}</td>
</tr>
</table>

</details>
````

## Placeholders

| Placeholder | Replace with | Required |
| --- | --- | --- |
| `{{OLITHM_LINK}}` | GitHub project-specific link from the approval notice, e.g. `https://olithm.com/?utm_source=github&utm_medium=sponsor&utm_campaign=creator-demo` | Yes; replace all 3 occurrences |
| `{{SPONSOR_CONTACT}}` | Your sponsor inquiry link (issue, email, or form) | Optional; delete the whole line if you are not recruiting other sponsors |
| `{{SPONSOR_B_LINK}}` | Link of the additional sponsor | Optional; only if you keep the table |
| `{{SPONSOR_B_SLUG}}` | Folder name under `assets/sponsors/<slug>/logo.png` for that sponsor | Optional |
| `{{SPONSOR_B_NAME}}` | Additional sponsor name | Optional |
| `{{SPONSOR_B_DESC}}` | Truthful description of the additional sponsor | Optional |

Preview the full example at [../examples/github-en/README.md](../examples/github-en/README.md).