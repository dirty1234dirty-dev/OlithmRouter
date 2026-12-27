# OlithmRouter 创作者赞助 · Creator Kit

这个目录是 [OlithmRouter 创作者赞助计划](../CREATORS.md) 的可复制素材包：模板、完整示例和官方横幅都在这里。版式规范见 [SPONSOR-STANDARD.md](../SPONSOR-STANDARD.md)（English: [SPONSOR-STANDARD.en.md](../SPONSOR-STANDARD.en.md)）。

## 目录

| 路径 | 说明 |
| --- | --- |
| [assets/banner.png](assets/banner.png) | 官方横幅，2172 × 724 PNG；GitHub 与 Gitee 共用这一张（必需） |
| [assets/logo.png](assets/logo.png) | 官方方形标志，128 × 128 PNG；可选，标准区块不使用 |
| [templates/github.zh-CN.md](templates/github.zh-CN.md) | GitHub 简体中文模板（含占位符） |
| [templates/github.en.md](templates/github.en.md) | GitHub 英文模板（含占位符） |
| [templates/gitee.zh-CN.md](templates/gitee.zh-CN.md) | Gitee 简体中文模板（纯 Markdown） |
| [templates/gitee.en.md](templates/gitee.en.md) | Gitee 英文模板（纯 Markdown） |
| [examples/github-zh-CN/README.md](examples/github-zh-CN/README.md) | GitHub 简体中文完整示例（可预览） |
| [examples/github-en/README.md](examples/github-en/README.md) | GitHub 英文完整示例（可预览） |
| [examples/gitee-zh-CN/README.md](examples/gitee-zh-CN/README.md) | Gitee 简体中文完整示例（纯 Markdown，可预览） |
| [examples/gitee-en/README.md](examples/gitee-en/README.md) | Gitee 英文完整示例（纯 Markdown，可预览） |
| [examples/creator-walkthrough/README.md](examples/creator-walkthrough/README.md) | 创作者全流程范本：虚构双语项目在 GitHub 与 Gitee 完成展示（演示两个平台都有公开仓库的情况）、申请文本与自检清单（模拟走通版） |

> 示例中的 `Creator Demo` 为虚构项目，仅用于演示版式；示例里的 `assets/sponsors/olithmrouter/` 是 `assets/` 正式素材的副本，复制时请替换成你自己的项目内容。示例未展示可选的站内邀请链接或邀请码。全流程范本中的 `Prompt Pantry` 同样为虚构项目，Star 数与日期为演示数据，复制时须替换为真实资料。

## 接入步骤

1. **复制横幅**：把本目录 `assets/banner.png` 复制到你仓库的 `assets/sponsors/olithmrouter/`。`logo.png` 可选，标准区块不使用。不要截图、改色、裁剪或加水印，也不要使用 `raw.githubusercontent.com` 等外链图床。
2. **选模板并替换占位符**：
   - GitHub 中文 README → `templates/github.zh-CN.md`
   - GitHub 英文 README → `templates/github.en.md`
   - Gitee 中文 README → `templates/gitee.zh-CN.md`
   - Gitee 英文 README → `templates/gitee.en.md`

   把两处 `{{OLITHM_LINK}}`（横幅链接与名称链接）都替换为项目专属链接；计划采用「先展示、后申请」，提交申请前先使用项目名或仓库名的小写形式作为 `campaign`（如 `creator-demo`），审核通知确认或分配最终 campaign 后如有不同，以通知为准再替换。其余文字按原样保留。
