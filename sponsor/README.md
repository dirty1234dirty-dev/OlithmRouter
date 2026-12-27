# OlithmRouter 创作者赞助 · Creator Kit

这个目录是 [OlithmRouter 创作者赞助计划](../CREATORS.md) 的可复制素材包：模板、完整示例和官方横幅都在这里。版式规范见 [SPONSOR-STANDARD.md](../SPONSOR-STANDARD.md)（English: [SPONSOR-STANDARD.en.md](../SPONSOR-STANDARD.en.md)）。

## 目录

| 路径 | 说明 |
| --- | --- |
| [assets/banner-light.png](assets/banner-light.png) | 浅色 / 默认横幅，1600 × 340 PNG；GitHub 与 Gitee 都使用 |
| [assets/banner-dark.png](assets/banner-dark.png) | 深色横幅，1600 × 340 PNG；仅 GitHub 深浅色切换使用 |
| [assets/logo.png](assets/logo.png) | 官方方形标志，128 × 128 PNG；可选，标准区块不使用 |
| [templates/github.zh-CN.md](templates/github.zh-CN.md) | GitHub 简体中文模板（含占位符） |
| [templates/github.en.md](templates/github.en.md) | GitHub 英文模板（含占位符） |
| [templates/gitee.zh-CN.md](templates/gitee.zh-CN.md) | Gitee 简体中文模板（纯 Markdown） |
| [templates/gitee.en.md](templates/gitee.en.md) | Gitee 英文模板（纯 Markdown） |
| [examples/github-zh-CN/README.md](examples/github-zh-CN/README.md) | GitHub 简体中文完整示例（可预览） |
| [examples/github-en/README.md](examples/github-en/README.md) | GitHub 英文完整示例（可预览） |
| [examples/gitee-zh-CN/README.md](examples/gitee-zh-CN/README.md) | Gitee 简体中文完整示例（纯 Markdown，可预览） |
| [examples/gitee-en/README.md](examples/gitee-en/README.md) | Gitee 英文完整示例（纯 Markdown，可预览） |

> 示例中的 `Creator Demo` 为虚构项目，仅用于演示版式；示例里的 `assets/sponsors/olithmrouter/` 是 `assets/` 正式素材的副本，复制时请替换成你自己的项目内容。

## 四步接入

1. **复制横幅**：把本目录 `assets/` 下的 `banner-light.png`（以及 GitHub 需要的 `banner-dark.png`）复制到你仓库的 `assets/sponsors/olithmrouter/`。`logo.png` 可选，标准区块不使用。
2. **选模板并替换占位符**：
   - GitHub 中文 README → `templates/github.zh-CN.md`
   - GitHub 英文 README → `templates/github.en.md`
   - Gitee 中文 README → `templates/gitee.zh-CN.md`
   - Gitee 英文 README → `templates/gitee.en.md`

   把两处 `{{OLITHM_LINK}}`（横幅链接与名称链接）都替换为审核通知中的项目专属链接；其余文字按原样保留。
3. **放到 README 顶部区域**：标题、徽章、一句话简介之后，正文第一节之前。区块只有三部分——标题、可点击横幅、固定介绍段——不加折叠容器、咨询行、专属福利段或其他赞助商表格。
4. **双平台核验**：GitHub 与 Gitee 都提交后，分别在浏览器无痕窗口打开仓库首页，确认赞助商区块直接显示、横幅能加载、链接带正确的 `utm_source`（`github` / `gitee`），再把两个 README 链接发给客服核验。

## 占位符速查

| 占位符 | 含义 | 必需 |
| --- | --- | --- |
| `{{OLITHM_LINK}}` | 审核通知中的项目专属链接 | 是，出现 2 次（横幅、名称）都要替换 |

## 专属链接

| 平台 | 链接格式 |
| --- | --- |
| GitHub | `https://olithm.com/?utm_source=github&utm_medium=sponsor&utm_campaign=<campaign>` |
| Gitee | `https://olithm.com/?utm_source=gitee&utm_medium=sponsor&utm_campaign=<campaign>` |

`<campaign>` 由 OlithmRouter 分配；如审核通知提供专属短链，以通知为准。同一平台同一 README 中，横幅与名称两处链接必须逐字一致。

## 交付前检查

- [ ] GitHub 与 Gitee 两个平台都已展示，位置都在标题 / 简介之后、正文第一节之前
- [ ] 中文 README 用中文模板，英文 README 用英文模板；双语仓库两边齐全
- [ ] 标题保留「赞助商 / Sponsors」
- [ ] 区块只有三部分：标题、可点击横幅、固定介绍段；没有 `<details>`、咨询行、`🎁 专属福利`、分隔线或其他赞助商表格
- [ ] 全文搜索不到 `{{`，HTML 注释已删除
- [ ] 横幅已提交到 `assets/sponsors/olithmrouter/`，两个平台都能加载；GitHub 同时有 `banner-light.png` 与 `banner-dark.png`
- [ ] GitHub 用 `<picture>` 切换深浅色；Gitee 用纯 Markdown 图片链接，没有 `<details>`、`<picture>`、`raw.githubusercontent.com`
- [ ] 固定文案完整、专属链接没有被改写；横幅与名称两处链接一致
- [ ] 已记录展示保留期（至少 30 天）与到期日

## English quick start

1. Copy `banner-light.png` (and `banner-dark.png` for GitHub) from [assets/](assets/) to `assets/sponsors/olithmrouter/` in your repository. `logo.png` is optional and not used by the standard block.
2. Pick [templates/github.en.md](templates/github.en.md) for GitHub or [templates/gitee.en.md](templates/gitee.en.md) for Gitee, and replace both `{{OLITHM_LINK}}` occurrences with the project-specific link from your approval notice.
3. Place the block after the README title, badges, and one-line intro, and before the first body section. Keep exactly three parts — heading, clickable banner, fixed description paragraph. Do not add `<details>`, an inquiry line, an exclusive-offer paragraph, or an other-sponsors table.
4. Verify both platforms in a private browser window: the block is shown directly, the banner loads, and both links use the assigned project-specific link (`utm_source=github` or `utm_source=gitee`). Send both README links for verification.

Full rules: [CREATORS.en.md](../CREATORS.en.md) · [SPONSOR-STANDARD.en.md](../SPONSOR-STANDARD.en.md)
