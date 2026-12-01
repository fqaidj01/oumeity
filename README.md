# 迷迭香庄园 · ROSEMARY COTTAGE (GitHub Pages)

一套 **欧美田园风（英伦科茨沃尔德 × 普罗旺斯自然杂志美学）** 的纯静态 GitHub Pages 站点，内置 **300 款实测可直达官网的 AI 工具**、**7 大主题专栏页面** 以及专属绘制的阳光田园庄园插画背景。

## 页面结构
- `index.html` — 庄园首页（阳光木屋 Hero、四季创作日历互动、首页 300 工具预搜与 24 款精选、6 款田园色票、两篇深度长文特稿、三档工具对比表、FAQ）
- `garden-300.html` + `tools-300.js` — **300 款 AI 工具大温室总图录**（15 大分类 × 每类 20 款 = 300 款，支持关键词实时搜索、免费/开源勾选、卡片/表格双视图）
- `pastoral-prompts.html` — 田园画室（10 组欧美庄园水彩、油画、胶片与植物博物志一键复制 Prompt）
- `cinema-meadow.html` — 牧场放映厅（20 款 AI 视频大模型全量横评 + 慢生活 Vlog 流水线）
- `folk-studio.html` — 谷仓音乐与声优室（40 款配音与编曲工具 + 原声吉他/民谣 Suno V4 咒语）
- `herbarium-wiki.html` — 草本博物志（零幻觉健康科普四步 RAG 工作流 + 成人百科信源 + 慢生活护眼作息手账）
- `cottage-stack.html` — 木屋工坊（ComfyUI + Ollama + n8n 开源栈 + GitHub Pages / Cloudflare 免费部署指南）

## GitHub Pages 部署
1. 新建公开仓库，将本文件夹内所有文件（含 `.nojekyll` 与 `assets/meadow-hero.jpg`）上传至 `main` 分支根目录。
2. 打开 `Settings → Pages` → 选择 `Deploy from a branch` → `main / (root)` → 点击 **Save**，约 1 分钟即可访问。
