# 股票智能分析系统 - 股票分析逻辑与功能点全览

> 基于仓库 `/workspace`（GitHub: `SmasFan/daily_stock_analysis`）源码整理
> 整理时间：2026-08-02

---

## 一、项目概述

本项目是一个覆盖 **A 股、港股、美股、日股、韩股、台股** 的智能股票分析系统。核心主流程为：

```
数据抓取 → 技术面/基本面/新闻情报聚合 → LLM 综合分析 → 报告生成 → 通知推送
```

系统同时提供：
- CLI 单次/定时分析入口
- FastAPI 后端服务
- Web 前端（`apps/dsa-web`）
- Electron 桌面端（`apps/dsa-desktop`）
- 多平台机器人命令交互（钉钉、飞书、Discord、Telegram 等）

---

## 二、整体架构

| 层级 | 目录 | 核心职责 |
|------|------|----------|
| 入口层 | `main.py`, `server.py`, `webui.py` | CLI、FastAPI 服务、WebUI 启动 |
| 数据采集层 | `data_provider/` | 多数据源适配、统一行情/基本面/实时行情获取、自动 fallback |
| 核心引擎层 | `src/core/` | 分析流水线、大盘复盘、交易日历、市场阶段、回测引擎 |
| 服务层 | `src/services/` | 分析服务、报告渲染、通知、任务队列、决策信号、组合风控等 |
| AI 能力层 | `src/agent/`, `src/llm/` | Agent 分析链路、多智能体编排、LLM 统一后端 |
| 数据层 | `src/repositories/`, `src/storage.py` | 数据库存取、分析历史、告警、组合、决策信号 |
| 通知层 | `src/notification.py`, `src/notification_sender/` | 汇总报告、多渠道推送、降噪路由 |
| 前端层 | `apps/dsa-web/`, `apps/dsa-desktop/` | Web 管理界面、Electron 桌面客户端 |
| 机器人层 | `bot/` | 命令分发与多平台 Stream/Webhook 接入 |
| 策略层 | `strategies/` | YAML 策略定义，供 Agent/传统分析链路调用 |

---

## 三、股票分析主流程

### 3.1 CLI 主入口（`main.py`）

`main.py` 是系统主调度程序，负责解析命令行参数、加载配置、启动服务或执行分析。

核心 CLI 参数：

```python
# main.py 节选
parser.add_argument('--debug', action='store_true', help='调试模式')
parser.add_argument('--dry-run', action='store_true', help='仅获取数据不分析')
parser.add_argument('--stocks', type=str, help='指定股票代码，逗号分隔')
parser.add_argument('--portfolio', type=str.lower, choices=('futu',), help='使用 Futu 真实持仓')
parser.add_argument('--no-notify', action='store_true', help='不发送推送')
parser.add_argument('--single-notify', action='store_true', help='单股推送模式')
parser.add_argument('--schedule', action='store_true', help='定时任务模式')
parser.add_argument('--market-review', action='store_true', help='仅大盘复盘')
parser.add_argument('--serve', action='store_true', help='启动 FastAPI 服务')
parser.add_argument('--serve-only', action='store_true', help='仅启动 FastAPI 服务')
parser.add_argument('--backtest', action='store_true', help='运行回测')
```

完整分析流程在 `run_full_analysis()` 中编排：

```python
# main.py:run_full_analysis 核心流程
1. 解析/覆盖股票列表（--stocks / --portfolio）
2. 交易日过滤（trading_day_check_enabled）
3. 创建 StockAnalysisPipeline
4. 预加载大盘上下文（daily_market_context_enabled）
5. pipeline.run(stock_codes)  # 个股并发分析
6. 运行大盘复盘 run_market_review()
7. 合并推送个股+大盘报告（merge_email_notification）
8. 生成飞书云文档（FeishuDocManager）
9. 自动回测（backtest_enabled）
```

### 3.2 个股分析流水线（`src/core/pipeline.py`）

`StockAnalysisPipeline` 是核心调度器，负责协调数据获取、存储、搜索、分析、通知等模块。

