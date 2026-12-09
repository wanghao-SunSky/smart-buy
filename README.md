# smart-buy

**第一性原理反消费主义算账器 + 反 GEO 理性选购 & 日常账单瘦身 AI Agent Skill**

> 2026 年普通人攒不住钱，通常栽在三件事上：**大件不算机会成本、高频消耗品天天交包装与渠道税、小件网购被 AI 软文（GEO 投毒）和电商假好评收割。**  
> `smart-buy` 不讲“少喝奶茶”的抠门鸡汤——**大件算透数学账本，高频日常账单降维平替，耐用品用 AI + 浏览器扒穿假好评与品牌税。**

<p>
  <a href="https://wanghao-sunsky.github.io/smart-buy/"><strong>🧮 在线三合一算账器 ↗</strong></a> ·
  <a href="https://wanghao-sunsky.github.io/smart-buy/reader.html"><strong>📖 在线沉浸阅读全文 ↗</strong></a> ·
  <a href="https://wanghao-sunsky.github.io/smart-buy/reader.html#consumables"><strong>🍋 小青柠&amp;蛋白粉瘦身案例</strong></a> ·
  <a href="./skill/SKILL.md"><strong>🤖 安装 smart-buy Skill</strong></a> ·
  <a href="./README_EN.md"><strong>English</strong></a>
</p>

---

## 先看 4 个真实跑出来的省钱与避坑切片

### 1. 高频日常账单：把 ¥4.9/瓶小青柠汁降到 ¥1/杯（保留 90% 口感）
日常佐餐爱喝山姆/便利店小青柠汁？看着 280ml×6 瓶卖 ¥29.3 很便宜，换算成统一标尺 **`元 / 升`** 才发现高达 **¥17.4/L**（比山姆 1L 装还贵！），而且配料第一位还是苹果汁，你花 80% 的钱都在为瓶子和冷链运水买单。
- **`smart-buy` 降维解法**：直接买奶茶店同源 **100% NFC 冷冻小青柠原浆（1kg ¥25–¥35）** 1:10 兑冰水/苏打水（**¥0.8–¥1/杯**，保留约 90% 口感），怕麻烦就买 **100% 独立小条原液（¥1–¥1.5/杯）**——单这一项高频饮料习惯，**一年多攒 ¥2,000+**。👉 [看完整拆解](./examples/consumables-downgrade-cases.md)

### 2. 营养补剂拆底：买蛋白粉避开小桶 30% 溢价 + 排雷无证散装作坊
全球乳清原粉高度垄断于恒天然、哥兰比亚等少数上游乳企，多数品牌只是调味分装。`smart-buy` 强制按 **「元 / 克纯蛋白」** 算账并核查食安资质：
- 实测某大牌/国货 900g 小桶看似只要 ¥309–¥359，折算高达 **¥172–¥199/斤（¥0.48–¥0.52/克纯蛋白）**；反倒是原厂顶配 **ON 金标 5 磅（¥649 包税）** 只要 **¥143/斤（¥0.37/克纯蛋白）**，便宜近 **30%**；
- 同时反查到淘宝 **¥60/斤** 的低价散装原粉，但穿透资质发现**无 SC 证/无食品经营许可**，立刻标红劝退——**只砍营销税，绝不拿食品安全赌低价**。👉 [看完整实测对比表](./examples/consumables-downgrade-cases.md)

### 3. 耐用品反 GEO：一秒撕开京东“2 万+ 好评”混卖假老链接
2026 年直接问 AI 买什么，前几条基本全是品牌铺的 **GEO（AI 营销投毒）软文**。我们在选购百元榨汁机时，普通 AI 看到京东老链接有 **2 万+ 评价**就闭眼推荐；`smart-buy` 配合浏览器切进单 SKU 差评一眼抓包：
- **2 万+ 评价全是混卖的电热水壶，榨汁机对应 SKU 实际是 0 评价**；
- 跨平台扒出天猫官旗 4 条硬件硬伤（卡扣松动停机、动力弱、噪音大、部件氧化），**直接触发「劣质价格带熔断」**，拒绝矮子里拔将军，给出高硼硅玻璃迷你破壁机升级甜点方案。👉 [看完整熔断实录](./examples/juicer-meltdown-case.md)

