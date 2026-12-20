# 冲锋赛过程管理 Agent（ChargeRaceOps）

**一句话定位**：把大促冲锋期的「盯盘 → 判断 → 催跟进 → 复盘」做成一条自动链路，让数据主动找人，而不是人找人。

面向 O2O 到店业务在 618、双 11、周年庆、月末冲刺等阶段性冲锋节点：以大区 / 城市 / BDM / CM 四级拆解
「单计核销」「双计核销」「双计扫码核销」等核心 KPI，小时级发现落后单元并分层推送，再把跟进状态与效果沉淀成复盘。

> 仓库内的员工姓名、城市、指标数值均为 **Mock 生成**（见 `src/core/fetch.py` 的 `MockFetcher`），用于演示链路，
> 不代表任何真实团队数据；真实模式需自行配置看板 API 与飞书凭证。

![驾驶舱首页](ChargeRaceOps_Agent/img/image-2.jpg)

---

## 解决什么问题

冲锋窗口通常只有 3–7 天，管理动作的有效期以小时计。人工盯盘的问题是：

1. **看不全**：8 个 BDM、30 个 CM、5 项指标 × 多个时点，靠人眼在风神看板来回切。
2. **看不准**：什么叫「完成度低」各层理解不一致，预警靠感觉，没有统一阈值。
3. **看了也没用**：发现问题后靠群里喊，谁跟进了、跟到哪一步、有没有效果，没有记录。

这套系统把三件事交给程序：**规则判定**（统一口径与阈值）、**分层触达**（对的人收到对的事）、
**状态机追踪**（open → acknowledged → expired），最后自动出复盘报告。

---

## 核心流程

```
风神看板 API（或 Mock）
        │  小时级拉取 BDM / CM 指标 + 当日增量
        ▼
  规则引擎 R1–R4  ── 总量 / 动能 / 预测 / 结构 四个视角
        │
        ├─ 分层触达：大区 / 城市 / BDM / CM（飞书结构化卡片）
        ├─ AI 归因：自然语言问数、根因拆解、催办话术
        └─ 状态追踪：open → acknowledged → expired（多维表格持久化）
        ▼
   复盘报告：预警覆盖率、跟进率、规则命中分布
```

| 模块 | 文件 | 职责 |
|---|---|---|
| 数据采集 | `src/core/fetch.py` | 风神看板 API / Mock 双实现，小时级指标 + 当日增量 |
| 规则引擎 | `src/core/detector.py` | R1 低完成率 / R2 增速停滞 / R3 冲刺不足 / R4 层级失衡 |
| 飞书推送 | `src/core/notifier.py` | 四层分层触达，卡片消息，冷却时间防打扰 |
| 状态追踪 | `src/core/tracker.py` | 三态状态机，多维表格持久化 |
| 任务调度 | `src/core/scheduler.py` | peak / warmup / daily / recap 四种节奏 |
| 复盘报告 | `src/core/recap.py` | 覆盖率、跟进率、规则效果，Markdown 输出 |
| AI 分析 | `src/core/agent.py` | 意图识别（查数 / 归因 / 策略推荐），Mock 与真实 LLM 双模式 |
| 智能分析 | `src/core/analyzer.py` | 阈值触发的自动归因拆解 |
| BDM 画像 | `src/core/profiler.py` | 6 维加权打分 → S/A/B/C/D 分级 |

### 预警规则

| 规则 | 视角 | 触发条件 | 业务含义 |
|---|---|---|---|
| R1 | 总量（过去） | 完成度 < 60%（可配） | 识别长期落后的 BDM / CM |
| R2 | 动能（现在） | 连续 2 小时增量 = 0 且未达标 | 识别正在掉队的单元 |
| R3 | 预测（未来） | 按当前速度预计无法完成目标 | 提前数小时主动干预 |
| R4 | 结构（内部） | 下属 CM 完成度极差 > 40% | 识别 BDM 内部分化 |

阈值、冷却时间、监控指标、推送层级都在 `config/settings.yaml`，改配置不用改代码。

---

## 可视化驾驶舱

原生 HTML + ECharts，无需前端构建，直接静态托管：

![驾驶舱总览：6 个 KPI 卡 + 预警趋势 + BDM 排名 + 冲刺预测 + 预警明细 + CM×BDM 热力图](ChargeRaceOps_Agent/img/image-2.jpg)

![深度分析：BDM 六维能力雷达 + 预警状态流转桑基图](ChargeRaceOps_Agent/img/image-3.jpg)

![关键指标仪表与复盘自动洞察](ChargeRaceOps_Agent/img/image-4.jpg)

