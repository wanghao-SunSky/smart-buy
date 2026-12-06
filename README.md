# smart-buy

**反消费主义第一性原理算账器 + 反 GEO（AI 营销投毒）理性选购 Agent Skill**

> 2026 年普通人攒不住钱，一半栽在大件决策不算机会成本，另一半栽在小件消费被 AI 软文和电商刷单收割。  
> `smart-buy` 不讲“少喝 15 块奶茶”的抠门鸡汤——**大件用数学算透真实出血，小件用 AI + 浏览器自动扒穿假好评和品牌税。**

<p>
  <a href="https://wanghao-sunsky.github.io/smart-buy/"><strong>🧮 在线三合一算账器 ↗</strong></a> ·
  <a href="./playbook/00-how-to-read-the-math.md"><strong>📖 3 分钟白话看懂算账逻辑</strong></a> ·
  <a href="./skill/SKILL.md"><strong>🤖 安装 smart-buy Skill</strong></a> ·
  <a href="./README_EN.md"><strong>English</strong></a>
</p>

---

## 先看 3 笔颠覆直觉的真实账本

### 1. 买房：为什么熬到第 30 年还清房贷，你依然在年年净亏？
很多人以为“本金越还越少，后面利息没了就赚了”——**这只算了一半账。**  
你每往房子里还进去 100 万本金，欠银行的 3.05% 利息确实少了，但**压死在水泥里的你自己的钱多了 100 万**，这笔钱原本存国债（2%）或配红利指数（4.5%）每年都在生利息。

- 一线 **400 万**房子（租售比 **1.67%**，同小区月租 ¥5,567），不赌房价涨跌：
  - 按最保守 **2.0%** 理财算：第 1 年净亏 4.86 万，**哪怕熬到第 30 年贷款几乎还清，每年依然净亏 1.43 万**，30 年累计比租房多亏 **101.6 万**；
  - 如果你会理财（**4.5%**）：因为你拿 4.5% 的高收益钱去替 3.05% 的低息贷款，**越还亏得越惨**，30 年累计多亏 **255 万**。