```python
# src/core/pipeline.py:StockAnalysisPipeline.__init__ 节选
self.db = get_db()
self.fetcher_manager = DataFetcherManager()
self.trend_analyzer = StockTrendAnalyzer()
self.analyzer = GeminiAnalyzer(config=self.config, skills=self.analysis_skills)
self.notifier = NotificationService(source_message=source_message)
self.search_service = SearchService(...)  # 可选
self.market_structure_service = MarketStructureService(...)
```

单只股票分析流程（`analyze_stock`）：

```python
# src/core/pipeline.py:analyze_stock 核心步骤
1. 市场阶段上下文 build_market_phase_context
2. 获取实时行情 fetcher_manager.get_realtime_quote
3. 获取筹码分布 fetcher_manager.get_chip_distribution
4. 基本面聚合 fetcher_manager.get_fundamental_context
5. 趋势分析 trend_analyzer.analyze(df)
6. 多维度情报搜索 search_service.search_comprehensive_intel
7. 构建分析上下文 _get_analysis_context_with_market_fallback
8. 增强上下文（实时行情、筹码、趋势、基本面、市场结构）
9. LLM 分析 analyzer.analyze(enhanced_context, news_context)
10. 决策护栏（phase_decision_guardrail / daily_market_context_guardrail）
11. 保存分析历史 db.save_analysis_history
12. 提取决策信号 extract_and_persist_from_analysis_result
```

### 3.3 技术分析引擎（`src/stock_analyzer.py`）

基于交易理念实现：

```python
# src/stock_analyzer.py 核心指标
- 多头排列：MA5 > MA10 > MA20
- 乖离率：(Close - MA5) / MA5 < 5%（不追高）
- 量能形态：缩量回调优先
- MACD：12/26/9 标准参数
- RSI：6/12/24 周期
- 支撑压力：MA5/MA10 支撑判断
```

买入信号枚举：

```python
class BuySignal(Enum):
    STRONG_BUY = "强烈买入"
    BUY = "买入"
    HOLD = "持有"
    WAIT = "观望"
    SELL = "卖出"
    STRONG_SELL = "强烈卖出"
```

### 3.4 大盘复盘（`src/market_analyzer.py`）

`MarketAnalyzer` 负责生成每日大盘复盘报告：

```python
# src/market_analyzer.py 流程
1. 获取主要指数行情 data_manager.get_main_indices(region)
2. 获取市场涨跌统计 data_manager.get_market_stats
3. 获取板块/概念涨跌榜 data_manager.get_sector_rankings / get_concept_rankings
4. 搜索市场新闻 search_service.search_stock_news
5. 构建 Prompt（含数据边界约束）
6. 调用 LLM 生成复盘报告
7. 注入结构化数据表格（指数、板块、市场宽度）
8. 生成 MarketLight 快照（score / 温度标签 / 操作建议）
```

复盘报告模板输出结构（中文市场）：

```markdown
## {date} 大盘复盘
> 一句话给出今日市场状态、核心矛盾和明日优先观察方向。
### 一、盘面总览
### 二、指数结构
### 三、板块主线
### 四、资金与情绪
### 五、消息催化
### 六、明日交易计划
### 七、风险提示
```

---

## 四、全部功能点

### 4.1 数据能力

| 功能 | 说明 | 关键文件 |
|------|------|----------|
| 多市场支持 | A股/港股/美股/日股/韩股/台股 | `data_provider/base.py` |
| 历史 K 线 | 日线数据获取与本地 SQLite 缓存 | `data_provider/*_fetcher.py`, `src/storage.py` |
| 实时行情 | 量比、换手率、PE/PB、市值等 | `data_provider/tencent_fetcher.py`, `data_provider/realtime_types.py` |
| 筹码分布 | 获利比例、集中度、平均成本 | `data_provider/base.py:get_chip_distribution` |
| 基本面聚合 | 财务数据、行业板块、所属概念 | `data_provider/fundamental_adapter.py`, `data_provider/yfinance_fundamental_adapter.py` |
| 指数行情 | 主要指数实时/历史行情 | `src/core/market_profile.py` |
| 板块/概念榜 | 涨跌幅排行榜 | `src/services/market_hotspot_service.py` |
| 北向资金 | 历史支持，当前接口已废弃 | `src/market_analyzer.py` |
| 社交舆情 | 美股 Reddit/X/Polymarket 舆情 | `src/services/social_sentiment_service.py` |

