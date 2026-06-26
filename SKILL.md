---
name: a-stock-data
description: "Use simonlin1212/a-stock-data for China A-share data collection and practical stock research: quotes, K-lines, valuation PE/PB/market cap, research reports/PDFs, consensus EPS, hot-stock themes, northbound flow, sector/concept membership, fund flow, dragon-tiger board, lockup expiry, industry rotation, margin trading, block trades, shareholder counts, dividends, news, financial statements, and cninfo filings. Prefer mootdx/Tencent; Eastmoney endpoints must be throttled."
license: Apache-2.0
---

# a-stock-data — A股/港股/美股全栈数据 skill

Use this when the user asks about **A股/港股/美股** data or analysis: 实时行情、K线、估值、PE/PB/市值、研报/PDF、一致预期、题材归因、强势股、北向资金、概念板块、主力资金、龙虎榜、解禁、行业轮动、融资融券、大宗交易、股东户数、分红、新闻、财报三表、公告、批量横向对比。

整合了 [Awesome-finance-skills](https://github.com/RKiding/Awesome-finance-skills) alphaear-stock 的多市场设计，支持三市场数据统一查询。

Upstream: `https://github.com/simonlin1212/a-stock-data` + `alphaear-stock` 多市场思路整合  
Learned from commit: `e40d065` (`2026-06-20`, v3.2.4 changelog).  
License: Apache-2.0.

## What it provides

- **覆盖市场**: A股 (SH/SZ/BJ) + 港股 (HK) + 美股 (US)
- **行情层**: mootdx 通达信 TCP K线/盘口/逐笔；腾讯财经 PE/PB/市值/换手/涨跌停/指数/ETF；百度 K线含 MA5/MA10/MA20；yfinance 美股基本面。
- **研报层**: 东财个股研报、行业研报、PDF 下载；同花顺一致预期 EPS；iwencai NL 语义搜索。
- **信号层**: 同花顺强势股题材归因、北向资金；东财概念/板块归属、资金流、龙虎榜、全市场龙虎榜、解禁、行业排名。
- **资金/筹码层**: 融资融券、大宗交易、股东户数、分红送转、120日资金流。
- **新闻/基础/公告**: 东财个股新闻/全球资讯；mootdx 财务/F10；东财个股信息；新浪财报三表；巨潮 cninfo 公告。

Most sources are free/no key. Only iwencai semantic search requires `IWENCAI_API_KEY`.

## First step in a session

The upstream repo is a self-contained `SKILL.md` with embedded Python snippets. When detailed code is needed, cache it locally:

```bash
python3 - <<'PY'
import pathlib, subprocess
p = pathlib.Path('/tmp/a-stock-data/SKILL.md')
if not p.exists():
    subprocess.run(['rm','-rf','/tmp/a-stock-data'], check=False)
    subprocess.run(['git','clone','--depth','1','https://github.com/simonlin1212/a-stock-data.git','/tmp/a-stock-data'], check=True)
print(p)
PY
```

Then inspect the needed function with file tools, e.g. search `def tencent_quote`, `def eastmoney_reports`, `def daily_dragon_tiger`, etc.

## Dependencies

- `requests`, `pandas`, `stockstats`, `mootdx`, `akshare`
- `yfinance` for US stock fundamentals

## Notes

- **Proxy**: For US stock data (via `yfinance`), you may need to set environment variables if your network cannot reach Yahoo Finance directly:
  ```bash
  export HTTP_PROXY="http://<proxy_ip>:<port>"
  export HTTPS_PROXY="http://<proxy_ip>:<port>"
  ```
- **A-Share/HK**: Data is primarily fetched via `akshare` (EastMoney), which usually works best with a direct connection in China. The tool automatically detects proxy issues and attempts direct connection for these markets.

## Data source priority and safety

**Priority rule:** if a task can be answered by **mootdx or Tencent**, use those first. Use Eastmoney only for its exclusive datasets.

| Priority | Source | Use | Notes |
|---|---|---|---|
| 1 | mootdx / 通达信 TCP 7709 | K线、盘口、逐笔、财务快照、F10 | Stable from China networks; overseas may timeout |
| 2 | Tencent Finance | 实时价、PE/PB、市值、换手率、涨跌停、指数/ETF | HTTP GBK, usually robust |
| 3 | 同花顺 / 百度 / 新浪 / 巨潮 | 题材、北向、K线、财报、公告 | Mostly free HTTP |
| 4 | iwencai | NL 研报/公告/新闻搜索 | Requires `IWENCAI_API_KEY` |
| Last | Eastmoney | 龙虎榜、解禁、两融、大宗、股东、分红、资金流、研报、新闻 | Has IP/rate-limit risk; always throttle |

**多数据源 Fallback 设计（吸收自 daily_stock_analysis）：**
- 数据源按优先级尝试，一个失败自动降级到下一个，不宕机
- 单一数据源失败不会导致整个分析流程中断，除非所有数据源都失败
- 超时/retry 处理保证稳定性

**Eastmoney anti-ban rules:**

- All Eastmoney calls must go through upstream `em_get()`.
- Serial only; no threading/async concurrency.
- Keep `EM_MIN_INTERVAL >= 1.0`; for batch screening use `1.5–2.0` seconds.
- Use browser-like UA and Referer; upstream snippets include these.
- If `403` / `429` / timeout / empty data appears, slow down, retry later, or switch network.


Known observed thresholds from upstream: `>5 req/s`, `>=10` concurrent connections, `>=200 req/min`, `>=300 req/5min` can trigger restrictions.

## Important version notes

- v3.2.4 fixes mootdx 0.11.x fresh-install `BESTIP.HQ=""` crash by requiring `tdx_client()` helper. Do **not** call bare `Quotes.factory(market='std')`; use upstream `tdx_client()`.
- In Hermes' main venv, avoid installing `mootdx` directly unless necessary: `mootdx 0.11.7` pins `httpx<0.26` and `tenacity<9`, which conflicts with `hermes-agent` (`httpx==0.28.1`, `tenacity==9.1.4`). If mootdx is needed, prefer a separate venv or restore Hermes deps afterwards with `python3 -m pip install 'httpx[socks]==0.28.1' 'tenacity==9.1.4'`.
- v3.2.3 adds Eastmoney industry reports `eastmoney_industry_reports(industry_code='*')`; PDF download reuses `download_pdf()`.
- v3.2.2 replaces failed Baidu concept-block endpoint with `eastmoney_concept_blocks()` and fixes cninfo orgId lookup via `szse_stock.json`.
- v3.2 adds `em_get()` throttling and marks CLS/财联社 old flash API as deprecated; use Eastmoney global news instead.
- Upstream `SKILL.md` frontmatter may still say `version: 3.2.3`; README/CHANGELOG identify the current repo state as v3.2.4.

## Function map

Search these names in upstream `SKILL.md`:

### Helpers

- `tdx_client()` — create mootdx client safely, avoiding BESTIP empty-string bug.
- `get_prefix(code)` — `6/9 -> sh`, `8 -> bj`, otherwise `sz`.
- `em_get()` — throttled Eastmoney GET wrapper.
- `eastmoney_datacenter()` — shared datacenter query helper.

### Quotes / K-lines

- `tencent_quote(codes)` — batch quote, PE(TTM), PB, total/float market cap, turnover, limits.
- `baidu_kline_with_ma(code, start_time='')` — daily K-line with MA fields.
- mootdx snippets: `client.bars`, `client.quotes`, `client.transaction`.

### Research reports

- `eastmoney_reports(code, max_pages=5)` — stock reports.
- `eastmoney_industry_reports(industry_code='*', max_pages=5, begin='2024-01-01')` — industry reports.
- `download_pdf(record, target_dir='./reports')` — report PDF.
- `ths_eps_forecast(code)` — consensus EPS from 10jqka.
- `iwencai_search(query, channel='report', size=50)` — NL semantic search, key required.
- `iwencai_query(query, page=1, limit=50)` — structured NL data, key required.
- `dedup_articles(articles)` — deduplicate iwencai results.

### Signals

- `ths_hot_reason(date=None)` — strong stocks + theme reason tags.
- `hsgt_realtime()` — northbound minute flow.
- `_save_northbound_snapshot()` / `_load_northbound_history()` — local northbound cache.
- `eastmoney_concept_blocks(code)` — sector/concept/region membership.
- `eastmoney_fund_flow_minute(code)` — intraday minute fund flow.
- `dragon_tiger_board(code, trade_date, look_back=30)` — per-stock dragon-tiger board and seats.
- `daily_dragon_tiger(trade_date=None, min_net_buy=None)` — full-market dragon-tiger board.
- `lockup_expiry(code, trade_date, forward_days=90)` — lockup history/upcoming.
- `industry_comparison(top_n=20)` — Eastmoney industry ranking.

### Capital / chips

- `margin_trading(code, page_size=30)` — margin trading.
- `block_trade(code, page_size=20)` — block trades.
- `holder_num_change(code, page_size=10)` — shareholder count trend.
- `dividend_history(code, page_size=20)` — dividends/bonus/splits.
- `stock_fund_flow_120d(code)` — 120-day daily fund flow.

### News / fundamentals / filings

- `eastmoney_stock_news(code, page_size=20)` — stock news.
- `eastmoney_global_news(page_size=50)` — global financial news; use instead of deprecated CLS flash.
- `eastmoney_stock_info(code)` — industry, total/float shares, market cap, listing date.
- `sina_financial_report(code, report_type='lrb', num=8)` — `lrb` income, `fzb` balance sheet, `llb` cash flow.
- `cninfo_announcements(code, page_size=30)` — cninfo announcements.

### Valuation helpers

- `forward_pe(price, eps_forecast)`
- `pe_digestion(current_pe, cagr, target_pe=30)`
- `calc_peg(pe, cagr)`
- `full_valuation(code)` — combined example; inspect before using because it depends on multiple endpoints.

## Quick smoke tests

### Tencent quote, no extra packages

```python
import urllib.request, json

def tencent_quote(codes):
    pref=[]
    for c in codes:
        if c.startswith(('6','9')): pref.append('sh'+c)
        elif c.startswith('8'): pref.append('bj'+c)
        else: pref.append('sz'+c)
    req=urllib.request.Request('https://qt.gtimg.cn/q='+','.join(pref), headers={'User-Agent':'Mozilla/5.0'})
    data=urllib.request.urlopen(req, timeout=10).read().decode('gbk')
    out={}
    for line in data.strip().split(';'):
        if not line.strip() or '=' not in line or '"' not in line: continue
        key=line.split('=')[0].split('_')[-1]
        vals=line.split('"')[1].split('~')
        if len(vals)<53: continue
        code=key[2:]
        out[code]={
            'name': vals[1],
            'price': float(vals[3]) if vals[3] else None,
            'change_pct': float(vals[32]) if vals[32] else None,
            'pe_ttm': float(vals[39]) if vals[39] else None,
            'mcap_yi': float(vals[44]) if vals[44] else None,
            'pb': float(vals[46]) if vals[46] else None,
        }
    return out

print(json.dumps(tencent_quote(['600519','000001']), ensure_ascii=False, indent=2))
```

### Eastmoney industry ranking, throttled

```python
import time, random, requests, json
UA='Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36'
EM_SESSION=requests.Session(); EM_SESSION.headers.update({'User-Agent': UA})
EM_MIN_INTERVAL=1.0
_last=[0.0]

def em_get(url, params=None, headers=None, timeout=15):
    wait=EM_MIN_INTERVAL-(time.time()-_last[0])
    if wait>0: time.sleep(wait+random.uniform(0.1,0.5))
    try: return EM_SESSION.get(url, params=params, headers=headers, timeout=timeout)
    finally: _last[0]=time.time()

r=em_get('https://push2.eastmoney.com/api/qt/clist/get', params={
    'pn':'1','pz':'20','po':'1','np':'1','fltt':'2','invt':'2',
    'fs':'m:90+t:2','fields':'f2,f3,f4,f12,f13,f14,f104,f105,f128,f136,f140,f141,f207'
})
d=r.json(); items=(d.get('data') or {}).get('diff') or []
if isinstance(items, dict): items=list(items.values())
print(json.dumps([{'name':x.get('f14'), 'change_pct':x.get('f3'), 'leader':x.get('f140')} for x in items[:5]], ensure_ascii=False, indent=2))
```

### Telegram / gateway output budget for stock reports

When answering from Telegram or any gateway with long tool logs/history, keep the visible answer short to avoid Hermes/model `finish_reason='length'` failures:

- Default to a concise report: `结论 / 叙事核验 / 机构与资金 / 技术位 / 风险 / 观察触发条件`.
- Aim for **≤ 1,500 Chinese characters** in the chat reply unless the user explicitly asks for a full report.
- For detailed research, write the full version to a local Markdown file and return only: summary + file path or `MEDIA:` attachment.
- Do not paste large raw tables, long terminal output, full news lists, or full research-report abstracts into chat. Summarize and cite key numbers only.
- If multiple data sources are needed, collect with scripts, reduce/aggregate in Python first, then send the reduced facts to the model.
- If a previous run hit `Response truncated due to output length limit`, retry with a fresh `/reset` context and explicitly ask for `800字以内，不展开长表，详细版保存md文件`.

### 大盘中期底部判断（陶博士体系）

判断指数见到中期底部，必须满足三个必要条件：
1. **必须有领涨的主流热点板块**
2. **代表市场真实走势的指数（如深证综指399106）必须向上站稳20日线**
3. **最弱势的指数必须明显止跌**（不要求它们后期涨幅大，止跌是必要条件，止跌不代表一定会涨）

三个条件必须同时满足，缺一不可。满足后可以判断中期底部大概率成立。

- **Three-layer filter / multi-timeframe**: judge stock using daily + weekly + monthly structure, not daily K-line alone. Combine technical structure, psychology/crowding, and position/risk management.
- **RPS / relative strength**: prefer stocks with high RPS or relative strength; article repeatedly uses `RPS > 87/90/95` as thresholds. In our data workflow, approximate RPS by ranking recent 3m/6m/12m returns across A-shares or within sector when exact RPS is unavailable. Author 陶博士最新将选股标准从 RPS>90 提高到 **RPS>95**，只筛选市场最强股票。
- **One-year high + platform breakout**: key technical trigger is stock price making a one-year high, preferably with volume expansion and breakout from a long consolidation platform. If platform is short, label as `形态不完美，追高风险高`.
- **Earnings surprise is mandatory for growth setups**: after finding strong technical structure, verify whether rise is driven by earnings exceeding expectations / analysts raising EPS forecasts. If not supported by earnings or guidance, label `技术强但基本面未确认，放弃或仅观察`.
- **Preferred buy zones to evaluate, not recommend blindly**:
  1. Pocket pivot / early right-side launch after a complete intermediate correction.
  2. One-year high + high relative strength + volume + long-platform breakout.
  3. If missed, first pullback to 10-day, 20-day, 50-day/10-week, or 120/200-day / 20-30-week moving averages.
- **Complete intermediate correction**: ideal correction from stage high is ≤25–30%; weekly closes should be narrow/compact; long low-volatility sideways base is better.
- **Cycle direction selection**: adhere to "everything is cyclical", 3-5-year cycle, reversal effect is significant: over a 3-5 year cycle, past losers (poor performance last 3-5 years) will usually outperform past winners by 20-30 percentage points; so prioritize sectors that have been weak for 3-5 years and starting to strengthen, avoid old hot sectors that have been bullish for 3-5 years.
### Core investment philosophy (陶博士 after 2017.10)

Philosophy evolved from "select timing then select stock" to **"select the right stock then buy at the right time"** (选对股买对时机):

Four key points:
1. Unwaveringly adhere to the **RPS (relative price strength) first** principle
2. Must conduct in-depth understanding and research on the stock's fundamentals
3. Must insist on buying at the **correct buy point**
4. Must attach great importance to **sector effect** (buy leading stocks in strong sectors)

### Buying rules:

- First choice buy point: **pocket pivot** after full adjustment — after buying at correct pocket pivot, price quickly moves away from cost, rarely need stop loss.
- If missed first buy point: consider pullback buy at first drop below 10-day → 20-day → 50-day, requires previous buy point already proven successful (15-20% gain already).
- 8-week holding rule (from O'Neil): if a stock rises 20% **within 8 weeks**, you must hold it for at least **8 weeks** — big trends need time to develop, don't cash out early; your goal is to capture big profits when you are right, not just small profits.
- Livermore: "You don't make big money by thinking right, you make big money by **holding on**" — being right and being able to hold the position are two different skills; it takes courage and patience to hold through corrections.

### N倍股必经之路（陶博士体系）
- **领先板块原则**：领先于大盘进入牛市走势（低点不断上移+高点不断上移）、提前于大盘出现三线翻红的板块，是N倍牛股的高发区，必须优先跟踪研究；历史案例：2019年白酒、苹果链提前翻红后走出大行情，当前（2022）医药、信创、软件提前走强，其中可能已跑出长线N倍牛股。
- **周期方向选择**：坚持万物皆周期，3-5年为一个周期，反转效应显著：以3-5年为周期，过去表现不佳的输家，未来表现通常显著好于过去的赢家，历史数据超额收益可达20-30个百分点；选股方向优先选择过去3-5年表现不佳、最近开始走强的板块，回避已经牛了3-5年的旧热点。
- **Chip/turnover stability**: for long bull candidates, prefer stable chips and lower turnover; article mentions avoiding daily turnover >10% and preferring ≤3% for long-term candidates. Treat as style preference, not universal rule.
- **Institutional proxies**: check northbound holdings/flows and fund holdings, but only as supporting evidence. Do not treat fund/northbound holding alone as buy reason.
- **Tenbagger candidate heuristics**: early market cap <50亿, newer listings/次新, RPS >90, one-year high, strong net-profit growth, and room for market cap expansion. For large caps this module is mostly for momentum/timing, not tenbagger claims.
- **Sell/risk clues**: long upper shadow, break/test of 10-day line followed by weak rebound, index medium-term signal ending, and market trend deterioration.

Suggested output block for single-stock reports:

```text
陶博士动量成长检查：
- 相对强度/RPS近似：...
- 一年新高/平台突破：...
- 业绩超预期证据：...
- 月线反转/站上年线：...
- 周/月线结构：...
- 均线与回踩买点：10日/20日/50日/10周/120日...
- 筹码稳定/换手：...
- 结论：通过 / 部分通过 / 不通过；若不通过，说明缺哪一项。
```

- **月线反转补充（来自 https://www.cnblogs.com/jessoat/p/10508551.html）：**

### 板块指数RPS与三线翻红（陶博士体系）

**板块RPS编制步骤（通达信）：**

1. 新建自定义板块"板块指数RPS"，加入所有通达信行业/细分板块，总计约500-506个
2. 新建指标`EXTRS`：`EXTRS:(C-REF(C,N))/REF(C,N);`
3. 扩展数据管理器配置（.902）：
   | 扩展数据 | 参数N | 用途 |
   |----------|-------|------|
   | 数据6 | 5 | 5日RPS |
   | 数据7 | 10 | 10日RPS |
   | 数据8 | 15 | 15日RPS |
   | 数据9 | 20 | 20日RPS |
   | 数据10 | 50 | 50日RPS |
   全部勾选"精确复权"和"生成横向排名数据（0-1000归一化）"

4. 副图指标`RPS板块`：
   ```
   U1:=EXTDATA_USER(6,0);{5天的}
   RPS5:U1/10,LINETHICK2,COLORLICYAN;
   IF(RPS5>=M,RPS5,DRAWNULL),LINETHICK2,COLORRED;

   W1:=EXTDATA_USER(7,0);{10天的}
   RPS10:W1/10,LINETHICK2,COLORBROWN;
   IF(RPS10>=M,RPS10,DRAWNULL),LINETHICK2,COLORRED;

   X1:=EXTDATA_USER(8,0);{15天的}
   RPS15:X1/10,LINETHICK2,COLORYELLOW;
   IF(RPS15>=M,RPS15,DRAWNULL),LINETHICK2,COLORRED;

   Y1:=EXTDATA_USER(9,0);{20天的}
   RPS20:Y1/10,LINETHICK2,COLORGREEN;
   IF(RPS20>=M,RPS20,DRAWNULL),LINETHICK2,COLORRED;

   Z1:=EXTDATA_USER(10,0);{50天的}
   RPS50:Z1/10,LINETHICK2,COLORWHITE;
   IF(RPS50>=M,RPS50,DRAWNULL),LINETHICK2,COLORRED;
   ```
   参数M默认96，代表只显示RPS>96（最强前4%）的红线；506个板块M=96，若板块到650个则M=97。

**三线翻红（小黄人指标，主图叠加）：**

任意三条短期RPS（5/10/15/20）大于90，出小黄人信号，是板块强势启动信号：

```
BK5:=EXTDATA_USER(6,0);{5天的RPS}
RPSBK5:=BK5/10;
BK01:=IF(RPSBK5<=90,0,1);{RPSBK5大于90};

BK10:=EXTDATA_USER(7,0);{10天的RPS}
RPSBK10:=BK10/10;
BK02:=IF(RPSBK10<=90,0,1);{RPSBK10大于90};

BK15:=EXTDATA_USER(8,0);{15天的RPS}
RPSBK15:=BK15/10;
BK03:=IF(RPSBK15<=90,0,1);{RPSBK15大于90};

BK20:=EXTDATA_USER(9,0);{20天的RPS}
RPSBK20:=BK20/10;
BK04:=IF(RPSBK20<=90,0,1);{RPSBK20大于90};

DRAWICON(BARSSINCEN((BK01 AND BK02 AND BK03),20)=0,LOW,15);
DRAWICON(BARSSINCEN((BK01 AND BK02 AND BK04),20)=0,LOW*0.98,15);
DRAWICON(BARSSINCEN((BK01 AND BK03 AND BK04),20)=0,LOW*0.96,15);
DRAWICON(BARSSINCEN((BK02 AND BK03 AND BK04),20)=0,LOW*0.94,15);
```

**使用方法：**
- 每日收盘后下载日线数据，刷新扩展数据
- .401进入指标排序，附加RPS板块，按RPS5排序，结合成交金额，一秒锁定当前最强板块
- 提前翻红的板块更容易出N倍牛股

---

### "一线红"每日选股公式（陶博士）

作者每日选股，新持仓基本都来自这个选股结果：

```
KD120:=EXTDATA_USER(1,0);{120天的RPS}
RPSKD120:=KD120/10;
KD01:=IF(RPSKD120<=90,0,1);{RPS120大于90};

KD250:=EXTDATA_USER(2,0);{250天的RPS}
RPSKD250:=KD250/10;
KD02:=IF(RPSKD250<=90,0,1);{RPS250大于90};

KD50:=EXTDATA_USER(3,0);{50天的RPS}
RPSKD50:=KD50/10;
KD03:=IF(RPSKD50<=87,0,1);{RPS50大于87};

KD20:=EXTDATA_USER(4,0);{20天的RPS}
RPSKD20:=KD20/10;
KD04:=IF(RPSKD20<=95,0,1);{RPS20大于95};

KD1:=KD01 OR KD02 OR KD03 OR KD04;

JJXG:=H/HHV(HIGH,N)>0.85;{当前最高价距离N日新高不到15%}

KD1 AND JJXG;
```

**条件解读：**
1. RPS条件（满足其一）：RPS120>90 / RPS250>90 / RPS50>87 / RPS20>95
2. 位置条件：股价距离N日新高不到15%，临近突破位置

---

### 指数中期信号与MACD背离

**指数中期信号产生条件：**
- 作者会提前明确宣布点位条件，例如2022年10月：深证综指（399106）收盘站上2040点才确认中期买入信号
- 提前公开条件，不模棱两可

**MACD背离要点：**
- MACD柱和价格的底背离是技术分析中最强烈的信号，一年只出现几次，可靠性极高
- 真正的背离要求：背离后MACD柱必须**穿越回0线**
- 多重背离（月线+周线MACD柱+MACD线同时底背离）是极小概率事件，一旦出现必须高度重视，大概率是历史性大底

**案例：全指医药（000991）2022年**
- 出现月线MACD柱底背离 + 周线MACD柱+MACD线双重底背离，历史首次
- 判断为大底区域，允许回踩但不创新低，事后验证正确

### 月线反转公式（陶博士 6.4版本，最新稳定版）

**前置配置：**
- 扩展数据1 → 120天RPS
- 扩展数据3 → 50天RPS

**主图指标完整源码（显示黄色笑脸信号）：**
```
MA10:MA(CLOSE,10);
MA20:MA(CLOSE,20);
MA50:MA(CLOSE,50);
MA120:MA(CLOSE,120);
MA200:MA(CLOSE,200);
MA250:MA(CLOSE,250);

Z50:=EXTDATA_USER(3,0);{50天的}
RPS50:=Z50/10;
FYX11:=IF(RPS50>=87,1,0);{RPS50大于87}

Z120:=EXTDATA_USER(1,0);{120天的}
RPS120:=Z120/10;
FYX12:=IF(RPS120>=90,1,0);{RPS120大于90}

FYX130:=RPS50>=90 OR RPS120>=90;{当天RPS50或RPS120大于90}
FYX131:=C>=HHV(C,70);{创70日最高收盘价}
FYX13:=FYX130 AND FYX131;{创70日新高，且RPS满足}

FYX1:=FYX11 OR FYX12;

FYX21:=LLV(L,50)>LLV(L,200) AND FYX13;{50日内最低价大于200日内最低价}
FYX22:=LLV(L,30)>LLV(L,120) AND FYX13;{30日内最低价大于120日内最低价}
FYX23:=LLV(L,20)>LLV(L,50);{20日内最低价大于50日内最低价}
FYX2:=FYX21 OR FYX22 OR FYX23;{结构紧凑}

NH80:=IF(H<HHV(H,80),0,1);
FYX31:=COUNT(NH80,10);{10天内曾创80日新高}
FYX32:=(C>=HHV(C,50) OR H>=HHV(H,50)) AND FYX130;{当天创50日新高，且RPS满足}
FYX3:=FYX31 OR FYX32;

FYX4:=C>MA(C,20) AND C>MA(C,200) AND MA(C,120)/MA(C,200)>0.9;{站上20日线和200日线}

NN200:=IF(C>MA(C,200),1,0);
AA200:=COUNT(NN200,45);
NN250:=IF(C>MA(C,250),1,0);
AA250:=COUNT(NN250,45);
FYX51:=AA200>=2 AND AA200<45;
LNN200:=IF(L<MA(C,200),1,0);
LAA200:=COUNT(LNN200,45);
FYX52:=LAA200>0 AND AA200>2;{45天内曾跌破，且站上≥3天}
LNN250:=IF(L<MA(C,250),1,0);
LAA250:=COUNT(LNN250,45);
FYX53:=LAA250>0 AND AA250>2;
FYX5:=FYX51 OR FYX52 OR FYX53;

FYX6011:=MA(C,120)>=REF(MA(C,120),10) OR MA(C,200)>=REF(MA(C,200),10);
FYX6012:=MA(C,120)>=REF(MA(C,120),15) OR MA(C,200)>=REF(MA(C,200),15);
FYX601:=FYX6011 OR FYX6012;
FYX6021:=MA(C,120)>=REF(MA(C,120),10) AND MA(C,200)>=REF(MA(C,200),10);
FYX6022:=MA(C,120)>=REF(MA(C,120),15) AND MA(C,200)>=REF(MA(C,200),15);
FYX602:=FYX6021 OR FYX6022;
FYX603:=MA(C,120)>MA(C,200) AND FYX601; {均线多头排列}

FYX61:=HHV(H,30)/LLV(L,120)<1.50 AND FYX601;{<1.5倍，120天线或200天线向上}
FYX62:=HHV(H,30)/LLV(L,120)<1.55 AND FYX602;{<1.55倍，120+200天线都向上}
FYX63:=HHV(H,30)/LLV(L,120)<1.65 AND FYX603 AND FYX13;{<1.65倍，多头排列+RPS新高满足}
FYX6:=FYX61 OR FYX62 OR FYX63;

FYX71:=HHV(H,5)/HHV(H,120)>0.85;{距离120日新高不到15%}
FYX72:=HHV(H,5)/HHV(H,120)>0.8 AND FYX13;{不到20%，且满足RPS新高}
FYX73:=C/HHV(H,10)>0.9;{收盘价距离10日新高不到10%}
FYX7:=(FYX71 OR FYX72) AND FYX73;

YXFZ:=FYX1 AND FYX2 AND FYX3 AND FYX4 AND FYX5 AND FYX6 AND FYX7;
DRAWICON(BARSSINCEN(YXFZ,15)=0,LOW,34);{画黄色笑脸}
```

**条件选股公式（选股用）：**
```
Z50:=EXTDATA_USER(3,0);{50天的}
RPS50:=Z50/10;
FYX11:=IF(RPS50>=87,1,0);{RPS50大于87}

Z120:=EXTDATA_USER(1,0);{120天的}
RPS120:=Z120/10;
FYX12:=IF(RPS120>=90,1,0);{RPS120大于90}

FYX130:=RPS50>=90 OR RPS120>=90;
FYX131:=C>=HHV(C,70);
FYX13:=FYX130 AND FYX131;
FYX1:=FYX11 OR FYX12;

FYX21:=LLV(L,50)>LLV(L,200) AND FYX13;
FYX22:=LLV(L,30)>LLV(L,120) AND FYX13;
FYX23:=LLV(L,20)>LLV(L,50);
FYX2:=FYX21 OR FYX22 OR FYX23;

NH80:=IF(H<HHV(H,80),0,1);
FYX31:=COUNT(NH80,10);
FYX32:=(C>=HHV(C,50) OR H>=HHV(H,50)) AND FYX130;
FYX3:=FYX31 OR FYX32;

FYX4:=C>MA(C,20) AND C>MA(C,200) AND MA(C,120)/MA(C,200)>0.9;

NN200:=IF(C>MA(C,200),1,0);
AA200:=COUNT(NN200,45);
NN250:=IF(C>MA(C,250),1,0);
AA250:=COUNT(NN250,45);
FYX51:=AA200>=2 AND AA200<45;
LNN200:=IF(L<MA(C,200),1,0);
LAA200:=COUNT(LNN200,45);
FYX52:=LAA200>0 AND AA200>2;
LNN250:=IF(L<MA(C,250),1,0);
LAA250:=COUNT(LNN250,45);
FYX53:=LAA250>0 AND AA250>2;
FYX5:=FYX51 OR FYX52 OR FYX53;

FYX6011:=MA(C,120)>=REF(MA(C,120),10) OR MA(C,200)>=REF(MA(C,200),10);
FYX6012:=MA(C,120)>=REF(MA(C,120),15) OR MA(C,200)>=REF(MA(C,200),15);
FYX601:=FYX6011 OR FYX6012;
FYX6021:=MA(C,120)>=REF(MA(C,120),10) AND MA(C,200)>=REF(MA(C,200),10);
FYX6022:=MA(C,120)>=REF(MA(C,120),15) AND MA(C,200)>=REF(MA(C,120),15);
FYX602:=FYX6021 OR FYX6022;
FYX603:=MA(C,120)>MA(C,200) AND FYX601;

FYX61:=HHV(H,30)/LLV(L,120)<1.50 AND FYX601;
FYX62:=HHV(H,30)/LLV(L,120)<1.55 AND FYX602;
FYX63:=HHV(H,30)/LLV(L,120)<1.65 AND FYX603 AND FYX13;
FYX6:=FYX61 OR FYX62 OR FYX63;

FYX71:=HHV(H,5)/HHV(H,120)>0.85;
FYX72:=HHV(H,5)/HHV(H,120)>0.8 AND FYX13;
FYX73:=C/HHV(H,10)>0.9;
FYX7:=(FYX71 OR FYX72) AND FYX73;

YXFZ:=FYX1 AND FYX2 AND FYX3 AND FYX4 AND FYX5 AND FYX6 AND FYX7;
YXFZXG:=BARSSINCEN(YXFZ,15)=0;
YXFZXG;
```

**版本改进：**
- 6.3版本开始：过滤了大量虚假信号，信号整体右移，成功率提升
- 6.4版本：修复了6.3版本的几个小错误，是当前稳定版本

**十倍股暴涨启动买点（来自 十倍医药股复盘）：**

- 第一波剧烈大涨启动后，**首次回落到10日线下方 / 20日线下方** 是极佳低吸买点
- 操作流程：跟踪月度涨幅榜 → 发现大涨幅股票 → 加入观察 → 等回踩均线买点介入
- 不是所有大涨都能走十倍，大多数只能翻倍，依然要严格止损

**月线反转后的买点体系（陶博士）**

月线反转信号出现后，有四个买点选择，分批验证原则：**只有前一个买点被证明正确（买入后迅速脱离成本），才考虑下一个更低均线的买点**。

1. **第一买点**：月线反转信号出现后，立即买入
2. **第二买点**：首次回踩跌破10日线，低吸买入
3. **第三买点**：首次回踩跌破20日线，低吸买入
4. **第四买点**：耐心等待指数中期信号确认之后再买入（从容研究基本面）

**资金管理规则**：
- 如果10日线买点买入后，下跌向50日线移动，说明买点错误，直接止损，放弃后续50日线/120日线买点
- 只有前一个买点正确（上涨），才考虑下一个更低买点，不会越跌越买越套越深

**换手率阈值（来自 火车每日观察选股公式）：**

- 每日观察模式：日换手率 < 25%
- 顺向火车轨模式：日换手率 < 15%
- 机构票首日拉升换手率可能冲高（甚至到30%），只要后续回落稳定，不需要直接排除，结合龙虎榜机构买入信号综合判断
- 这是经验数据，非标准答案，但可以作为参考

**反转效应选股原则（对比动量效应）：**

- 动量效应：RPS 优先级最高，要求 RPS120/RPS250 > 90/95
- 反转效应：依然优先 RPS，但标准可以适当放松（不硬性要求 > 90）
- 反转效应其它条件：股价创一年新高 + 明显的板块效应（板块集体反转）
- 板块节奏策略：同一主线中，先涨的已经涨了N倍之后，重心转向寻找刚刚启动的后发反转股

**每日观察选股公式（陶博士）版本演进：**

1.0版本（2024.10）：
```
XG120:=EXTDATA_USER(1,0);{120天RPS}
RPSXG120:=XG120/10;
XG250:=EXTDATA_USER(2,0);{250天RPS}
RPSXG250:=XG250/10;

// 条件1：最近5天创一年新高 + RPS≥96
XG11:=COUNT(HIGH=HHV(HIGH,250),5)>=1;
XG12:=IF(RPSXG120<=96,0,1) OR IF(RPSXG250<=96,0,1);
XG1:=XG11 AND XG12;

// 条件2：RPS≥98 + 收盘价 ≥ 0.5 * 一年新高（允许回撤50%）
XG21:=C/HHV(H,250)>=0.5;
XG22:=IF(RPSXG120<=98,0,1) OR IF(RPSXG250<=98,0,1);
XG2:=XG21 AND XG22;

XG3:=VOL/CAPITAL*100<20;{换手率<20%}
(XG1 OR XG2) AND XG3;
```

2.0版本（2024.11）：解决不同券商RPS四舍五入差异，新增RPS50条件
```
XG120:=EXTDATA_USER(1,0);{120天RPS}
RPSXG120:=XG120/10;
XG250:=EXTDATA_USER(2,0);{250天RPS}
RPSXG250:=XG250/10;
XG50:=EXTDATA_USER(3,0);{50天RPS}
RPSXG50:=XG50/10;

XG11:=COUNT(HIGH=HHV(HIGH,250),5)>=1;
XG12:=IF(RPSXG120<=95.99,0,1) OR IF(RPSXG250<=95.99,0,1);
XG13:=IF(RPSXG120<=94.99,0,1) AND IF(RPSXG50<=94.99,0,1);{新增RPS120>95 且 RPS50>95}
XG1:=XG11 AND (XG12 OR XG13);

XG21:=C/HHV(H,250)>=0.5;
XG22:=IF(RPSXG120<=97.99,0,1) OR IF(RPSXG250<=97.99,0,1);
XG2:=XG21 AND XG22;

XG3:=VOL/CAPITAL*100<20;
(XG1 OR XG2) AND XG3;
```

3.0版本（2024.12）：提高回撤要求，不关注下跌超30%，拆分条件
```
XG120:=EXTDATA_USER(1,0);{120天RPS}
RPSXG120:=XG120/10;
XG250:=EXTDATA_USER(2,0);{250天RPS}
RPSXG250:=XG250/10;
XG50:=EXTDATA_USER(3,0);{50天RPS}
RPSXG50:=XG50/10;

// 条件1：最近5天收盘价创一年新高
XG11:=COUNT(C=HHV(C,250),5)>=1;
XG12:=IF(RPSXG120<=95.99,0,1) OR IF(RPSXG250<=95.99,0,1);
XG13:=IF(RPSXG120<=94.99,0,1) AND IF(RPSXG50<=94.99,0,1);
XG1:=XG11 AND (XG12 OR XG13);

// 条件2：回撤≤15%（C>0.85*一年新高），RPS≥97
XG21:=C/HHV(C,250)>=0.85;
XG22:=IF(RPSXG120<=96.99,0,1) OR IF(RPSXG250<=96.99,0,1);
XG2:=XG21 AND XG22;

// 条件3：回撤≤30%（C>0.70*一年新高），RPS≥98
XG31:=C/HHV(C,250)>=0.70;
XG32:=IF(RPSXG120<=97.99,0,1) OR IF(RPSXG250<=97.99,0,1);
XG3:=XG31 AND XG32;

XG4:=VOL/CAPITAL*100<20;
(XG1 OR XG2 OR XG3) AND XG4;
```

**蓝色钻石公式（陶博士，捕捉强势股第二波）：**


1. Use `tencent_quote([code])` for price, PE/PB, market cap.
2. Use `ths_eps_forecast(code)` for consensus EPS if needed.
3. Use `eastmoney_reports(code, max_pages=1)` for latest analyst reports.
4. Compute `forward_pe`, `calc_peg`, and explain uncertainty.

### New target research

1. `tencent_quote` — price/valuation/liquidity.
2. Use the **叙事核验 + 机构/聪明钱检查** module before giving conclusions:
   - Extract the market narrative in one sentence, e.g. `算力 + 5G + AI基础设施`.
   - Verify the narrative with hard data: revenue/profit trend, announcements, research-report assumptions, sector/concept membership, and whether current price/valuation already reflects it.
   - For A-shares, check available institutional/smart-money proxies: northbound flow if applicable, dragon-tiger board, margin trading, shareholder-count trend, fund holdings/disclosures when available, main fund flow, and recent announcements/research.
   - Explicitly label unsupported narrative links as `待验证` or `伪正确风险`; never treat institutional holding or fund-flow data as a direct buy/sell signal.
3. `eastmoney_stock_info` — industry/listing/share base.
4. `eastmoney_concept_blocks` — concept and sector membership.
5. `eastmoney_reports` + optional `download_pdf` — institutional coverage.
6. `eastmoney_fund_flow_minute` or `stock_fund_flow_120d` — fund flow.
7. `dragon_tiger_board` / `daily_dragon_tiger` — active money and seats.
8. `lockup_expiry`, `margin_trading`, `holder_num_change` — overhang and chip structure.
9. `eastmoney_stock_news` + `cninfo_announcements` — news/filings check.

### Theme / sector research

1. `ths_hot_reason()` for current strong-stock reasons.
2. Count reason tags with `Counter` to find hot themes.
3. `industry_comparison()` for industry rotation.
4. `eastmoney_industry_reports('*')` and filter `industryName` for recent sector reports.
5. Use `iwencai_search` only when semantic cross-theme search is needed and key is available.

## Pitfalls

- This is **data collection**, not investment advice. Always include timestamp/source and uncertainty.
- A股 data endpoints are unofficial public web APIs; field formats can change without notice.
- Tencent API uses GBK and `~`-separated fields; PB is field `46`, not `43` (`43` is amplitude).
- Eastmoney `diff` may be list or dict; normalize dict with `list(diff.values())`.
- Eastmoney data may be empty on non-trading days, before updates, or when rate-limited.
- Some mainland residential IPs can see intermittent Eastmoney `HTTP 000`/empty responses; retry later or change network.
- mootdx TCP 7709 is often poor from overseas; use `tdx_client()` and be ready to fallback to Tencent/Baidu/other HTTP data.
- 同花顺热点 `reason` can be empty before post-market update or for some ST stocks.
- 北向历史 is self-cached; first run has little history.
- CLS/财联社 old flash endpoint is deprecated; use `eastmoney_global_news()`.
- Do not expose or hard-code `IWENCAI_API_KEY`; read it from environment only.
