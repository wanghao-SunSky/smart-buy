# smart-buy · 第一性原理反消费主义与反 GEO 理性选购工具箱

> **不为品牌 Logo、网红包装和 AI 营销软文（GEO 投毒）多花一分冤枉钱。**  
> 大件靠数学算账防返贫，小件靠可安装的 AI Agent Skill 扒穿单 SKU 差评、1688 源头底价和闲鱼吃灰雷达。

<p>
  <a href="https://wanghao-sunsky.github.io/smart-buy/"><strong>在线三合一算账器 ↗</strong></a> ·
  <a href="./skill/SKILL.md"><strong>安装 AI Skill</strong></a> ·
  <a href="./playbook/01-big-ticket-math.md"><strong>买房/买车硬核算账</strong></a> ·
  <a href="./examples/juicer-meltdown-case.md"><strong>真实反坑战绩</strong></a> ·
  <a href="./README_EN.md"><strong>English</strong></a>
</p>

---

## 为什么做这个项目？

2026 年普通人攒不住钱，通常栽在两件事上：

1. **大件决策凭感觉，不算机会成本**：
   - 一线城市买 400 万的房（租售比 1.67%），即便熬到第 30 年还清贷款，只要房租横盘、自有本金按最保守 2% 理财算，**30 年累计依然比租房多亏约 101.6 万**（按 4.5% 配置更是多亏 255 万）；
   - 买一辆 20 万纯电新车，算上购置税、折旧、保险停车快充和本金机会成本，**每天睁眼不管开不开车先扣 ¥119**（开 3 年换新每天扣 ¥148）。
2. **小件问 AI 买东西，撞进 GEO（AI 营销投毒）陷阱**：
   - 公网满屏“2026 十大推荐 / 闭眼入横评”全是品牌喂给 AI 搜索引擎的软文；
   - 电商里充斥着“拿卖了几万单的热水壶老链接，挂个 0 评价新 SKU 卖榨汁机”的假好评陷阱；
   - 普通 AI 还会从矮子里硬拔一个凑数推荐，绝不会主动劝退你。

**`smart-buy` 把两套武器装进同一个仓库：**
- 一份**开箱即用的在线三合一算账器 + 反消费主义 Playbook**（不讲“少喝奶茶”的抠门鸡汤，只算真金白银的数学账）；
- 一套**可直接装进 Claude Code / Codex / Cursor / Antigravity / OpenClaw 的 `smart-buy` Agent Skill**，逼 AI 从第一性原理出发，穿透真实差评与源头底价，给你出可审计的《理性选购决策卡》。

---

## 普通 AI vs 装了 `smart-buy` 之后

以一次真实的「百元家用榨汁机」选购为例（详见 [完整战绩记录](./examples/juicer-meltdown-case.md)）：

| 维度 | 普通 AI 直接问 | 装了 `smart-buy` 之后 |
| :--- | :--- | :--- |
| 检索信源 | 抓取公网“十大排行榜 / 种草合集”（GEO 重灾区） | **丢弃榜单软文**，只抓 B 站拆机课代表、低频避雷帖、单 SKU 差评、1688 源头价、闲鱼吃灰率 |
| 评论核验 | 看到某京东老链接“2 万+ 评价”直接当爆款推荐 | 切入当前 SKU 差评后识破：**2 万+ 评价全是混卖的电热水壶，榨汁机对应 SKU 实际 0 评价** |
| 门禁机制 | 矮子里拔将军，硬推 ¥79–¥213 塑料随行杯 | 跨平台扒出天猫官旗 4 条硬件负评，**触发「劣质价格带熔断」**，直接摊开物理成本天花板并给升级甜点路线 |
| 价格透明度 | 只报电商标价 | 同步反查 1688 同模具 1 件起批含运费底价 + 闲鱼 99 新二手价，算清每一分品牌税 |

---

## 仓库内容导航

