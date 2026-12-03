# 静水 (jingshui) 📈 — 选股方法论 + 财报分析 Skill

> A Claude Code Skill that distills the investment methodology of Zhihu professional investor **静水2008** into an actionable knowledge framework, plus a financial-report analysis workflow modeled on his report-reading series. / 体系化提炼职业投资人「静水2008」的选股方法论,并复刻其「财报记录」系列的单标的财报分析框架。

<p align="center">
  <a href="LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-blue.svg"></a>
  <img alt="Platform" src="https://img.shields.io/badge/platform-Claude%20Code-7c3aed.svg">
  <img alt="Language" src="https://img.shields.io/badge/content-中文-red.svg">
  <img alt="Status" src="https://img.shields.io/badge/status-learning--use--only-orange.svg">
</p>

---

## 📖 项目简介

这是一个 [Claude Code](https://claude.com/claude-code) 技能（Skill），包含**三大功能**：

- **功能一 · 选股方法论**：向 Claude 询问股票投资、选股、买卖时机、仓位、投资学习路径、普通人理财等问题时，Claude 按一套结构化的投资框架作答。
- **功能二 · 财报分析**：给定公司名 / 代码或财报 PDF（如"用静水的方法分析XX公司中报"），Claude 按静水「财报记录」系列的六段式框架产出分析报告，并用筛选清单给出"过 / 不过"结论。数据获取可联动 `cninfo-disclosure`（下载财报正本）、`hithink-finance-query`（增速验证）等技能。
- **功能三 · 选股执行 SOP**：财报季每日筛选（40% 闸门→倒推单季→六判别→定性 10 问→比较矩阵→"参与/只跟踪/阅"三档结论）、历史大牛股复盘、10 份仓位规则执行，见 `references/选股操作手册.md`。

框架提炼自知乎职业投资人 **静水2008**（主页 [zhihu.com/people/ban-ma-ban-ma-30-2](https://www.zhihu.com/people/ban-ma-ban-ma-30-2)，约 10 万粉丝、19 万赞同）的 271 条公开回答 + 27 篇专栏文章＝298 条（含 4 篇财报记录系列、10 篇超预期财报跟踪；最近抓取于 2026-11-29）。

**它不是 298 篇原文的堆砌**，而是把散落的内容提炼为可执行的体系：核心理念、术语、选股方法论、识别清单、买卖纪律、周期仓位思维、雷区、学习书单，以及单标的财报分析的执行模板。

---

## 🧠 核心框架速览

| 维度 | 要点 |
|------|------|
| **一句话理念** | 找到当下最景气行业里核心受益、市场认可的超级成长股（α），回调时分仓介入，对了死拿、错了砍掉 |
| **反者道之动** | 与小散全面反向的 11 条对照清单（恐低不恐高/下跌割肉上涨浮盈加仓/只买超级强势股…）；散户优势=比机构快 3-6 个月，机构是抬轿的朋友 |
| **各时代主线** | 吃药喝酒(19-20)→新能源(21-23)→AI泛科技(24-26)→机器人(下一个)；核心 α＝创新高+持续超预期+板块效应；旧主线被新主线虹吸 |
| **投资模式五分法** | 短线题材 / 短线技术分析 / **中线成长价投(作者主做)** / 长线股权红利 / 长线股权垄断 |
| **三种选股法** | 成长选股（彼得·林奇路线）/ 财报选股（巴菲特·芒格路线）/ 周期选股 ＋ **产业对标法** |
| **核心因子清单** | v2「最精髓 7 条」(2026-11-11，497 赞)：三线增速>40% / 新品新市场+持续性 / 收入利润创历史新高 / 逐季持续超预期 / 股价趋势匹配 / 行业最优 / 商业模式有想象力；并入初版：管理层认同 / 逻辑不可证伪 / 机构偏好 / 政策第一行业 |
| **5 不买清单** | 亏损股 / 主营增速<40% / 没创一年新高 / 无新产品新市场 / 无强供求矛盾——一票否决 |
| **趋势投资定位** | 本质=基本面投资(股价=EPS×PE，不需看图看量)；看见>分析；最适合散户；纯价投三难点；三弯路 |
| **买卖纪律** | 持盈止损——截断亏损、让利润奔跑；不做 T、不短炒；止损不止盈；**卖点四分法**(2026-11-17)：基本面趋势改变 / 遇到更好的跳仓 / 发现看错了 / 新手固定止损；回调判别 40%/60% 线 |
| **风险红线** | 不加杠杆、不单吊单只（药明康德满融爆仓教训）；分仓分批 |
| **周期仓位** | 高切低是伪命题；关注被错杀优质蓝筹的戴维斯双击；万物皆周期 |
| **雷区** | 技术分析、缠论、短线做 T、高位炒概念、景气下行行业、捡便宜买垃圾股、加杠杆/单吊 |
| **普通人退路** | 存银行 + 红利股 + 指数 ETF |
| **真假大V标准** | 不收费/不写每日复盘/不炒短线/不看图/不做粉丝维护/参与过新能源+AI两波趋势 |

完整内容见 [`SKILL.md`](SKILL.md)。

---

## 📁 目录结构

```
jingshui/
├── SKILL.md        # 主文件：功能路由 + 选股方法论体系 + Claude 应用指南
├── references/
│   ├── 财报分析框架.md   # 功能二：六段式模板 + 分析口径 + 数据获取工作流
│   └── 财报范例/        # 静水 4 篇财报记录原文（few-shot 范例）
├── 原文索引.md      # 298 条内容的元数据目录（摘要/赞数/时间/原文链接）
├── scripts/
│   └── build_collection.py  # 从 MediaCrawler JSON 重建「原文索引.md」+ 全文合集
├── docs/plans/     # 设计文档
├── README.md       # 本文件
└── LICENSE         # MIT
```

---

## 🚀 安装与使用

### 安装

将本目录复制到 Claude Code 的 skills 目录：

```bash
git clone https://github.com/Ming-H/jingshui.git
cp -r jingshui ~/.claude/skills/
```

### 使用

安装后直接对 Claude 提问即可，Claude 会自动识别并调用：

```
用静水的体系，普通人该怎么开始理财？          # → 功能一：选股方法论
怎么找到超级成长股？
财报季该重点看什么？
什么时候该卖出？
用静水的方法分析一下XX公司的中报             # → 功能二：财报分析
帮我按静水框架分析 002XXX 的业绩预告，PDF 在 ~/Downloads/xxx.pdf
```

---

## ⚠️ 重要声明 / Disclaimer

- **非投资建议**：本技能内容为静水2008 个人观点与方法论的整理，**不构成任何投资建议**。金融市场有风险，决策请自负。
- **内容归属**：投资方法论与观点的版权归原作者 静水2008 所有。本仓库为对公开内容的学习性总结（summary / study notes），并保留指向原文的链接（见 `原文索引.md`）。如有异议，请联系仓库所有者删除。
- **主观性提示**：原作内容带有较强主观色彩与自我推崇，部分表述（如天赋论、a9/a10 财富叙事）需批判性看待。
- **不荐股**：本技能不提供任何具体标的的买卖建议，涉及个股时只引导到方法论与财报验证。
- **仅供学习研究**，请遵守所在地法律法规与目标平台的使用条款。

---

## 📜 许可证

本仓库的技能结构与文档以 [MIT License](LICENSE) 开源。

> 其中所整理的投资知识内容归属原作者 静水2008，本仓库以「学习笔记 / 摘要」形式呈现并标注来源，仅用于个人学习与研究。

---

## 🙏 致谢

- 内容来源：[静水2008](https://www.zhihu.com/people/ban-ma-ban-ma-30-2) 于知乎发表的公开回答与专栏。
- 数据采集工具：[MediaCrawler](https://github.com/NanmiCoder/MediaCrawler)。


---

## invest 技能家族

本技能是个人投资研究技能族 **invest** 的成员（本地 monorepo 开发、按单品仓发布，全族数据流：发现→跟踪→决策）。

| 仓库 | 角色 | 说明 |
|---|---|---|
| [earnings-reader](https://github.com/Ming-H/earnings-reader) | 季频任务·财报筛选 | 财报披露期对指定日期跑确定性流程：40%三线闸门→近4季三线明细→飞书监测日报+台账，无模型判定 |
| [a-share-review](https://github.com/Ming-H/a-share-review) | 日频哨兵·盯盘复盘 | 大盘三板块复盘/关注标的全息卡/公告雷达解读+昨日观察回检，产飞书复盘文档 |
| [tenscreener](https://github.com/Ming-H/tenscreener) | 判定引擎·十倍股分级 | 单标的五问漏斗判定（时代β/行业β/个股α/发现度/风险）+ watch/track 跟踪，Stage1 三线40%硬闸 |
| [本仓](https://github.com/Ming-H/jingshui) | 方法论·总典 | 静水2008 投资体系：选股方法论/六段式财报分析/选股执行SOP |
| [can-slim](https://github.com/Ming-H/can-slim) | 方法论·体检典 | 欧奈尔《笑傲股市》CAN SLIM 七要素清单 |
| [lynch](https://github.com/Ming-H/lynch) | 方法论·透镜典 | 彼得·林奇六分类/估值尺/避雷清单 |
| [cninfo-disclosure](https://github.com/Ming-H/cninfo-disclosure) | 数据底座 | 巨潮财报/招股书 + 港交所 + 东财券商研报 PDF 供给 |

**安装**（Claude Code 只认平铺一层 `skills/<名>/SKILL.md`）：

```bash
# 用户级
git clone https://github.com/Ming-H/jingshui.git ~/.claude/skills/jingshui/
# 或项目级
git clone https://github.com/Ming-H/jingshui.git <你的项目>/.claude/skills/jingshui/
```

> 仅供学习研究，不构成投资建议。