- 总览：6 个 KPI 卡（预警 128 条 / 跟进率 76.5% / 时效 35 分钟 / 目标达成 61.8% / 节省工时 9.2 小时/日）、72 小时预警趋势与规则分布、BDM 三项指标完成度排名、冲刺预测、实时预警明细、CM×BDM 热力图
- 深度分析：六维能力雷达、预警状态流转桑基图
- 复盘：跟进率 / 目标达成双仪表盘 + 自动洞察（核心亮点 / 待改进项 / 优化建议）
- 悬浮 AI 助手：查数、归因、催办话术模板

> 三张图均以重写的 Mock 数据重新渲染：人员为 `BDM-01`~`BDM-08`、城市为 `城市A`~`城市H`、跟进人为 `运营-01/02` 等占位标识，图中的数字全部是演示值，不代表任何真实团队或经营结果。

---

## 技术栈

| 层 | 选型 |
|---|---|
| 语言 | Python 3.9+ |
| 依赖 | requests、PyYAML、schedule、python-dotenv、loguru |
| 外部系统 | 风神看板 API（指标）、飞书开放平台（机器人推送 / 多维表格） |
| 前端 | 原生 HTML/CSS/JS + ECharts 5（无构建步骤） |
| 配置 | `config/settings.yaml`（规则 / 指标 / 调度 / 触达层级）+ `.env`（凭证） |
| AI | LLM 可插拔，默认 Mock，未配 Key 不影响主链路 |

---

## 如何运行

```bash
cd ChargeRaceOps_Agent
pip install -r requirements.txt
cp .env.example .env          # 仅真实模式需要填凭证

# 1) Mock 巡检（推荐先跑这个，不依赖任何外部系统）
python main.py run --mode manual

# 2) 定时调度
python main.py start

# 3) 生成复盘报告
python main.py recap --name "618冲锋赛"

# 4) 真实 API 模式
python main.py run --mode manual --real
```

命令一览：`run --mode {manual,peak,warmup,daily}`、`start`、`recap --name --output`、`status`、`--real`。

Mock 巡检的实际输出（本机验证，2026-12-20）：

```
[巡检] 完成：耗时 10.6s，采集 110 条指标，识别 52 条预警
  采集指标: 110 条 / 识别预警: 52 条
  状态统计: 总计 52 | 待跟进 52 | 已跟进 0
```

### 驾驶舱

```bash
cd ChargeRaceOps_Agent
python -m http.server 8765
# 打开 http://localhost:8765/frontend/index.html
```

驾驶舱默认读取 `frontend/mock-data.js`，不需要后端即可查看全部图表。

---

## 目录结构

```
ChargeRaceOps_Agent/            # 仓库根
├── README.md                   # 本文件
├── ChargeRaceOps_Agent/        # 项目主体
│   ├── main.py                 # 命令行入口（run / start / recap / status）
│   ├── requirements.txt
│   ├── .env.example            # 凭证模板（真实 .env 不入库）
│   ├── config/
│   │   ├── settings.yaml       # 指标 / 规则 / 调度 / 触达层级
│   │   └── __init__.py
│   ├── src/core/               # fetch / detector / notifier / tracker
│   │                           # scheduler / recap / agent / analyzer / profiler
│   ├── frontend/               # 原生驾驶舱 + ECharts + Mock 数据
│   ├── img/                    # README 截图
│   ├── logs/                   # 运行日志（运行时生成，不入库）
│   └── 冲锋赛过程管理 Agent — 深度设计文档.md
```

---

## 设计取舍

- **规则优先，模型兜底**：阈值判定用确定性规则（可解释、可审计），LLM 只做归因表达与话术生成，模型不可用不影响预警。
- **推送分层而不是广播**：大区看总量、城市看差距、BDM 看结构、CM 看自己的数，避免同一条预警打扰所有人。
- **冷却时间**：每条规则自带 `cooldown_minutes`，防止同一问题反复刷屏。
- **状态机而非消息流**：预警是有生命周期的对象，能统计「发了多少、跟了多少、多久跟」，才能评估规则本身的效果。

---

## 限制与后续

- **数据依赖内部系统**：风神看板与飞书凭证均为企业内网能力，仓库只保留 Mock 链路，开箱可跑但拿不到真实数据；`config/settings.yaml` 中的看板 ID 为占位示例，接入需替换。
- **指标为硬编码字段名**：当前按看板字段名直接映射，看板改列名需要同步改配置。
- **无数据库**：状态存在多维表格，缺少本地幂等与重放能力；量级上来后建议换轻量库。
- **前端为单文件原生实现**：无构建、好部署，但组件复用和状态管理能力有限，后续可迁移到框架。
- **效果指标来自实习期业务环境**：仓库不含 AB 实验或离线回放验证，量化收益需结合真实使用环境复核。

---

## 说明

仓库不含真实员工信息、真实凭证或真实业务数值；`.env.example` 仅为变量名占位。
