# OlithmRouter 创作者赞助 · Creator Kit

这个目录是 [OlithmRouter 创作者赞助计划](../CREATORS.md) 的可复制素材包：模板、完整示例和三张官方图片都在这里。版式规范见 [SPONSOR-STANDARD.md](../SPONSOR-STANDARD.md)（English: [SPONSOR-STANDARD.en.md](../SPONSOR-STANDARD.en.md)）。

## 目录

| 路径 | 说明 |
| --- | --- |
| [assets/banner-light.png](assets/banner-light.png) | 浅色 / 默认横幅，1600 × 340 PNG |
| [assets/banner-dark.png](assets/banner-dark.png) | 深色横幅，1600 × 340 PNG，仅 GitHub 版使用 |
| [assets/logo.png](assets/logo.png) | 官方方形标志，128 × 128 PNG |
| [templates/github.zh-CN.md](templates/github.zh-CN.md) | GitHub 简体中文模板（含占位符） |
| [templates/github.en.md](templates/github.en.md) | GitHub 英文模板（含占位符） |
| [templates/gitee.zh-CN.md](templates/gitee.zh-CN.md) | Gitee 简体中文模板（纯 Markdown） |
| [templates/gitee.en.md](templates/gitee.en.md) | Gitee 英文模板（纯 Markdown） |
| [examples/github-zh-CN/README.md](examples/github-zh-CN/README.md) | GitHub 简体中文完整示例（可预览） |
| [examples/github-en/README.md](examples/github-en/README.md) | GitHub 英文完整示例（可预览） |
| [examples/gitee-zh-CN/README.md](examples/gitee-zh-CN/README.md) | Gitee 简体中文完整示例（纯 Markdown，可预览） |
| [examples/gitee-en/README.md](examples/gitee-en/README.md) | Gitee 英文完整示例（纯 Markdown，可预览） |

> 示例中的 `Creator Demo` 和 `Example DevTools` 均为虚构，仅用于演示多赞助商表格；复制时请替换成自己的项目与真实赞助商。`assets/` 里的图片是正式素材；`examples/*/assets/sponsors/example-devtools/logo.png` 是演示用占位图，不要复制到你的仓库。

## 四步接入

1. **复制素材**：把本目录 `assets/` 下的 `banner-light.png`、`banner-dark.png`、`logo.png` 复制到你仓库的 `assets/sponsors/olithmrouter/`。
2. **选模板并替换占位符**：
   - GitHub 中文 README → `templates/github.zh-CN.md`
   - GitHub 英文 README → `templates/github.en.md`
   - Gitee 中文 README → `templates/gitee.zh-CN.md`
   - Gitee 英文 README → `templates/gitee.en.md`

   把 `{{OLITHM_LINK}}` 全部替换为审核通知中的项目专属链接；「想成为赞助商？」一行不需要就删掉；没有其他赞助商就删掉表格整段。
3. **放到 README 顶部区域**：标题、徽章、一句话简介之后，正文第一节之前；GitHub 保留 `<details open>`，Gitee 使用纯 Markdown 版。
4. **双平台核验**：GitHub 与 Gitee 都提交后，分别在浏览器无痕窗口打开仓库首页，确认赞助商区块可见、三张图片能加载、链接带正确的 `utm_source`（`github` / `gitee`），再把两个 README 链接发给客服核验。

## 占位符速查

| 占位符 | 含义 | 必需 |
| --- | --- | --- |
| `{{OLITHM_LINK}}` | 审核通知中的项目专属链接 | 是，出现 3 次都要替换 |
| `{{SPONSOR_CONTACT}}` | 你的赞助咨询链接 | 否，不招募其他赞助商就删掉该行 |
| `{{SPONSOR_CONTACT_LABEL}}` | Gitee 版联系入口的显示文字 | 否 |
| `{{SPONSOR_B_LINK}}` | 其他赞助商链接 | 否 |
| `{{SPONSOR_B_SLUG}}` | 其他赞助商素材目录名 | 否 |
| `{{SPONSOR_B_NAME}}` | 其他赞助商名称 | 否 |
| `{{SPONSOR_B_DESC}}` | 其他赞助商真实介绍 | 否 |

## 专属链接

| 平台 | 链接格式 |
| --- | --- |
| GitHub | `https://olithm.com/?utm_source=github&utm_medium=sponsor&utm_campaign=<campaign>` |
| Gitee | `https://olithm.com/?utm_source=gitee&utm_medium=sponsor&utm_campaign=<campaign>` |

`<campaign>` 由 OlithmRouter 分配；如审核通知提供专属短链，以通知为准。同一平台同一 README 中，横幅、名称、专属福利三处链接必须逐字一致。

## 交付前检查

- [ ] GitHub 与 Gitee 两个平台都已展示，位置都在标题 / 简介之后、正文第一节之前
- [ ] 中文 README 用中文模板，英文 README 用英文模板；双语仓库两边齐全
- [ ] 标题保留「赞助商 / Sponsors」
- [ ] 全文搜索不到 `{{`，HTML 注释已删除
- [ ] 三张图片路径为 `assets/sponsors/olithmrouter/...`，两个平台都能加载
- [ ] GitHub 为 `<details open>`；Gitee 没有 `<details>`、`<picture>`、`raw.githubusercontent.com` 图片
- [ ] 主赞助商为 OlithmRouter 横幅，其他赞助商只出现在下方表格
- [ ] 固定文案、专属链接没有被改写
- [ ] 已记录展示保留期（至少 30 天）与到期日

## English quick start

1. Copy `banner-light.png`, `banner-dark.png`, and `logo.png` from [assets/](assets/) to `assets/sponsors/olithmrouter/` in your repository.
2. Pick [templates/github.en.md](templates/github.en.md) for GitHub or [templates/gitee.en.md](templates/gitee.en.md) for Gitee, and replace every placeholder. Delete the sponsor inquiry line and the additional-sponsors table if you do not need them.
3. Place the block after the README title, badges, and one-line intro, and before the first body section. Keep `<details open>` on GitHub; use the plain-Markdown version on Gitee.
4. Verify both platforms in a private browser window: the block is visible, images load, and links use the assigned project-specific link (`utm_source=github` or `utm_source=gitee`). Send both README links for verification.

Full rules: [CREATORS.en.md](../CREATORS.en.md) · [SPONSOR-STANDARD.en.md](../SPONSOR-STANDARD.en.md)