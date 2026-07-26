---
name: crypto-monitor-website
description: 维护 / 重建本地交易监控网站（FastAPI + SQLite + Chart.js/Grid.js 前端，5 个数据采集器、舆情评分、5 个 API + 5 个 Tab）。触发词：「交易监控网站」「crypto monitor」「重建监控网站」。
---

# 本地交易监控网站

## 项目本质

这是一个**完整的本地软件项目**，不是单次生成的报告。本 skill 用于：
- 重建该项目（如果旧账号的项目源码丢了）
- 维护 / 改造该项目（加新数据源、调整评分权重、改 UI）
- 部署到新 Mac（写启动脚本、装依赖）

完整项目源码以 `crypto-monitor-v1.tar.gz` 形式归档在本 skill 的 `references/` 下（**首次安装本 skill 时需要把源码 tar.gz 一起放进来**）。

## 项目架构

```
crypto-monitor/
├── main.py                 # 入口（--once 单次跑 / 默认轮询模式）
├── api.py                  # FastAPI 路由（5 个端点）
├── frontend/index.html     # 单页前端（Chart.js + Grid.js + 5 tabs）
├── collectors/
│   ├── dexscreener.py     # DEX 数据
│   ├── binance.py         # CEX 资金费率、量价
│   ├── coingecko.py       # 现货价
│   ├── defillama.py       # TVL / 协议
│   └── cryptopanic.py     # 舆情 + 6 个 RSS 新闻源
├── scoring/
│   ├── sentiment.py       # 舆情评分
│   ├── onchain.py         # 链上评分
│   └── composite.py       # 综合评分 + 双榜单交集
├── alerts/
│   └── anomaly.py         # 量爆涨 / 价格异动 / 资金费率异常
├── db.py                  # SQLite 表结构 + CRUD
├── requirements.txt       # 22 个 Python 依赖
├── setup.sh               # 首次环境安装
├── launch.sh              # 前台启动
├── launch-bg.sh           # 后台启动
├── stop.sh                # 停止
├── .env.example           # API key 模板
└── README.md
```

## 启动方式

```bash
cd ~/crypto-monitor
chmod +x setup.sh launch.sh launch-bg.sh stop.sh
./setup.sh                  # 首次只跑一次，~1 分钟
nano .env                   # 填 CryptoPanic API key（可选但建议）
./launch.sh                 # 启动
# 浏览器打开 http://localhost:8000
```

首份评分需要 ~3 分钟（让 DEX/CEX/Spot 数据先入库）。立即测试可跑：
```bash
source venv/bin/activate
python3 main.py --once   # 单次跑全套（2-3 分钟）
```

## 5 个 Tab 功能

1. **今日精选** — 综合评分 Top N + 双榜单（舆情榜 + 链上榜）交集
2. **全币种监控**（带搜索筛选）— 全部入库币种的评分明细，可按板块/链筛选
3. **资金费率异动** — Binance 永续费率突变排行
4. **新闻舆情** — CryptoPanic + RSS 实时新闻流，按情感分类
5. **异动告警** — 量爆涨 / 价格异动 / 资金费率异常的实时列表

## 维护任务的常见类型

### A. 加新数据源
1. 在 `collectors/` 下新建 `<name>.py`，实现 `fetch()` 返回标准 schema
2. 在 `main.py` 的 collector list 注册
3. 在 `db.py` 中加对应表（如需要）
4. 更新前端某个 tab 的渲染逻辑

### B. 调整评分权重
- 改 `scoring/composite.py` 里的 weights dict
- 跑 `python3 main.py --once` 验证新权重下的排名变化
- 用户大概率会反复要求微调，每次跑完贴出 Top 10 让用户对比

### C. UI 改造
- `frontend/index.html` 是单文件，所有 JS/CSS 内联
- Chart.js + Grid.js 都用 CDN 引用
- 改完直接刷新浏览器测试

### D. 部署到新 Mac
1. 用户给一个目标目录
2. tar -xzf crypto-monitor-v1.tar.gz
3. cd 进去跑 setup.sh
4. 帮用户申请并填好 .env 里的 API key
5. ./launch.sh 启动，确认 http://localhost:8000 可访问

## 验证清单（每次大改后必须跑）

| 检查项 | 命令 |
|---|---|
| Python 语法 | `python3 -m py_compile *.py collectors/*.py scoring/*.py alerts/*.py` |
| 模块导入 | `python3 -c "from api import app; print('ok')"` |
| 数据库初始化 | `python3 -c "from db import init_db; init_db()"` |
| 评分逻辑（空 DB） | `python3 -c "from scoring.composite import compute; print(compute())"` |
| FastAPI 启动 | `python3 -m uvicorn api:app --port 8000 &` (然后 curl /healthz) |
| 6 个 API 200 OK | `for path in /healthz /api/today /api/all /api/funding /api/news /api/alerts; do curl -s -o /dev/null -w "%{http_code} $path\n" http://localhost:8000$path; done` |
| 前端 HTML 渲染 | `curl -s http://localhost:8000/ \| grep -E "Chart.js\|Grid.js\|5 tabs"` |

## 数据持久化注意

SQLite 数据库默认在 `./data/monitor.db`。**迁移到新 Mac 时建议把旧数据库一起带过去**，否则历史评分趋势会断档。

## 当前已知问题 / 待办

（这一节由每次维护时补充更新）
- [ ] CryptoPanic 免费 API 有速率限制，需要考虑加缓存
- [ ] 评分公式没有跨周期归一化，新上币种打分偏高
- [ ] 异动告警的阈值是写死的，应该改为可配置