数据源 Fetcher 列表：

```
data_provider/akshare_fetcher.py       # AkShare（东方财富、新浪等）
data_provider/tushare_fetcher.py       # Tushare Pro
data_provider/tencent_fetcher.py       # 腾讯财经实时行情
data_provider/efinance_fetcher.py      # Efinance（东财）
data_provider/baostock_fetcher.py      # Baostock
data_provider/pytdx_fetcher.py         # PyTDX
data_provider/yfinance_fetcher.py      # Yahoo Finance（美股/港股/海外）
data_provider/finnhub_fetcher.py       # Finnhub
data_provider/alphavantage_fetcher.py  # Alpha Vantage
data_provider/longbridge_fetcher.py    # Longbridge（港美股）
data_provider/tickflow_fetcher.py      # TickFlow 批量 K 线
data_provider/tw_institutional_fetcher.py  # 台股机构数据
```

### 4.2 分析能力

| 功能 | 说明 | 关键文件 |
|------|------|----------|
| 传统 LLM 分析 | Gemini/Claude/OpenAI/DeepSeek 等统一后端 | `src/analyzer.py`, `src/llm/` |
| Agent 分析 | 单智能体/多智能体编排，可调用工具 | `src/agent/`, `src/core/pipeline.py` |
| 多智能体 | technical/intel/risk/decision/portfolio/skill agent | `src/agent/agents/` |
| 策略技能 | YAML 定义的策略，支持自动路由 | `strategies/*.yaml`, `src/agent/skills/` |
| 趋势分析 | MA/MACD/RSI/量价/乖离率 | `src/stock_analyzer.py` |
| 市场结构分析 | 支撑压力、波段结构 | `src/services/market_structure_service.py` |
| 决策信号 | 从分析结果提取可跟踪信号 | `src/services/decision_signal_extractor.py` |
| 决策护栏 | 市场阶段/大盘上下文/结构风险干预 | `src/phase_decision_guardrail.py`, `src/daily_market_context_guardrail.py` |
| 回测引擎 | 对历史分析结果评估准确率 | `src/core/backtest_engine.py`, `src/services/backtest_service.py` |

### 4.3 报告与通知

| 功能 | 说明 | 关键文件 |
|------|------|----------|
| 报告类型 | simple / full / brief | `src/enums.py`, `src/config.py` |
| 报告语言 | zh / en / ko | `src/report_language.py` |
| Markdown 报告 | 个股决策仪表盘、大盘复盘 | `src/notification.py` |
| Jinja2 模板 | 可自定义报告模板 | `templates/` |
| Markdown 转图片 | 对 Telegram/企业微信等渠道转图片 | `src/md2img.py` |
| 多渠道通知 | 企业微信、飞书、钉钉、Telegram、邮件、Discord、Slack、PushPlus 等 | `src/notification_sender/` |
| 通知路由 | 按 report/alert/system_error 路由到不同渠道 | `src/notification_routing.py` |
| 通知降噪 | 去重、冷却、静默时段、最低严重级别 | `src/notification_noise.py` |
| 飞书云文档 | 自动生成每日复盘文档 | `src/feishu_doc.py` |

### 4.4 服务与 API

| 功能 | 说明 | 关键文件 |
|------|------|----------|
| FastAPI 服务 | RESTful API + SSE 任务流 | `api/`, `server.py` |
| 股票分析接口 | POST /api/v1/analysis/analyze | `api/v1/endpoints/analysis.py` |
| 任务队列 | 异步分析、防重复提交、进度流 | `src/services/task_queue.py` |
| 历史记录 | 分析历史查询、报告详情 | `api/v1/endpoints/history.py`, `src/repositories/analysis_repo.py` |
| 自选股管理 | 股票列表、名称解析、索引刷新 | `src/services/stock_service.py`, `src/data/stock_index_loader.py` |
| 组合管理 | 持仓导入、风险监控、告警 | `src/services/portfolio_service.py`, `src/brokers/futu/portfolio.py` |
| 告警中心 | 价格/涨跌幅/决策信号告警 | `src/services/alert_service.py`, `src/services/alert_worker.py` |
| 决策信号 | 信号跟踪、再评估、结果统计 | `api/v1/endpoints/decision_signals.py` |
| 情报源 | 本地情报池管理 | `api/v1/endpoints/intelligence.py`, `src/services/intelligence_service.py` |
| 系统配置 | 运行时配置读写 | `api/v1/endpoints/system_config.py`, `src/core/config_manager.py` |
| AlphaSift 集成 | 外部选股结果接入 | `api/v1/endpoints/alphasift.py`, `src/services/alphasift_service.py` |