3. **横幅链接与可选邀请**：横幅链接默认与名称链接相同；也可以换成你在 [https://olithm.com/invite](https://olithm.com/invite) 获取的本人邀请链接。还可以（非强制）在介绍段末尾附加一句邀请链接或邀请码，不展示不影响审核。
4. **放到 README 顶部区域**：标题、徽章、一句话简介之后，正文第一节之前。区块只有三部分——标题、可点击横幅、固定介绍段——不加折叠容器、咨询行、专属福利段、分隔线或其他赞助商表格，也不要改名成「合作伙伴」「友情链接」等。
5. **核验并提交申请**：提交后，在浏览器无痕窗口打开项目所在平台的仓库首页（GitHub 或 Gitee 任一即可；两个平台都有公开仓库时两边都要），确认赞助商区块直接显示、横幅能加载、链接正确，然后通过[站内客服](https://www.olithm.com/support)提交申请，附上已展示平台的 README 链接。申请条件之一是单个项目在所在平台的 Star 数不少于 100。

## 占位符速查

| 占位符 | 含义 | 必需 |
| --- | --- | --- |
| `{{OLITHM_LINK}}` | 项目专属链接（申请前先用项目名小写形式，审核通知确认后以通知为准） | 是，出现 2 次（横幅、名称）都要替换 |

区块内不保留其他占位符。可选的邀请链接或邀请码只作为介绍段末尾附加一句，不新增占位符。

## 专属链接与邀请

| 平台 | 链接格式 |
| --- | --- |
| GitHub | `https://olithm.com/?utm_source=github&utm_medium=sponsor&utm_campaign=<campaign>` |
| Gitee | `https://olithm.com/?utm_source=gitee&utm_medium=sponsor&utm_campaign=<campaign>` |

- `<campaign>` 由 OlithmRouter 确认或分配（审核通知为准）；如通知提供专属短链或专属注册链接，以通知为准，不要自行拼接 UTM。
- **名称链接**（`**[OlithmRouter](链接)**`）始终使用项目专属链接。
- **横幅链接**默认使用同一个项目专属链接，也可以换成你在 [https://olithm.com/invite](https://olithm.com/invite) 获取的本人邀请链接；两处都用项目专属链接时必须逐字一致。
- 不得换成裸链 `https://olithm.com/`、他人的邀请链接或第三方短链，也不得附加其他推广参数。
- **可选邀请信息**：邀请链接必须原样来自 https://olithm.com/invite，邀请码必须是账户真实生成的；只能附在介绍段末尾（如 `邀请链接：[你的邀请链接](你的邀请链接)` 或 `邀请码：你的邀请码`），不得承诺返现比例、收益或「注册必得」。不展示也完全合规。

## 交付前检查

- [ ] 项目所在平台（GitHub、Gitee 或两者）都已展示，位置都在标题 / 简介之后、正文第一节之前
- [ ] 中文 README 用中文模板，英文 README 用英文模板；双语仓库两边齐全
- [ ] 标题保留「赞助商 / Sponsors」
- [ ] 区块只有三部分：标题、可点击横幅、固定介绍段；没有 `<details>`、`<summary>`、咨询行、`🎁 专属福利`、分隔线或其他赞助商表格
- [ ] 全文搜索不到 `{{`
- [ ] 官方横幅 `banner.png` 已提交到 `assets/sponsors/olithmrouter/`，对应平台能正常加载
- [ ] GitHub 使用居中 `<p align="center">` + `<img>` 图片链接；Gitee 使用纯 Markdown 图片链接，没有 HTML、`raw.githubusercontent.com`
- [ ] 名称链接为项目专属链接；横幅链接为同一专属链接（两处一致、`utm_source` 正确）或本人站内邀请链接
- [ ] 如展示邀请链接或邀请码：真实来自 https://olithm.com/invite，没有收益承诺；未展示也符合要求
- [ ] 固定文案完整、限定语没有被删除或改写
- [ ] 已记录展示保留期（至少 30 天）与到期日

## English quick start

1. Copy `banner.png` from [assets/](assets/) to `assets/sponsors/olithmrouter/` in your repository. `logo.png` is optional and not used by the standard block. Never screenshot, recolor, crop, or hotlink the artwork.
2. Pick [templates/github.en.md](templates/github.en.md) for GitHub or [templates/gitee.en.md](templates/gitee.en.md) for Gitee, and replace both `{{OLITHM_LINK}}` occurrences with the project-specific link. The program is display-first: before you apply, use the lowercase project or repository name as `campaign` (e.g. `creator-demo`); if the approval notice confirms or assigns a different campaign, update the links to match it.
3. The name link always keeps the project-specific link. The banner link uses the same link by default, or your own invite link from https://olithm.com/invite. You may also (optionally) append one invite link or invite code sentence at the end of the description paragraph; not showing it does not affect review.
4. Place the block after the README title, badges, and one-line intro, and before the first body section. Keep exactly three parts — heading, clickable banner, fixed description paragraph. Do not add `<details>`, an inquiry line, an exclusive-offer paragraph, or an other-sponsors table.
5. Verify the README of each platform hosting the project (GitHub, Gitee, or both) in a private browser window, then submit your application through [Support](https://www.olithm.com/support) with the README link(s) and the star count on the hosting platform. One of the eligibility requirements is at least 100 stars for the single project.

Full rules: [CREATORS.en.md](../CREATORS.en.md) · [SPONSOR-STANDARD.en.md](../SPONSOR-STANDARD.en.md)