### 4. 大件防返贫：为什么买房还完 30 年贷照样亏？买 20 万电车每天睁眼扣 ¥119
- **买房 30 年机会成本账**：一线 400 万房子（租售比 **1.67%**，同小区月租 ¥5,567），每还进去 100 万本金只是把“给银行的 3.05% 利息”换成了“压死自己本金的机会成本”。按最保守 2% 理财算，**熬到第 30 年还清贷款依然年亏 1.43 万，30 年累计比租房多亏 101.6 万**（按 4.5% 理财更是多亏 **255 万**）。
- **20 万纯电车每日出血账**：算上购置税、折旧、保险停车快充和 21 万现金的机会成本，咬牙开满 **8 年** 依然要 **4.35 万/年（每天睁眼不管开不开车先扣 ¥119）**；换成“工作日地铁打车 + 一年 15 个周末租 20 万级好车自驾”，**一年纯省 2 万–3 万，手里还多捏着 21 万活钱**。
- 👉 看不懂「机会成本」「租售比」？先读 [**3 分钟大白话图解教程**](./playbook/00-how-to-read-the-math.md)，再去 [**在线算账器**](https://wanghao-sunsky.github.io/smart-buy/) 填你所在城市的数。

---

## `smart-buy` 三大核心能力模式

| 模式 | 解决什么问题 | 核心武器 |
| :--- | :--- | :--- |
| **1. 日常账单瘦身 & 消耗品降维** | 优化你正在花的高频冤枉钱（饮料、咖啡、蛋白粉、日化、订阅） | 去水去包装（原浆/浓缩自兑）、按「单位有效成分」计价、食安 SC 资质红线、《年度账单瘦身对照表》 |
| **2. 耐用品反 GEO 理性选购** | 买小家电、数码、家居前排雷与去品牌税 | 四层反 GEO 防御墙 + B 站拆机字幕 + 京东单 SKU 差评穿透 + 1688 源头尺子 + 闲鱼吃灰雷达 + 三大硬门禁 |
| **3. 大件防返贫算账** | 买房、买车、¥2,000+ 大额消费前冷静算账 | 在线三合一交互算账器 + 机会成本/隐形折旧/单次使用成本模型 |

---

## 为什么必须配合浏览器 Skill（Playwriter / Playwright）？

纯靠大模型内置联网搜索，看不到登录态的京东单 SKU 差评、1688 真实运费、闲鱼转卖理由和 B 站字幕——**无浏览器工具只能发挥 ~30% 功力**，配合浏览器 Skill 才能达到 **100% 满血实勘**（严格只读，绝不下单）：

> `skill/SKILL.md` 已内置 **Step 0 前置检查**：如果你的 Agent 还没装浏览器操作工具，触发选品时会自动提示并引导你 1 分钟装好。

---

## 2 分钟满血安装

### 第 1 步：安装 `smart-buy` Skill

兼容 **Claude Code / Codex / Antigravity / OpenClaw / Cursor**：

```bash
git clone https://github.com/wanghao-SunSky/smart-buy.git

# 示例：Claude Code（Codex / Gemini 等宿主同理复制到对应 skills 目录）
mkdir -p ~/.claude/skills/smart-buy
cp smart-buy/skill/SKILL.md ~/.claude/skills/smart-buy/SKILL.md

# 可选：复制并编辑你的个人选品画像（城市、设备、预算红线）
cp smart-buy/skill/profile.example.md ~/.claude/skills/smart-buy/profile.md
```

> 使用 Cursor / ChatGPT Projects？直接复制 [`skill/SKILL.md`](./skill/SKILL.md) 全文粘贴到 Project Instructions / System Prompt 即可。

### 第 2 步：安装实勘拍档（强烈建议）

- **电商浏览器实勘（二选一）**：
  - **方案 A（最推荐）· [Playwriter](https://github.com/remorses/playwriter)** — 直接复用你本机已登录的 Chrome（免重复登京东/淘宝/1688/闲鱼），自带 `--patchright` 反风控拟人：
    ```bash
    npm install -g playwriter
    ```
    然后在 Chrome 应用店装上 **Playwriter** 扩展并在任意标签页点亮图标即可。
  - **方案 B（通用替代）· Playwright MCP**：
    ```bash
    claude mcp add playwright -- npx -y @playwright/mcp@latest
    ```
- **B 站拆机字幕/AI 总结/评论一键拍档（强烈推荐）· [bilibili-cli](https://github.com/jackwener/bilibili-cli)** — 一条命令直出视频字幕、官方 AI 总结与高赞课代表评论，避免浏览器抓取 B 站 Shadow DOM 评论区与 WBI 字幕接口时抓空：
  ```bash
  uv tool install bilibili-cli
  bili login   # 扫码登录一次即可解锁字幕与 AI 总结
  ```

### 第 3 步：直接这样使唤 AI

```text
# 场景 1：日常账单瘦身（把你常买的东西直接丢给它！）
用 smart-buy 帮我体检一下我现在的日常高频支出：每天喝两瓶 5 块的小青柠汁、每月喝 900g 装 320 块的乳清蛋白、每天一杯 18 块外卖美式，怎么在不明显降体验的前提下把年支出砍下来？
```

```text
# 场景 2：耐用品反 GEO 排雷选购
用 smart-buy 帮我挑一款两人用的高硼硅玻璃迷你破壁机，预算 200 左右，极度怕难洗。
```

```text
# 场景 3：大件防坑验钞机
用 smart-buy 帮我判断：准备花 3800 买一套露营装备，一年大概去 3 次，值不值得买？
```

---

## 项目文档与工具地图

- **先看懂账本逻辑**：[`playbook/00-how-to-read-the-math.md`](./playbook/00-how-to-read-the-math.md) — 小白 3 分钟大白话读懂租售比、机会成本、隐形折旧与填数方法
- **在线交互算账器**：[`docs/index.html`](https://wanghao-sunsky.github.io/smart-buy/) — 买房 30 年曲线 / 买车每日出血 / ¥2,000+ 防坑验钞机
- **核心选购与账单 Skill**：[`skill/SKILL.md`](./skill/SKILL.md) & [`skill/profile.example.md`](./skill/profile.example.md)
- **高频消耗品实战案例**：[`examples/consumables-downgrade-cases.md`](./examples/consumables-downgrade-cases.md) — 小青柠原浆降维 + 乳清蛋白按克计价与食安排雷
- **耐用品熔断实战案例**：[`examples/juicer-meltdown-case.md`](./examples/juicer-meltdown-case.md) — 识破 2 万+ 混卖假老链接并触发熔断
- **大件完整推导 & 7 大消费坑 & 反 GEO 指南**：[`01-big-ticket-math.md`](./playbook/01-big-ticket-math.md) · [`02-seven-traps.md`](./playbook/02-seven-traps.md) · [`03-anti-geo-guide.md`](./playbook/03-anti-geo-guide.md)

---

## 核心原则

反消费主义从来不是苦行僧式抠门，而是把钱精准花在刀刃上：
- **健康与精力底盘**（睡眠、干净食材、人体工学椅、短通勤）→ **大方买最好的**
- **直接增收的生产资料**（主力电脑、效率工具）→ **按 ROI 买好**
- **运水包装税、品牌 Logo 税、买完吃灰的多巴胺消费** → **用第一性原理一刀砍掉 70%–80%**

欢迎提交你用 `smart-buy` 跑出来的真实避雷《理性选购决策卡》或《账单瘦身案例》PR 到 `examples/`。

## License

[MIT](./LICENSE)