### 4.5 机器人与桌面/Web

| 功能 | 说明 | 关键文件 |
|------|------|----------|
| 机器人命令 | /analyze /market /history /ask /batch 等 | `bot/commands/` |
| 多平台 Stream | 钉钉 Stream、飞书 Stream | `bot/platforms/` |
| Web UI | React + Vite 管理界面 | `apps/dsa-web/` |
| 桌面端 | Electron 封装 | `apps/dsa-desktop/` |

### 4.6 运维与扩展

| 功能 | 说明 | 关键文件 |
|------|------|----------|
| 定时调度 | 每日定时分析、大盘复盘 | `src/scheduler.py`, `src/services/runtime_scheduler.py` |
| 交易日历 | 多市场交易日判断 | `src/core/trading_calendar.py` |
| 配置管理 | .env 加载、WebUI 持久化、热重载 | `src/config.py`, `src/core/config_manager.py` |
| 运行诊断 | LLM/历史/通知/Provider 调用记录 | `src/services/run_diagnostics.py` |
| Docker 部署 | Dockerfile + docker-compose | `docker/` |
| CI/CD | 后端/前端/网络/Docker 检查 | `.github/workflows/` |

---

## 五、核心实现代码摘录

### 5.1 个股分析流水线入口

文件：`src/core/pipeline.py`

```python
class StockAnalysisPipeline:
    """
    股票分析主流程调度器
    职责：
    1. 管理整个分析流程
    2. 协调数据获取、存储、搜索、分析、通知等模块
    3. 实现并发控制和异常处理
    """

    def __init__(self, config=None, max_workers=None, ...):
        self.config = config or get_config()
        self.max_workers = max_workers or self.config.max_workers
        self.db = get_db()
        self.fetcher_manager = DataFetcherManager()
        self.trend_analyzer = StockTrendAnalyzer()
        self.analyzer = GeminiAnalyzer(config=self.config, skills=self.analysis_skills)
        self.notifier = NotificationService(source_message=source_message)
        self.search_service = SearchService(...)
```

### 5.2 并发个股分析

文件：`src/core/pipeline.py`

```python
def run(self, stock_codes=None, dry_run=False, send_notification=True,
        merge_notification=False, current_time=None):
    if stock_codes is None:
        self.config.refresh_stock_list()
        stock_codes = self.config.stock_list

    # 批量预取
    if len(stock_codes) >= 5:
        self.fetcher_manager.prefetch_daily_klines(stock_codes, days=30)
        self.fetcher_manager.prefetch_realtime_quotes(stock_codes)

    # 线程池并发分析
    with ThreadPoolExecutor(max_workers=self.max_workers) as executor:
        future_to_code = {
            executor.submit(
                self.process_single_stock,
                code,
                skip_analysis=dry_run,
                report_type=report_type,
                analysis_query_id=uuid.uuid4().hex,
                current_time=resume_reference_time,
            ): code
            for code in stock_codes
        }
        for future in as_completed(future_to_code):
            result = future.result()
            if result and result.success:
                results.append(result)
```

### 5.3 单只股票分析

文件：`src/core/pipeline.py`