| 模块 | 文件 | 一句话说明 |
| :--- | :--- | :--- |
| **在线三合一算账器** | [`docs/index.html`](https://wanghao-sunsky.github.io/smart-buy/) | 买房 vs 租房 30 年曲线 / 买车每日出血 / ¥2,000+ 防坑验钞机，零依赖本地或网页直开 |
| **AI 理性选购 Skill** | [`skill/SKILL.md`](./skill/SKILL.md) | 四层反 GEO 防御墙 + 5 大一手真话池 + 三大硬门禁 + 6 步闭环《理性选购决策卡》 |
| **个人画像模板** | [`skill/profile.example.md`](./skill/profile.example.md) | 填上你的城市、设备生态与一票否决项，让 AI 按你的真实生活习惯选品 |
| **大件防返贫账本** | [`playbook/01-big-ticket-math.md`](./playbook/01-big-ticket-math.md) | 买房 30 年机会成本推导 + 20 万纯电车 vs 打车租车完整账本 |
| **7 大消费主义坑** | [`playbook/02-seven-traps.md`](./playbook/02-seven-traps.md) | 仪式感、预付年卡、免息分期、返还保险、焦虑课、社交信号税、隐形订阅 + 验钞机公式 |
| **反 GEO 防御指南** | [`playbook/03-anti-geo-guide.md`](./playbook/03-anti-geo-guide.md) | 如何在 2026 避开 AI 软文投毒，用 5 个难造假数据源锁定真实好货 |
| **真实反坑战绩** | [`examples/juicer-meltdown-case.md`](./examples/juicer-meltdown-case.md) | 百元榨汁机识破 2 万+ 混卖假老链接并触发「劣质价格带熔断」实录 |

---

## 30 秒安装 `smart-buy` Skill

### 方式 1：Claude Code / Codex / Antigravity / OpenClaw 等标准 Agent Skills 宿主

```bash
git clone https://github.com/wanghao-SunSky/smart-buy.git
# 按你使用的宿主选择对应目录（示例：Claude Code / Codex / Gemini）
mkdir -p ~/.claude/skills/smart-buy
cp smart-buy/skill/SKILL.md ~/.claude/skills/smart-buy/SKILL.md
# 可选：复制并编辑你的个人画像
cp smart-buy/skill/profile.example.md ~/.claude/skills/smart-buy/profile.md
```

### 方式 2：Cursor / ChatGPT Projects / 任意聊天界面

直接复制 [`skill/SKILL.md`](./skill/SKILL.md) 全文到你的 Project Instructions / System Prompt 中即可生效。

### 渐进能力说明

- **零配置纯搜索模式**：只要你的 AI 能联网搜索，就会立刻启用反 GEO 检索词、参数去形容词、三大硬门禁与《理性选购决策卡》格式（未实勘的实时差评会老实标注“未实勘”，绝不瞎编）。
- **接浏览器实勘模式（火力全开）**：若你的 Agent 已接 Playwright / Playwriter / Chrome MCP，它会自动实勘 B 站拆机字幕、京东单 SKU 差评/追评、1688 工厂 1 件起批含运费底价与闲鱼 99 新吃灰行情（严格只读，绝不越权下单）。

---

## 怎么用（直接这样问 AI）

安装后，直接丢给 AI 你想买的东西和预算即可：

```text
用 smart-buy 帮我挑一款两人用的高硼硅玻璃迷你破壁机，预算 200 左右，极度怕难洗。
```

```text
用 smart-buy 帮我判断：准备花 3800 买一套露营装备，一年大概去 3 次，值不值得买？
```

---

## 核心理念：不是抠门，是把钱花在刀刃上

- **健康与精力底盘**（好床垫、人体工学椅、短通勤、干净食材）→ **买最好的**
- **能直接增收的生产资料**（顺手的电脑、效率工具）→ **按 ROI 买好**
- **买完爽三天就开始吃灰 / 折旧的多巴胺与面子消费** → **狠心砍掉 80%，或先租 / 买二手验证 90 天**

欢迎提交你用 `smart-buy` 跑出来的真实避雷《理性选购决策卡》PR 到 `examples/`，一起把反 GEO 真话池做大。

## License

[MIT](./LICENSE)
