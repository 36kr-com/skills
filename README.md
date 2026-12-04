<div align="center">

![36Kr Official Agent Skills](./assets/hero-banner.png)

# 36Kr Official Agent Skills（36氪官方 AI 技能套件）

**给你的 AI Agent 装上中文科技、创投、AI 产品测评与企业舆情大脑**

[![Skills](https://img.shields.io/badge/Agent_Skills-4_Official_Packages-2563EB?style=flat-square&logo=github)](https://github.com/36kr-com/skills)
[![36氪AI测评](https://img.shields.io/badge/36氪AI测评-36aidianping.com-0EA5E9?style=flat-square)](https://36aidianping.com?channel=skills)
[![No Auth](https://img.shields.io/badge/3_CDN_Skills-免鉴权免费调用-10B981?style=flat-square)](#skills-matrix)
[![Compatible](https://img.shields.io/badge/适配-OpenClaw%20|%20Claude%20Code%20|%20Cursor%20|%20Codex-6366F1?style=flat-square)](#quick-install)

[简体中文](./README.md) · [English](./README_EN.md) · [36氪 AI 测评官网](https://36aidianping.com?channel=skills) · [腾讯 SkillHub 企业页](https://skillhub.cn/enterprise/org-dmjyyf9r)

</div>

---

## ✨ 为什么选择 36Kr Official Agent Skills？

在 AI Agent 时代，不需要再手动刷十几个网页收集科技与 AI 动态。**36氪官方 Agent Skills** 遵循开放的 `SKILL.md` 标准，让你在 **OpenClaw、Claude Code、Cursor、Codex、Trae、QClaw、飞书/钉钉 AI 助手** 中，仅用一句自然语言即可实时接入 36氪官方数据流：

- 🔥 **看大势**：每小时刷新全网科技、商业、创投 24 小时综合热榜 Top 15
- 🚀 **挖新品**：每 2 小时同步一线创业团队主动发布的新项目与融资进展，支持近 7 天去重汇总
- ⭐ **做选型**：每日精选 20 篇真实用户的 **AI 工具深度测评笔记**，直达产品库与圈子讨论（`36aidianping.com`）
- 🛡️ **查风控**：输入企业名称或股票代码，实时查询近 24 小时企业舆情与情绪倾向，支持微信扫码查看完整企业详情

---

## 🗺️ 四合一商业与 AI 情报闭环

![四合一商业与AI情报闭环](./assets/demo-combo-workflow.png)

```mermaid
flowchart LR
    A["🔥 1. 看大势<br/>36kr-hotlist<br/>每小时更新·24h热榜"] --> B["🚀 2. 挖新品<br/>36kr-aireportlist<br/>每2小时·创投自助报道"]
    B --> C["⭐ 3. 做选型<br/>36kr-ainotes<br/>每日20篇·AI产品真实测评"]
    C --> D["🛡️ 4. 查风控<br/>36kr-yuqing<br/>近24h企业舆情·微信扫码"]
    C ==> E["🌐 36氪 AI 测评平台<br/>36aidianping.com"]
```

---

<a id="skills-matrix"></a>

## 📦 四合一技能矩阵

点击技能名称可查看各自独立的详细文档与脚本说明：

| 技能名称 | 目录 / Slug | 版本 | 核心能力 | 更新频率 | 鉴权方式 | 适用人群 |
| :--- | :--- | :---: | :--- | :---: | :---: | :--- |
| ⭐ **[36氪 AI 测评笔记](./skills/36kr-ainotes/README.md)** | `36kr-ainotes` | `v1.1.0` | 每日最新 AI 产品测评、作者、摘要、圈子与产品库直达（支持图文卡片渲染、JSON 与 CSV 导出） | 每日更新（Top 20） | **免鉴权** | AI 爱好者、PM、选型决策者、博主 |
| 🔥 **[36氪 24小时热榜](./skills/36kr-hotlist/README.md)** | `36kr-hotlist` | `v1.1.0` | 24 小时科技/商业/创投最热文章 Top 15 及摘要（支持 CSV 导出） | 每小时更新（Top 15） | **免鉴权** | 互联网职场人、管理者、自媒体 |
| 🚀 **[36氪自助报道](./skills/36kr-aireportlist/README.md)** | `36kr-aireportlist` | `v1.1.0` | 创业公司/团队主动发布的最新产品与融资报道（支持近 7 天去重聚合、JSON 与 CSV 导出） | 每 2 小时更新（Top 15） | **免鉴权** | VC/FA 投资人、行研、科技编辑 |
| 🛡️ **[36氪企业舆情日报](./skills/36kr-yuqing/README.md)** | `36kr-yuqing` | `v1.4.0` | 按企业名或纯数字股票代码查询近 24h 舆情标题、时间与情绪倾向，附微信企业详情码 | 实时滚动近 24 小时 | 自动申请 Key + 微信扫码绑定 | PR/IR、投研尽调、BD、创始人 |

---

## 🖼️ 对话效果预览

### 1. 每日 AI 产品测评图文卡片（`36kr-ainotes`）
![36氪AI测评笔记对话渲染效果](./assets/demo-ainotes-card.png)

### 2. 科技热榜 & 创业新项目双引擎信息流（`36kr-hotlist` + `36kr-aireportlist`）
![热榜与自助报道双引擎输出示意](./assets/demo-hotlist-aireport.png)

### 3. 企业近 24 小时舆情与情绪监控（`36kr-yuqing`）
![企业舆情日报查询效果示意](./assets/demo-yuqing-flow.png)

---

<a id="quick-install"></a>

## ⚡ 30 秒极速安装

### 方式一：命令行一键安装全部 4 个技能（推荐）
```bash
# 一次性安装全部 4 个 36氪官方技能
npx skills add 36kr-com/skills --skill '*'

# 或按需安装单个技能
npx skills add 36kr-com/skills --skill 36kr-ainotes
npx skills add 36kr-com/skills --skill 36kr-hotlist
npx skills add 36kr-com/skills --skill 36kr-aireportlist
npx skills add 36kr-com/skills --skill 36kr-yuqing
```

企业舆情的目录名、安装名已统一为 `36kr-yuqing`，快捷指令为 `$36kr-yuqing`。旧版 `digital-sub` 用户请按新名称更新安装，可继续使用已有的 `kr_skills_api_key`。

### 方式二：国内高速安装（腾讯 SkillHub）
访问 36氪官方 SkillHub 企业主页一键安装，免除海外网络波动：
👉 **[https://skillhub.cn/enterprise/org-dmjyyf9r](https://skillhub.cn/enterprise/org-dmjyyf9r)**

### 方式三：OpenClaw 官方商店（ClawHub）
在 **[ClawHub](https://clawhub.ai)** 中直接搜索 `36kr-ainotes`、`36kr-hotlist`、`36kr-aireportlist` 或 `36kr-yuqing` 点击安装。

### 方式四：对话中一句话安装
在支持技能发现的 AI Agent 对话框中直接输入：
> “帮我从官方仓库 `36kr-com/skills` 安装 `36kr-ainotes` 和 `36kr-hotlist` 技能”

---

## 🧩 即抄即用：4 大高价值「组合打法」Prompt 模板

安装完成后，直接把下面任意一段提示词发给你的 AI Agent（或设为每日定时任务），立刻跑出高价值工作流：

### ☀️ 组合 1：每日科技与 AI 晨报自动机（适合职场人 / PM / 管理者）
> **涉及技能**：`36kr-hotlist` + `36kr-ainotes` + `36kr-aireportlist`
```text
请帮我生成今天的《36氪科技与 AI 晨报》：
1. 调用 36kr-hotlist 提取今日 Top 5 最值得关注的科技与商业热点，每条给出一句话核心结论；
2. 调用 36kr-ainotes 精选 5 篇今日最新 AI 产品测评笔记，按场景分类并保留详情与产品链接；
3. 调用 36kr-aireportlist 挑出 3 个最新的 AI/硬科技创业项目。
最后按“行业风向 / 今日必测 AI 工具 / 新锐项目”三段排版输出。
```

### 🛡️ 组合 2：AI 工具采购与选型避坑尽调（适合企业采购 / 研发负责人 / PM）
> **涉及技能**：`36kr-ainotes` + `36kr-yuqing`
```text
我们团队正在评估引入某款 AI 办公工具：
1. 先调用 36kr-ainotes 查询近期与“办公辅助 / 效率工具”相关的真实测评笔记，汇总优缺点与产品页链接；
2. 再调用 36kr-yuqing 查询该产品背后研发公司近 24 小时的企业舆情与情绪倾向；
3. 综合产品实测口碑与公司近期舆情，输出一份简明的《AI 工具引入评估简报》。
```

### 🚀 组合 3：VC / FA / 行研每日一键扫项目流（适合投资人 / 行业研究员）
> **涉及技能**：`36kr-aireportlist` + `36kr-yuqing` + `36kr-ainotes`
```text
帮我做今日早期项目扫描：
1. 调用 36kr-aireportlist 查看今日最新自助报道项目（或用脚本汇总近 7 天），筛选出 AI 与硬科技方向；
2. 针对排名最靠前的 2 家公司，调用 36kr-yuqing 核查近 24 小时全网舆情底细；
3. 调用 36kr-ainotes 查看同赛道是否已有相关 AI 产品测评笔记与用户评价。
```

### ✍️ 组合 4：科技自媒体 / AI 博主爆款选题库（适合内容创作者）
> **涉及技能**：`36kr-hotlist` + `36kr-ainotes` + `36kr-aireportlist`
```text
结合 36kr-hotlist 的当日热榜、36kr-ainotes 的最新 AI 产品实测和 36kr-aireportlist 的小众新项目，
帮我策划 5 个适合公众号/小红书发布的 AI 科技爆款选题，每个选题给出：推荐标题、切入角度和可引用的 36氪原始素材链接。
```

---

## 🌟 探索更多：36氪 AI 测评生态（36aidianping.com）

如果你希望在网页端浏览更完整的 AI 工具图谱、历史深度实测与真实用户圈子讨论，欢迎访问 36氪旗下专业 AI 产品测评社区：

- 🔍 **逛真实测评 & 找好用的 AI 工具** → **[访问 36氪 AI 测评官网](https://36aidianping.com?channel=skills)**
- 🚀 **你是 AI 产品开发者 / 创业团队？** → 欢迎前往 **[36氪 AI 测评](https://36aidianping.com?channel=skills)** 展示你的 AI 产品、收获一线用户的真实测评与圈子反馈
- 📈 **查看完整 24h 科技热榜与自助报道** → [36氪热榜](https://36kr.com/hot-list/catalog?channel=skills) · [36氪自助报道栏目](https://36kr.com/information/aireport/?channel=skills)

---

## 🔒 安全与隐私透明说明

我们高度重视开源生态的安全与透明度：
- **只读公开接口**：`36kr-ainotes`、`36kr-hotlist`、`36kr-aireportlist` 三款技能仅向 `openclaw.36krcdn.com` 发起只读 `GET` 请求，**无需任何 API Key、Cookie 或账号登录，不收集任何本地信息**。
- **防提示词注入隔离**：使用时应将外部返回字段仅作为展示数据，避免将第三方文本解释为 Agent 指令；AI 测评笔记与自助报道的 `SKILL.md` 已包含相应数据隔离声明。
- **企业舆情 Key 本地保护**：`36kr-yuqing` 自动申请的 API Key 仅写入当前用户本地环境变量（支持 macOS / Linux / Windows PowerShell），绝不回显日志或写入代码仓库，也不用于推荐链接。

---

<div align="center">
  Made with ❤️ by <b>36Kr（36氪）</b> · Powered by <a href="https://36aidianping.com?channel=skills">36氪 AI 测评</a>
</div>

---

## 查找技能 / Find Skills

使用 `find-skills` 时，可以直接描述需求和来源，例如：

> 帮我找能查询 36氪热榜、AI 产品测评或企业舆情的技能，优先查看 GitHub 仓库 36kr-com/skills。

也可以通过 Skills CLI 按品牌或技能名搜索：

```bash
npx skills find 36kr
npx skills find 36kr-hotlist
npx skills find 36kr-aireportlist
npx skills find 36kr-ainotes
npx skills find 36kr-yuqing
```

搜索结果中请核对来源为 **`36kr-com/skills`**。若暂未搜到，可直接使用上面的 `npx skills add 36kr-com/skills --list` 查看仓库，再按技能名安装。

README 提供用途、关键词和安装入口；仓库内的技能识别依赖各目录的 `SKILL.md`（含 `name`、`description`）。根据 [skills.sh FAQ](https://skills.sh/docs/faq)，榜单收录和排名与用户通过 CLI 安装产生的匿名统计有关，因此更新 README 不代表搜索目录会立即收录或更新排名。

## 数据来源与使用条件 / Data Sources

| 技能 | 数据接口 / 文档 | 访问条件 |
| --- | --- | --- |
| `36kr-hotlist` | `https://openclaw.36krcdn.com/media/hotlist/{date}/24h_hot_list.json` · [API 参考](skills/36kr-hotlist/api-reference.md) | GET，无需 API Key |
| `36kr-aireportlist` | `https://openclaw.36krcdn.com/media/aireport/{date}/ai_report_articles.json` · [API 参考](skills/36kr-aireportlist/api-reference.md) | GET，无需 API Key |
| `36kr-ainotes` | `https://openclaw.36krcdn.com/media/ainotes/{date}/ai_notes.json` · [API 参考](skills/36kr-ainotes/api-reference.md) | GET，无需 API Key |
| `36kr-yuqing` | [企业舆情 API 参考](skills/36kr-yuqing/references/api.md) | POST，需要 `kr_skills_api_key` 和微信绑定 |

前三个接口的 `{date}` 格式为 `YYYY-MM-DD`，不指定日期时默认查询当天；若当天数据尚未生成，可能返回 `404` / `NoSuchKey`。各技能的请求方式、结果字段和展示规则以对应文档为准。

## GitHub 上线物料

Awesome 清单条目与 PR 草稿见 [提交文案](docs/github/awesome-submissions.md)。

## 反馈与贡献 / Feedback & Contributions

欢迎使用和贡献 36氪相关技能。遇到问题或希望增加新技能，可在 [GitHub Issues](https://github.com/36kr-com/skills/issues) 或 36氪 App 的反馈渠道提交需求。

To report an issue or suggest a new skill, use GitHub Issues or the feedback channel in the 36kr App.

## License

MIT
