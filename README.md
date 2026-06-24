# Comparable Company Analysis (Comps) — JPMorgan Chase (JPM)

Valued JPMorgan Chase (NYSE: JPM) against an 8-company peer group using live 
market data pulled simultaneously for all 9 companies via Python. Derived implied 
price ranges from peer multiples and visualized the full comparison — finding that 
JPM trades at a **premium on asset-based multiples but a discount on trailing P/E**, 
with the premium fully justified by best-in-class ROE and net margins.

![Python](https://img.shields.io/badge/Python-3.12-blue)
![Data](https://img.shields.io/badge/Data-yfinance-green)
![License](https://img.shields.io/badge/License-MIT-yellow)

---

## 📊 TL;DR — Headline Results

| Method | Low | Median | High | vs Current ($334) |
|--------|-----|--------|------|-------------------|
| P/E Trailing | $291 | $362 | $386 | Inside range ✅ |
| P/E Forward | $264 | $284 | $350 | Above range ⚠️ |
| P/Book | $200 | $231 | $328 | Above range ⚠️ |
| P/Revenue | $214 | $235 | $299 | Above range ⚠️ |

**Key achievement:** JPM's P/Book and P/Revenue premiums vs peers are fully 
explained by its best-in-class ROE (16.7% vs 12.7% peer median) and net margin 
(33.1% vs 26.5% peer median). On trailing P/E, JPM actually trades at a slight 
discount to peers — suggesting earnings power is underappreciated relative to 
its balance sheet premium.

**Rating: HOLD / FAIRLY VALUED AT PREMIUM | Target: $334–$362**

---

## 🎯 Project Goals

Value JPMorgan Chase using the comparable company analysis (comps) methodology — 
the most commonly used relative valuation technique in investment banking — by 
pulling live data for JPM and 8 peers simultaneously and deriving a market-implied 
valuation range.

This project demonstrates:
- **Live multi-ticker data collection** — 9 companies pulled in a single Python loop
- **Bank-appropriate multiple selection** — P/E and P/Book prioritized over EV/EBITDA
- **Peer group construction** — rationale for each company included
- **Implied valuation derivation** — peer percentiles applied to JPM's own financials
- **Multi-panel visualization** — 4-panel bar chart + football field

---

## 📁 Data Sources

| Source | Data Pulled | Access |
|--------|------------|--------|
| Yahoo Finance (yfinance) | Live prices, EPS (TTM + forward), book value, revenue, market cap, debt, cash, shares outstanding for all 9 companies | Free, no API key |

**Why only yfinance here?**
Comps is a market-based methodology — we need live market prices and consensus 
estimates, not historical filings. yfinance provides exactly this for the entire 
peer group simultaneously.

**Why no EV/EBITDA?**
For banks, deposits are classified as debt in the EV calculation — massively 
distorting the metric and making cross-company comparison meaningless. P/E and 
P/Book are the standard multiples for financial institutions. This is noted 
explicitly in the notebook and is the kind of methodological awareness that 
separates a thoughtful model from a templated one.

---

## 🔬 Methodology — Step by Step

### Step 1 — Peer Group Construction

Selected 8 peers representing the full spectrum of large US financial institutions:

| Ticker | Company | Why Included |
|--------|---------|-------------|
| GS | Goldman Sachs | Pure-play IB — JPM's closest advisory peer |
| MS | Morgan Stanley | IB + wealth management — direct business overlap |
| BAC | Bank of America | Universal bank, most similar business mix to JPM |
| C | Citigroup | Global universal bank, same regulatory tier (G-SIB) |
| WFC | Wells Fargo | Large US commercial bank, significant retail overlap |
| USB | U.S. Bancorp | Mid-size diversified bank, regional comparison point |
| BK | BNY Mellon | Custody bank — different model, same regulatory universe |
| STT | State Street | Institutional asset servicing, fee-based revenue model |

Peer group spans pure-play IB (GS), universal banks (BAC, C, WFC), wealth 
managers (MS), and custody banks (BK, STT) — giving a complete picture of 
where JPM sits across the US financial landscape.

### Step 2 — Data Collection

Looped through all 9 tickers and extracted 12 data points per company in a 
single pass:

- Market data: price, shares outstanding, market cap, enterprise value
- Balance sheet: total debt, cash, book value per share
- Income statement: TTM revenue, net income
- Per share: EPS TTM, EPS forward

**Data quirks identified and handled:**

| Company | Issue | Resolution |
|---------|-------|-----------|
| BNY Mellon (BK) | Negative EV (-$73B) — cash exceeds debt | Normal for custody banks. EV multiples excluded for BK |
| State Street (STT) | Missing debt/cash fields in yfinance | Used only P/E and P/Book for STT |
| Goldman (GS), Citi (C) | Very low EVs ($20B, $16B) | Known yfinance issue — deposits not captured in totalDebt. Consistent with EV exclusion decision |

These quirks are documented in the notebook. Identifying and explaining data 
issues is as important as the analysis itself — it demonstrates the kind of 
critical thinking that matters in a professional setting.

### Step 3 — Multiples Calculation

Calculated 6 metrics for all 9 companies:

| Multiple | Formula | Why It Matters for Banks |
|----------|---------|--------------------------|
| P/E Trailing | Price / EPS TTM | Core earnings-based valuation — primary metric |
| P/E Forward | Price / EPS Forward | Market's forward-looking view of earnings |
| P/Book | Price / Book Value per Share | Asset-based — critical for capital-heavy banks |
| P/Revenue | Market Cap / TTM Revenue | Revenue quality and efficiency check |
| Net Margin | Net Income / Revenue | Explains why multiples differ across peers |
| ROE | Net Income / Book Equity | The single most important driver of P/Book premium |

### Step 4 — Peer Statistics

Calculated four summary statistics across the 8-peer group for each multiple:

- **Median** — primary benchmark (robust to outliers)
- **Mean** — secondary reference point
- **High** — upper bound of peer range
- **Low** — lower bound of peer range

Median used as primary because Citigroup's depressed multiples (P/Book 1.29x, 
ROE 7.7%) would otherwise drag the mean down unfairly — a classic comps 
methodology decision that analysts make on every deal.

### Step 5 — Implied Valuation of JPM

Applied peer 25th–75th percentile ranges to JPM's own financial metrics 
to derive implied price ranges per methodology:

| Method | Peer Range Applied | JPM Metric Used |
|--------|-------------------|-----------------|
| P/E Trailing | 25th–75th %ile of peer P/E TTM | JPM EPS TTM: $20.88 |
| P/E Forward | 25th–75th %ile of peer P/E Fwd | JPM EPS Forward: $23.57 |
| P/Book | 25th–75th %ile of peer P/Book | JPM Book Value/Share: $128.38 |
| P/Revenue | 25th–75th %ile of peer P/Revenue | JPM Revenue/Share: $64.77 |

Used interquartile range (25th/75th) rather than min/max — tighter and more 
realistic, excludes outlier peers at the extremes and reflects where the 
majority of the peer group actually trades.

### Step 6 — Visualizations

**Chart 1 — 4-Panel Multiples Comparison:**
One bar chart per multiple across all 9 companies. JPM highlighted in bright 
blue, peers in steel blue, peer median overlaid as a red dashed line. 
Immediately shows where JPM sits relative to each peer on each metric — 
above median on P/Book and P/Revenue, below median on trailing P/E.

**Chart 2 — Football Field:**
Horizontal bar chart showing implied price range per methodology (25th–75th 
percentile), with peer median marked by a white tick and current market price 
overlaid as a red dashed line. Three of four methodologies show ranges topped 
out below the current price — immediately communicating the premium valuation 
story.

---

## 🏆 Final Results

### Full Peer Multiples Table

| Company | P/E TTM | P/E Fwd | P/Book | P/Revenue | Net Margin | ROE |
|---------|---------|---------|--------|-----------|------------|-----|
| **JPMorgan (target)** | **16.0x** | **14.2x** | **2.60x** | **5.16x** | **33.1%** | **16.7%** |
| Goldman Sachs | 20.0x | 16.7x | 3.07x | 5.25x | 27.7% | 16.2% |
| Morgan Stanley | 20.5x | 17.8x | 3.42x | 4.87x | 23.9% | 16.8% |
| Bank of America | 14.2x | 11.4x | 1.50x | 3.75x | 27.6% | 11.0% |
| Citigroup | 18.0x | 11.5x | 1.29x | 3.14x | 18.7% | 7.7% |
| Wells Fargo | 13.0x | 10.7x | 1.58x | 3.17x | 25.5% | 12.7% |
| U.S. Bancorp | 12.6x | 10.6x | 1.60x | 3.51x | 27.9% | 12.7% |
| BNY Mellon | 17.0x | 14.2x | 2.39x | 4.54x | 27.6% | 14.5% |
| State Street | 17.6x | 12.6x | 2.00x | 3.34x | 19.6% | 11.7% |
| **Peer Median** | **17.3x** | **12.1x** | **1.80x** | **3.63x** | **26.5%** | **12.7%** |

### JPM vs Peer Median

| Metric | JPM | Peer Median | Premium/(Discount) | Interpretation |
|--------|-----|-------------|-------------------|----------------|
| P/E Trailing | 16.0x | 17.3x | -7.5% | Slight discount — earnings undervalued |
| P/E Forward | 14.2x | 12.1x | +17.4% | Premium — slower growth expected |
| P/Book | 2.60x | 1.80x | +44.4% | Large premium — justified by ROE |
| P/Revenue | 5.16x | 3.63x | +42.2% | Large premium — justified by margins |
| Net Margin | 33.1% | 26.5% | +660bps | Best in class |
| ROE | 16.7% | 12.7% | +400bps | Best in class |

### Implied Price Ranges (25th–75th Percentile of Peers)

| Method | Low | Median | High | Current | Verdict |
|--------|-----|--------|------|---------|---------|
| P/E Trailing | $291 | $362 | $386 | $334 | Inside range ✅ |
| P/E Forward | $264 | $284 | $350 | $334 | Above range ⚠️ |
| P/Book | $200 | $231 | $328 | $334 | Above range ⚠️ |
| P/Revenue | $214 | $235 | $299 | $334 | Above range ⚠️ |

### Summary

| | Value |
|-|-------|
| Current Price | $334.14 |
| Full Implied Range | $200 — $386 |
| Avg Peer Median Implied | ~$278/share |
| **Rating** | **HOLD / FAIRLY VALUED AT PREMIUM** |
| **Target** | **$334–$362** |

---

## 🔑 Key Insights

**The P/Book premium is earned, not excessive.**
JPM's 2.6x P/Book vs 1.8x peer median looks expensive in isolation. But 
P/Book and ROE are intrinsically linked — a bank that generates 16.7% ROE 
deserves a higher P/Book than one generating 12.7%. JPM's premium is almost 
exactly proportional to its ROE advantage over peers.

**The trailing P/E discount is the most interesting finding.**
At 16.0x trailing P/E vs 17.3x peer median, JPM is actually cheap on an 
earnings basis. This means the market is paying less per dollar of JPM's 
current earnings than it pays for most peers — despite JPM having the best 
margins and ROE in the group. This is the bull case in one number.

**Citigroup distorts the peer group.**
At 1.29x P/Book and 7.7% ROE, Citi is a clear outlier — a bank in the 
middle of a multi-year restructuring that hasn't yet normalized profitability. 
Using median instead of mean prevents Citi from dragging down the peer 
benchmarks unfairly. This is a standard comps judgment call.

**EV multiples are wrong for banks — and knowing why matters.**
EV/EBITDA is the default multiple for most industries. For banks, it breaks 
completely because deposits (a bank's primary funding source) get classified 
as debt in the EV formula. BNY Mellon showed a negative EV of -$73B in our 
data pull — not because BNY is distressed, but because its cash exceeded its 
non-deposit debt. Identifying and explaining this is as important as the 
valuation itself.

**JPM's size premium is real but hard to quantify.**
JPM is the largest US bank by assets and market cap — $895B market cap vs 
$322–$411B for the next largest peers. Scale advantages in technology, 
compliance infrastructure, and client relationships create a moat that peer 
multiples don't fully capture. The premium is justified; the question is 
whether 44% on P/Book is the right magnitude.

---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| Python 3.12 | Core modeling language |
| pandas | Multi-company data structuring and multiples calculation |
| numpy | Percentile calculations for implied ranges |
| matplotlib | 4-panel bar chart and football field visualization |
| yfinance | Live market data for all 9 companies |
| Google Colab | Development environment |

---

## 🚀 Reproducing the Results

Open the notebook in Google Colab:
`Comparable_Company_Analysis_(Comps)_JPMorgan_(JPM).ipynb`

Run all cells in order — Runtime → Run All.
All data is pulled live from Yahoo Finance. No downloads or API keys required.

Output files generated:
- `jpm_multiples_comparison.png` — 4-panel multiples bar chart
- `jpm_football_field.png` — Football field valuation chart
- `JPM_Comps_Summary.txt` — Full analyst summary

---

## 🎓 What I Learned

**Peer group selection is a judgment call, not a formula.**
Choosing between a pure-play IB peer (GS) and a custody bank peer (BK) 
changes your median multiples. There is no objectively correct peer group — 
the skill is in constructing one that's defensible and documenting your 
reasoning clearly.

**Median beats mean in comps — always.**
Citigroup's 1.29x P/Book dragged the peer mean down significantly. Using 
mean would have made JPM look less of a premium than it actually is vs 
a normalized peer group. Median is the standard for exactly this reason.

**A premium multiple needs a premium reason.**
JPM's 44% P/Book premium to peers initially looks alarming. Tracing it 
directly to a 400bps ROE advantage — and showing that relationship 
explicitly — is what turns a number into an argument. That's what analysts 
actually do.

**Data quality issues are part of the job.**
Three of nine companies had data quirks requiring judgment calls. In a 
real bank, analysts deal with this on every comps table — missing fields, 
negative EVs, outlier companies. Handling them cleanly and documenting why 
is a skill in itself.

---

*Built June 2026 | Data: Yahoo Finance | Peer Group: 8 Large US Banks | 
Methodology: P/E, P/Book, P/Revenue, ROE Analysis, Football Field Valuation*
