# Prompt Pantry

一个在本地管理、检索和复用 AI 提示词模板的开源小工具。

## ❤️ 赞助商

<p align="center"><a href="https://olithm.com/?utm_source=github&utm_medium=sponsor&utm_campaign=prompt-pantry"><img src="assets/sponsors/olithmrouter/banner.png" alt="OlithmRouter" width="100%"></a></p>

**[OlithmRouter](https://olithm.com/?utm_source=github&utm_medium=sponsor&utm_campaign=prompt-pantry)** —— 由 OLITHM 运营的统一 LLM API 中转网关，致力于为开发者提供统一、透明、省心的多模型接入体验。一个账号、一把 API Key、一个入口，即可调用 GPT、Claude、Gemini 等主流模型，无需为每个模型分别注册、充值或维护不同的接入方式；同一个网关支持 OpenAI 兼容、Anthropic Messages 与 Gemini 三种协议，适配 Claude Code、Codex、Gemini CLI、OpenCode 等 AI 编程工具，通常只需修改 Base URL 即可接入。同一模型可连接多个上游，在上游断线、报错或超时时自动尝试切换；请求默认对 API Key、私钥、邮箱、手机号等敏感信息脱敏（福利或明确标注记录数据的分组除外），调用用量、费用与耗时可在控制台逐条核对。无论是日常开发、团队协作还是企业生产环境，都能在一个控制台里管理 Key、分组、额度与账单。

## 项目简介

Prompt Pantry 把散落在聊天记录、文档和代码注释里的提示词整理成可搜索的模板库，支持标签、变量占位符和一键复制。所有数据保存在本地，不需要注册账号。

## 功能

- 按标签、关键词和最近使用时间检索模板
- 模板变量填写后一键复制最终提示词
- 导入、导出 JSON，方便在团队内共享模板库

## 快速开始

```bash
git clone https://github.com/YOUR-ACCOUNT/prompt-pantry.git
cd prompt-pantry
npm install
npm run dev
```

## 许可证

MIT