- 👉 看不懂「机会成本」「租售比」？先读 [**3 分钟大白话图解指南**](./playbook/00-how-to-read-the-math.md)，再去 [**在线算账器**](https://wanghao-sunsky.github.io/smart-buy/) 填入你所在小区的真实房价和月租。

### 2. 买车：电车一公里只要 5 分钱？每天睁眼先扣 ¥119
90% 买 20 万纯电新车的人，只盯着充电便宜，却假装看不见**折旧 + 停车保险 + 21 万现金的机会成本**：
- 20 万纯电车落地交税 20.89 万，就算咬牙开满 **8 年**卖 3 万，年折旧 2.24 万 + 保险停车快充 1.70 万 + 2% 机会成本 0.42 万 = **每年烧 4.35 万（每天睁眼不管开不开车先扣 ¥119）**；如果 3 年就换新，**每天直接扣 ¥148**。
- 换个活法：工作日地铁+随手打车（¥1,000/月）+ **一年 15 个周末直接租 20 万级 SUV 自驾**（¥800/周末），全年总花费才 **2.4 万**——**每年净省 2 万–3 万，手里还一直捏着 21 万活钱生息**。

### 3. 日用网购：2026 年直接问 AI 买什么，基本等于直接进广告坑
以前是 SEO 污染百度，现在是 **GEO（面向大模型的营销软文投毒）污染所有 AI 搜索**。你问普通 AI 买什么好，它会一本正经复述品牌铺的“2026 十大推荐”，甚至把刷好评的假老链接推给你。

**我们用 `smart-buy` + 浏览器实勘跑出来的两个真实切片：**

| 场景 | 普通 AI 怎么坑你 | `smart-buy` + 浏览器实勘怎么救你 |
| :--- | :--- | :--- |
| **实战 1 · 拆穿“2 万+ 好评”假老链接**<br>（百元家用榨汁机，[完整实录](./examples/juicer-meltdown-case.md)） | 看到京东老链接标着 **2 万+ 评价**直接当高口碑爆款，照着软文硬推 ¥79–¥213 塑料随行杯 | 浏览器切进单 SKU 差评一眼抓包：**2 万+ 评价全是混卖的电热水壶，榨汁机本身是 0 评价新 SKU**；跨平台扒出天猫官旗 4 条硬件硬伤（卡扣松动停机、动力弱、噪音大、部件氧化），**直接触发「劣质价格带熔断」**，拒绝硬推并给出 ¥150–¥230 高硼硅玻璃迷你破壁机升级路线 |
| **实战 2 · 物理安全分层砍掉 60% 品牌税**<br>（机械/收纳/手机支架等无电热安全件） | 顺着电商直通车推 ¥129–¥199 网红联名款，满屏“航空级材质、旗舰手感” | 去形容词只留物理结构与重量，浏览器反查 **1688 源头同模具 1 件起批含运费底价（¥35–¥55）** + 闲鱼 99 新转卖价，把纯 Logo 溢价和真实硬件成本摊成一张《溢价透明账单》 |

---

## 为什么必须配合浏览器 Skill（Playwriter / Playwright）？

`smart-buy` 不是一段普通聊天提示词，而是一套**反 GEO 实勘工作流**。纯靠大模型内置联网搜索，拿不到需要登录态或动态渲染的电商一手数据：

| 运行模式 | 能做什么 | 真实效果 |
| :--- | :--- | :--- |
| **仅装 `smart-buy`（无浏览器工具）** | 需求拆解、去营销检索词、过滤软文、大件验钞机算账 | 发挥 **~30% 功力**（无法核验单 SKU 真实差评与 1688 运费，不会给出首选拍板） |
| **🔥 `smart-buy` + 浏览器 Skill（强烈推荐）** | 自动进 **B 站抓拆机字幕与课代表评论** → 穿透 **京东当前 SKU 差评/追评** → 核验 **1688 源头 1 件起批含运费底价** → 查 **闲鱼吃灰转卖理由**与**值得买历史低价** | **100% 满血实勘**（严格只读，绝不下单），可审计《理性选购决策卡》直接拍板 |

> `skill/SKILL.md` 内置了 **Step 0 前置检查**：如果你还没装浏览器操作工具，Agent 在执行选品前会自动提醒并引导你 1 分钟装好。

---

## 2 分钟完整安装（满血配置）

### 第 1 步：安装 `smart-buy` Skill

兼容 **Claude Code / Codex / Antigravity / OpenClaw / Cursor**：

```bash
git clone https://github.com/wanghao-SunSky/smart-buy.git

# 1) Claude Code
mkdir -p ~/.claude/skills/smart-buy
cp smart-buy/skill/SKILL.md ~/.claude/skills/smart-buy/SKILL.md

# 2) Codex / Gemini / 其他支持 Agent Skills 的宿主同理复制到对应 skills 目录
# 可选：复制并自定义你的城市、主力设备和预算红线
cp smart-buy/skill/profile.example.md ~/.claude/skills/smart-buy/profile.md
```

> 使用 Cursor / ChatGPT Projects？直接复制 [`skill/SKILL.md`](./skill/SKILL.md) 内容粘贴到 Project Instructions / System Prompt 即可。

### 第 2 步：安装浏览器实勘拍档（强烈建议二选一）

- **方案 A（最推荐）· [Playwriter](https://github.com/remorses/playwriter)** — 直接复用你本机已登录的 Chrome（免重复登京东/淘宝/1688/闲鱼/B 站），自带 `--patchright` 反风控拟人：
  ```bash
  npm install -g playwriter
  ```
  然后在 Chrome 网上应用店安装 **Playwriter** 扩展并在任意标签页点亮图标，把 Playwriter Skill 也装给你的 Agent 即可。
- **方案 B（通用替代）· Playwright MCP** — 适合 Claude Code / Cursor / Codex 快速接入无头或独立浏览器：
  ```bash
  # 示例：Claude Code 添加 Playwright MCP
  claude mcp add playwright -- npx -y @playwright/mcp@latest
  ```

### 第 3 步：直接这样使唤 AI

```text
用 smart-buy 帮我挑一款两人用的高硼硅玻璃迷你破壁机，预算 200 左右，极度怕难洗。
```

```text
用 smart-buy 帮我算算：准备办 5000 元健身年卡，或者花 3800 买一套露营装备，值不值得买？
```

---

## 项目文档与工具地图

- **先看懂账本逻辑**：[`playbook/00-how-to-read-the-math.md`](./playbook/00-how-to-read-the-math.md) — 小白 3 分钟大白话读懂租售比、机会成本、隐形折旧与填数方法
- **在线交互算账器**：[`docs/index.html`](https://wanghao-sunsky.github.io/smart-buy/) — 买房 30 年曲线 / 买车每日出血 / ¥2,000+ 防坑验钞机（内置白话解释与一键复制结论）
- **核心选购 Skill**：[`skill/SKILL.md`](./skill/SKILL.md) & [`skill/profile.example.md`](./skill/profile.example.md) — 四层反 GEO 防御 + 三大硬门禁 + 浏览器前置引导
- **大件完整推导**：[`playbook/01-big-ticket-math.md`](./playbook/01-big-ticket-math.md) — 一线买房 3 种剧本明细表 + 20 万纯电车 vs 租车全账本
- **7 大消费主义巨坑**：[`playbook/02-seven-traps.md`](./playbook/02-seven-traps.md) — 仪式感、预付年卡、免息分期、返还保险、焦虑课、社交信号税、隐形订阅
- **反 GEO 方法论**：[`playbook/03-anti-geo-guide.md`](./playbook/03-anti-geo-guide.md) — 5 大极难被批量造假的一手真话池
- **真实反坑实录**：[`examples/juicer-meltdown-case.md`](./examples/juicer-meltdown-case.md) — 识破 2 万+ 混卖假老链接并触发熔断全过程

---

## 核心原则

反消费主义从来不是苦行僧式的抠门，而是把钱花在真正提升人生杠杆的地方：
- **健康与精力底盘**（睡眠、饮食、人体工学椅、短通勤）→ **大方买最好的**
- **直接增收的生产资料**（主力电脑、效率工具）→ **按 ROI 买好**
- **买完爽三天就吃灰 / 折旧的多巴胺与面子税** → **狠心砍掉 80%，或先租 / 二手熬过 90 天**

欢迎提交你用 `smart-buy` 跑出来的真实避雷《理性选购决策卡》PR 到 `examples/`，一起扩大反 GEO 真话池。

## License

[MIT](./LICENSE)
