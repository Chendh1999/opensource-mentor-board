# 开源导师 · 项目看板

> **每周从 GitHub 精选 10 个「AI 应用型」开源项目，汇总成一个可搜索、可筛选、能看懂的看板。**
> 每个项目都有：中文一句话摘要 · star / 最近更新 / 许可证 · 场景分类 · **国内同类产品（不用 VPN 就能访问）** · **产品经理可借鉴点** · 历次入选记录。

**🔗 在线看板：<https://chendh1999.github.io/opensource-mentor-board/>**（纯静态页面，电脑/手机浏览器直接打开即可，无需安装）

![看板首页截图](screenshot.png)

---

## 这个项目解决什么问题

- **GitHub 上 AI 项目太多，但按「能不能上手用」找起来很难。** 这里每周只挑 10 个**面向用户的产品型项目**（不是框架、不是库、不是纯 prompt 合集），并给一个好理解的中文摘要。
- **很多热门项目是英文的，还要翻墙。** 每个项目都配了「**国内同类产品**」：中国大陆能直接打开的商用产品、它们各自的能力与差异，以及一条**从产品经理视角出发的可借鉴点**（功能取舍、交互流程、付费模式、合规、生态集成）。
- **历史清单不好翻。** 每期候选清单都自动汇入同一个看板：按分类分列、可搜索、可筛选，点开能看到这个项目历次入选时的完整记录。

## 看板能做什么

| 能力 | 说明 |
|---|---|
| 🗂 分类看板 | 12 个分类分列展示：短剧 / 漫剧、短视频 / 剪辑、翻译 / 配音 / 字幕、数字人 / 虚拟形象、PPT / 演示、表格 / 办公套件、产品分析 / 增长实验、无代码 / 自动化工作流、项目管理 / 团队协作、写作 / 提示词、电商 / 跨境出海、AI 工作台 / Agent 工具 |
| 🔍 搜索 | 项目名、摘要、分类、GitHub topics、**国内竞品名**都能搜（比如搜「飞书」「神策」「剪映」会命中对应的开源项目） |
| ⚙️ 筛选 | 线路（主业线 / 副业线）、分类、入选周、许可证、语言、形态（应用 / Agent 技能包）、多次入选、只看收藏 |
| 📐 视图与分组 | 看板视图可按分类 / 线路 / 周 / 不分组；另有表格视图；多种排序；一键导出 CSV |
| 📄 详情抽屉 | 摘要 + GitHub 原简介、Star / 最近 push / License / 语言、**国内同类 + PM 可借鉴**、topics、历次入选时间线、GitHub / 官网直达链接 |
| ⭐ 个人标记 | 收藏、想学 / 已选 / 跳过（存在浏览器本地）；筛选状态写入 URL，可分享 |
| 📱 移动端 | 响应式布局；手机上分类横向滑动、看板列 86vw 滑动切换 |

## 每周的 10 个项目是怎么选的

1. **两条线、各 5 个**：主业线面向产品经理（AI presentation / AI spreadsheet / product analytics / A/B testing / no-code / product management / AI office），副业线面向 AI 内容创作（AI short video / AI short drama / AI video translation / AI dubbing / AI avatar / AI writing / photo restoration / AI ecommerce）。场景词每周轮换，不按技术栈选项目。
2. **硬指标来自 GitHub**：通过 GitHub 搜索 API 取 `stars:>500` 且 30 天内有 push 的仓库，再取 REST 元数据（star、最近 push、license、homepage）；**摘要**由 README 前段提炼成中文一句话。
3. **往期去重**：凡是往期正式列过、或已在备注里出现过的项目不会重复进主表；Agent 技能包、开发框架、与场景无关的仓库不列入主表。
4. **每行固定 7 列**：`# | 项目 | 一句话摘要 | star | 最近 push | license | 国内同类`。第 7 列格式为 `产品A（定位/能力）、产品B（差异）｜借鉴：一句 PM 可借鉴点`。

## 数据与文件说明

本仓库是看板的**静态发布产物**（GitHub Pages 直接托管）：

| 文件 | 说明 |
|---|---|
| `index.html` | 看板单页应用（原生 JS/CSS，无框架无构建步骤） |
| `board.json` | 看板全部数据：`stats` / `categories` / `weeks` / `projects`（每个项目含 `category`、`weeks`、`desc`、`domestic`、`stars`、`pushed`、`license`、`topics`、`tags`、`history` 等） |
| `screenshot.png` | 看板首页截图（本 README 使用） |
| `404.html` | Pages 回退页（与 `index.html` 相同） |
| `.nojekyll` | 告诉 GitHub Pages 不做 Jekyll 处理 |

`board.json` 里单个项目的主要字段：

```json
{
  "id": "hugohe3/ppt-master",
  "repo": "hugohe3/ppt-master",
  "category": "ppt",
  "lines": ["主业"],
  "weeks": ["2026-W34", "2026-W45"],
  "desc": "给 AI 一份文档或一个主题，直接产出「原生」可编辑 PPTX…",
  "domestic": "Kimi PPT 助手、讯飞智文、WPS AI 演示、AiPPT、百度文库｜借鉴：直接产出原生 PPTX（母版、图表可改）才是交付标准…",
  "stars": 73016, "pushed": "2026-11-03", "license": "MIT",
  "github": "https://github.com/hugohe3/ppt-master",
  "homepage": "https://…", "language": "Python", "topics": ["…"],
  "tags": ["多次入选", "有国内对标"],
  "history": [{"week": "2026-W34", "line": "主业", "desc": "…", "domestic": "…"}]
}
```

本地预览：在仓库目录下起任意静态服务器即可，例如 `python3 -m http.server 8000` 然后打开 `http://127.0.0.1:8000/`。

## 更新机制

- 每周一在本机生成新一期候选清单（markdown，7 列表格）→ 自动重建 `board.json` 与 `index.html` → 通过 **GitHub REST API** 推送到本仓库 → GitHub Pages 自动发布。
- 因此这里的内容按周更新；页面打开时每 60 秒会静默检查 `board.json` 是否有更新。
- 看板视觉参考 Linear 2026 设计改版（更平静的界面、结构被感受而非被看见）与 Vercel Web Interface Guidelines（focus-visible、URL 作为状态、移动端 44px 触控与 16px 输入字号、prefers-reduced-motion）。

## 说明与免责

- 摘要、分类、**国内同类与可借鉴点**均为 AI 根据项目 README 与公开信息整理，**具体功能、价格、公司归属请以官方页面为准**；内容仅供学习与调研参考，不构成选型或投资建议。
- 「国内同类」只列中国大陆可直接访问的产品，不代表任何推荐、背书或合作关系。
- Stars / 最近 push / License 为抓取时的 GitHub 数据快照，会随每周更新刷新。
- 如果你是这个列表里某个项目的作者，不希望被收录或希望修正描述：欢迎开 Issue 或 PR。

## 反馈

- 发现分类不准、国内对标写偏、链接失效 → 直接开 [Issues](https://github.com/Chendh1999/opensource-mentor-board/issues)。
- 想看某个项目的 9 节深度报告（定位 / 同类对比 / 核心概念 / 快速上手 / Demo / 常见坑 / 术语表等）→ Issue 里点名项目即可。