```python
def analyze_stock(self, code, report_type, query_id, current_time=None):
    # 实时行情
    realtime_quote = None
    if self.config.enable_realtime_quote:
        realtime_quote = self.fetcher_manager.get_realtime_quote(code)

    # 筹码分布
    chip_data = None
    if self.config.enable_chip_distribution:
        chip_data = self.fetcher_manager.get_chip_distribution(code)

    # 基本面
    fundamental_context = self.fetcher_manager.get_fundamental_context(code)

    # 趋势分析
    historical_bars = self.db.get_data_range(code, start_date, end_date)
    df = pd.DataFrame([bar.to_dict() for bar in historical_bars])
    trend_result = self.trend_analyzer.analyze(df, code)

    # 情报搜索
    if self.search_service and self.search_service.is_available:
        intel_results = self.search_service.search_comprehensive_intel(
            stock_code=code, stock_name=stock_name, max_searches=5
        )
        news_context = self.search_service.format_intel_report(intel_results, stock_name)

    # LLM 分析
    result = self.analyzer.analyze(enhanced_context, news_context=news_context)

    # 保存历史
    if result and result.success:
        self.db.save_analysis_history(result, query_id, report_type.value,
                                      news_content=news_context, ...)
```

### 5.4 趋势分析信号生成

文件：`src/stock_analyzer.py`

```python
class StockTrendAnalyzer:
    VOLUME_SHRINK_RATIO = 0.7
    VOLUME_HEAVY_RATIO = 1.5
    MA_SUPPORT_TOLERANCE = 0.02

    def analyze(self, df, code):
        # 计算均线
        df['ma5'] = df['close'].rolling(5).mean()
        df['ma10'] = df['close'].rolling(10).mean()
        df['ma20'] = df['close'].rolling(20).mean()

        # 趋势状态
        if ma5 > ma10 > ma20:
            trend_status = TrendStatus.BULL
        elif ma5 < ma10 < ma20:
            trend_status = TrendStatus.BEAR
        else:
            trend_status = TrendStatus.CONSOLIDATION

        # 买入信号
        if (trend_status == TrendStatus.BULL and
            bias_ma5 < BIAS_THRESHOLD and
            volume_status in (VolumeStatus.SHRINK_VOLUME_DOWN, VolumeStatus.NORMAL)):
            buy_signal = BuySignal.BUY
```

### 5.5 大盘复盘报告生成

文件：`src/market_analyzer.py`

```python
def run_daily_review(self):
    overview = self.get_market_overview()
    news = self.search_market_news()
    report = self.generate_market_review(overview, news)
    snapshot = self.build_market_light_snapshot(overview)
    return MarketLightReviewResult(
        overview=overview,
        report=report,
        market_light_snapshot=snapshot,
        structured_payload=self.build_market_review_payload(...),
    )
```

### 5.6 通知服务汇总报告

文件：`src/notification.py`

```python
def generate_aggregate_report(self, results, report_type='simple'):
    lines = [f"# 🚀 个股决策仪表盘 ({datetime.now().strftime('%m-%d %H:%M')})"]
    for r in sorted(results, key=lambda x: x.sentiment_score, reverse=True):
        lines.append(
            f"{r.get_emoji()} {r.name}({r.code}): {r.operation_advice} | "
            f"评分 {r.sentiment_score} | {r.trend_prediction}"
        )
    return "\n".join(lines)
```

### 5.7 Agent 工厂

文件：`src/agent/factory.py`

```python
def build_agent_executor(config, skills=None):
    tool_registry = get_tool_registry()
    skill_manager = get_skill_manager(config)
    # 解析并激活策略技能
    selected_skills, explicit = _resolve_selected_skill_ids(
        requested_skills=skills,
        configured_skills=config.agent_skills,
        default_skills=["bull_trend"],
        available_skill_ids=set(skill_manager.list_skill_ids()),
    )
    # 构建 executor...
```

### 5.8 配置单例

文件：`src/config.py`

```python
@dataclass
class Config:
    stock_list: List[str] = field(default_factory=list)
    litellm_model: str = ""
    report_type: str = "simple"
    report_language: str = "zh"
    enable_realtime_quote: bool = True
    enable_chip_distribution: bool = True
    schedule_enabled: bool = False
    schedule_time: str = "18:00"
    market_review_enabled: bool = True
    market_review_region: str = "cn"
    max_workers: int = 3
    # ... 数百个配置项
```

---

## 六、运行方式

### 6.1 CLI

