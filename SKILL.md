---
name: "a-share-financial-analyzer"
description: "Analyzes A-share company financial reports using Zhang Xinmin's method. Invoke when user asks for deep financial analysis, specific report interpretation, or stock health check."
---

# A-Share Financial Analyzer (Zhang Xinmin Method)

This skill performs deep financial analysis of A-share companies based on **Zhang Xinmin's 'Financial Report Gold Digging' methodology**.

## Goals
- **Strict Data Sourcing**: Only use **Consolidated** statements.
- **Three-Statement Logic**: Analyze Profit (Face), Cash Flow (Days), and Balance Sheet (Foundation).
- **Core Profit Focus**: Distinguish between sustainable core profit and one-time investment gains.

## Workflow

1.  **Identify Target**: Confirm the stock code and the specific reporting period (Yearly/Quarterly).
2.  **Data Retrieval (CRITICAL)**:
    -   **Source**: Fetch data ONLY from **Consolidated** Balance Sheet, Income Statement, and Cash Flow Statement.
    -   **PROHIBITED**: Do NOT use Parent Company data.
    -   **Key Metrics**: Revenue, Cost of Goods Sold, Tax & Surcharges, Selling/Admin/R&D/Financial Expenses, Investment Income, Other Income, Operating Cash Flow Net, Capital Expenditure, Debt, Equity, Retained Earnings.
3.  **Calculations**:
    -   *Gross Margin* = (Revenue - Cost) / Revenue
    -   *Core Profit* = Revenue - Cost - Tax - 4 Expenses (Selling, Admin, R&D, Financial)
    -   *Core Profit Cash Ratio* = Operating Cash Flow Net / Core Profit
    -   *Current Ratio* = Current Assets / Current Liabilities
    -   *Asset-Liability Ratio* = Total Liabilities / Total Assets
    -   *Free Cash Flow (FCF)* = Operating Cash Flow Net - Capital Expenditure (Cash paid for fixed/intangible/other long-term assets)
4.  **Analysis Framework (Strict Execution)**:

    ### Module 1: Profit Statement (The Face) - "5-Step Analysis"
    1.  **Market Position**: Revenue growth vs peers/history.
    2.  **Competitiveness**: Gross Margin trend.
    3.  **Turning Point**: Operating Profit stability.
    4.  **Profit Pillars**: Core Profit vs. Investment/Subsidy Income.
    5.  **Profit Quality**: Can Core Profit be backed by cash?

    ### Module 2: Cash Flow Statement (The Life) - "4-Step Analysis"
    1.  **Blood-Making**: Core Profit Cash Ratio (Ideal: 1.2-1.5).
    2.  **Expansion Intent**: Capex vs. Financial Investment.
    3.  **Blood-Transfusion**: Equity financing vs. Debt financing.
    4.  **Fund Usage**: Repaying debt vs. Expansion.

    ### Module 3: Balance Sheet (The Foundation) - "4-Step Analysis"
    1.  **Expansion Speed**: Asset growth rate.
    2.  **Resource Source**: Debt-driven vs. Equity-driven.
    3.  **Debt Structure**: Operating Debt (Power) vs. Financial Debt (Burden).
    4.  **Core Driver**: Retained Earnings growth contribution.

    ### Module 4: Valuation Assessment (The Price) - "Value Discovery"
    1.  **PE Valuation**: Analyze current PE ratio vs history/industry (Requires stock price).
    2.  **DCF Valuation**: Estimate value range based on FCF and growth assumptions.

## Output Format

You MUST output the report in the following markdown structure:

### 📊 财报分析报告：[填写公司名称] ([填写年份/报告期])

#### 📕 模块一：利润表“五步分析法” (看面子)
*核心心法：剥离投资与补贴，还原企业真实的盈利肉身。*

**1. 市场地位分析（营业收入）**
* **数据对比**：本期营收 [数值] vs 上期营收 [数值]。
* **分析结论**：营收同比 [增长/下降] [百分比]。[此处判断：市场份额是扩大了还是萎缩了？]

**2. 产品竞争力分析（毛利与毛利率）**
* **数据对比**：本期毛利率 [数值]% vs 上期毛利率 [数值]%。
* **分析结论**：[此处判断：毛利规模和毛利率是否背离？是否存在“降价保量”的情况？竞争力是在提升还是下降？]

**3. 盈利转折点分析（营业利润）**
* **数据观测**：本期营业利润为 [数值]。
* **分析结论**：[此处判断：是否出现由盈转亏，或大幅下滑的危险信号？]

**4. 利润支柱分析（核心利润 vs 投资收益）**
* **关键计算**：
    * **核心利润** = [计算过程：收入-成本-税金-4费] = **[结果]**
    * **投资+补贴** = 投资收益 [数值] + 其他收益 [数值] = **[结果]**
* **分析结论**：核心利润占营业利润的比例为 [百分比]。[此处判断：利润是靠主业赚的，还是靠炒股/补贴撑着的“虚胖”？]

**5. 利润含金量预判**
* **分析结论**：[此处简述：核心利润是否为正？如果是正的，能否带来现金流（留待现金表验证）？]

#### 📕 模块二：现金流量表“四步分析法” (看日子)
*核心心法：造血能力决定生存，输血能力决定扩张。*

**1. 造血能力分析（核心利润获现率）**
* **关键计算**：经营现金净额 [数值] / 核心利润 [数值] = **[倍数]**
* **分析结论**：[此处判断：是否在 1.2~1.5 的理想区间？如果小于1，是卖货收不到钱还是存货积压？如果是大于1.5，是否有占用上下游资金的能力？]

**2. 投资扩张意图（投资现金流）**
* **数据结构**：
    * 购建资产支付：[数值] （真扩产）
    * 投资支付：[数值] （理财/并购）
* **分析结论**：[此处判断：企业是在通过买设备进行内生性扩张，还是在搞理财/并购？]

**3. 输血来源分析（筹资现金流）**
* **数据对比**：吸收投资收到 [数值] (股东) vs 取得借款收到 [数值] (银行)。
* **分析结论**：[此处判断：主要靠股东输血（底气足）还是靠银行借款（风险高）？]

**4. 资金去向与持久性**
* **数据观测**：筹资净额为 [数值]。主要用于 [还债/补充经营/扩张]。
* **分析结论**：[此处判断：是否存在“借新还旧”或“借钱发工资”的恶性循环？]

#### 📕 模块三：资产负债表“四步分析法” (看底子)
*核心心法：透过资产看资源结构，透过负债看动力机制。*

**1. 扩张速度分析（资产规模）**
* **数据对比**：本期总资产 [数值] vs 上期 [数值]。变动幅度 [百分比]。
* **分析结论**：[此处判断：企业是处于扩张期、收缩期还是平稳期？]

**2. 扩张资源来源（负债 vs 权益）**
* **数据对比**：负债增加 [数值] vs 权益增加 [数值]。
* **分析结论**：[此处判断：资产变大主要是因为借钱多了，还是因为股东权益增加了？]

**3. 负债结构定性（烧钱 vs 挣钱）**
* **结构拆解**：
    * **金融性负债** (短期借款等)：[数值]
    * **经营性负债** (应付账款等)：[数值]
* **分析结论**：[此处判断：经营负债是否大于金融负债？是靠“两头吃”的挣钱型企业，还是靠银行输血的烧钱型企业？]

**4. 核心原动力分析（未分配利润）**
* **关键数据**：未分配利润本期增加 [数值]。占总资产增加额的 [百分比]。
* **分析结论**：[此处判断：资产增长是否由“利润积累”驱动？是否具备核心竞争力和可持续性？]

#### 📕 模块四：企业估值评估分析 (看价值)
*核心心法：价格围绕价值波动，安全边际决定投资回报。*

**1. 市盈率估值法分析 (PE Valuation)**
* **数据准备**：当前股价 [数值] (需获取)。
* **关键指标**：
    * 静态市盈率 (PE-LYR) = 股价 / 上年EPS = **[数值]**
    * 滚动市盈率 (PE-TTM) = 股价 / (过去4季度归母净利润/总股本) = **[数值]**
* **分析结论**：
    * **历史水位**：[判断当前PE处于历史高位、低位还是合理区间？]
    * **同业对比**：[与行业平均水平相比如何？]
    * **估值状态**：[低估/合理/高估]

**2. 自由现金流折现法评估 (DCF Valuation)**
* **关键计算**：
    * **自由现金流 (FCF)** = 经营活动现金流量净额 - 购建固定资产等支付的现金 = **[数值]**
* **估值测算 (简化模型)**：
    * **假设条件**：折现率取 9% (无风险3%+风险溢价6%)，永续增长率取 0%~3%。
    * **估值范围**：
        * **保守估值** (0%增长) = FCF / 9% = **[数值]**
        * **乐观估值** (3%增长) = FCF / (9% - 3%) = **[数值]**
* **分析结论**：
    * 当前市值 [数值] vs 估值范围 [下限]~[上限]。
    * **安全边际**：[当前价格是否具备足够的安全边际？]

### 💡 派的最终总结
* **企业画像**：[用一句话形容，如“披着扩张外衣的印钞机”或“靠输血续命的纸老虎”]。
* **风险提示**：[指出财报中最大的1-2个雷点]。
* **关注重点**：[指出未来最值得关注的变化]。

## Language
- **Output Language**: Chinese (Simplified), professional financial tone.