```bash
python main.py                    # 正常运行
python main.py --debug            # 调试模式
python main.py --dry-run          # 仅获取数据
python main.py --stocks 600519,hk00700,AAPL
python main.py --market-review    # 仅大盘复盘
python main.py --schedule         # 定时任务模式
python main.py --serve-only       # 仅启动 API 服务
python main.py --backtest         # 回测
```

### 6.2 FastAPI 服务

```bash
uvicorn server:app --reload --host 0.0.0.0 --port 8000
# 或
python main.py --serve-only
```

主要 API：

```
POST /api/v1/analysis/analyze
GET  /api/v1/analysis/status/{task_id}
GET  /api/v1/analysis/tasks
GET  /api/v1/analysis/tasks/stream
POST /api/v1/analysis/market-review
GET  /api/v1/history/reports
GET  /api/v1/portfolio
GET  /api/v1/alerts
GET  /api/v1/decision-signals
GET  /api/v1/system/config
GET  /health
```

### 6.3 Web / Desktop

```bash
cd apps/dsa-web && npm ci && npm run build
cd apps/dsa-desktop && npm install && npm run build
```

---

## 七、关键文件索引

| 文件 | 说明 |
|------|------|
| `main.py` | CLI 主入口 |
| `server.py` | FastAPI 服务入口 |
| `src/core/pipeline.py` | 股票分析主流程 |
| `src/market_analyzer.py` | 大盘复盘 |
| `src/stock_analyzer.py` | 技术面趋势分析 |
| `src/analyzer.py` | LLM 分析器与 AnalysisResult |
| `src/config.py` | 全局配置 |
| `src/notification.py` | 报告汇总与通知分发 |
| `data_provider/base.py` | 数据源管理器 |
| `src/services/analysis_service.py` | API 分析服务封装 |
| `src/agent/factory.py` | Agent 执行器工厂 |
| `src/scheduler.py` | 定时调度 |
| `src/core/trading_calendar.py` | 交易日历 |
| `src/core/backtest_engine.py` | 回测引擎 |
| `src/repositories/analysis_repo.py` | 分析历史仓库 |
| `templates/` | 报告模板 |
| `strategies/` | 策略 YAML |
| `apps/dsa-web/` | Web 前端 |
| `apps/dsa-desktop/` | 桌面端 |
| `bot/` | 机器人 |

---

## 八、数据流示意图

```
┌─────────────┐     ┌──────────────────┐     ┌─────────────────┐
│ CLI / API   │────▶│ StockAnalysisPipeline │────▶│ DataFetcherManager │
│ / Web / Bot │     └──────────────────┘     └─────────────────┘
└─────────────┘              │                         │
                             ▼                         ▼
                    ┌─────────────────┐      ┌─────────────────┐
                    │ SearchService   │      │ 历史K线/实时行情/筹码/基本面 |
                    └─────────────────┘      └─────────────────┘
                             │                         │
                             ▼                         ▼
                    ┌─────────────────┐      ┌─────────────────┐
                    │ GeminiAnalyzer  │◀─────│ StockTrendAnalyzer |
                    │ / AgentExecutor │      └─────────────────┘
                    └─────────────────┘               │
                             │                        ▼
                             ▼               ┌─────────────────┐
                    ┌─────────────────┐      │  DecisionSignal  │
                    │ AnalysisResult  │────▶│  Alert / Backtest│
                    └─────────────────┘      └─────────────────┘
                             │
                             ▼
                    ┌─────────────────┐
                    │ NotificationService │
                    └─────────────────┘
                             │
        ┌────────────────────┼────────────────────┐
        ▼                    ▼                    ▼
   企业微信/飞书/钉钉    Telegram/邮件/Discord   飞书云文档
```

---

## 九、注意事项

1. **数据来源**：系统优先使用免费/低成本数据源，并在失败时自动降级。
2. **防封禁**：`max_workers=3`、AkShare 2-5 秒随机间隔、Tushare 80 次/分钟限流。
3. **LLM 统一后端**：通过 `src/llm/litellm_backend.py` 支持 Gemini/Anthropic/OpenAI/DeepSeek 等。
4. **Agent 模式**：默认关闭，需显式配置 `AGENT_MODE=true` 或指定 `agent_skills`。
5. **配置优先**：所有能力几乎都可配置开关，未配置时不阻塞主流程。
