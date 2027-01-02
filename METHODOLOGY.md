# METHODOLOGY - 整理方法

[返回 README](README.md)

## 计数方法 / Counting

**How funds are ranked**: within each category, funds are ordered by cleaned case-insensitive mention counts across all 867 Passive Income Investing transcripts. Tickers are counted only where they refer to a real fund, based on fund-related context (such as ETF, issuer, distribution, yield, or nearby fund tickers). Ambiguous ticker mentions were checked for context; ordinary-word uses and known references to a different fund were removed. Most distinct tickers were already unambiguous. Weekly portfolio-update videos repeat holdings and therefore inflate these counts. JEPI/JEPQ and PAYU/PAYI each share a file and are listed separately by category. QQQY counts combine two different funds.

## 抽样检查 / Sampling

**Top-10 sampling check**: 20 random contexts per top-10 ticker, hit rate applied. For each of HYLD, HHIS, HDIV, QQCL, TSLY / YieldMax series, USCL, BIGY, QYLD, MSTE and QQQY, all 20 sampled contexts referred to the fund or its fund series (20/20). Specific exclusions previously identified across the full corpus for HDIV and BIGY (no fund context, or a different fund) are still applied. Ordinary words such as "his" and "hold" are not counted as tickers.

## 分类标准与杠杆判定 / Classification and leverage

**Classification criteria / 分类标准**: Funds are grouped into eight categories: Diversified (broad indexes and broad fund-of-funds), Diversified + leverage, Concentrated diversified (a narrow index or a portfolio concentrated in relatively few companies), Concentrated + leverage, Sector specific (a single sector, industry or asset theme), Sector + leverage, Multi-asset (meaningful allocation across different asset classes), and Fixed income (bonds, Treasuries and fixed-income-like investments). Multi-asset and Fixed income have no separate leveraged subcategories; if a fund in either category has fund-level borrowing leverage, its README entry (with source) and file category line state the leverage ratio. Cash or Treasury holdings used only as collateral for equity options do not make a fund fixed income or multi-asset. A fund is placed in a "+ leverage" category only when the issuer's official site or ETF Facts explicitly states fund-level leverage through borrowing or cash leverage; covered calls and other options alone do not count as leverage. Funds whose official documents do not state such leverage remain in the corresponding base category. Existing single-stock covered call funds remain in their separate section at the end. 八个分类为：分散型、分散型 + 杠杆、集中型分散、集中型分散 + 杠杆、行业型、行业型 + 杠杆、多资产、固定收益。多资产和固定收益不另设杠杆子类；这两个分类中有基金层面借款杠杆的基金，在 README 条目（附来源）和文件类别行注明杠杆比例。现金或国债仅作为股票期权保证金的基金，按其所承担的股票期权风险分类。只有发行商官网或 ETF Facts 明确说明基金层面使用借款或现金杠杆的基金，才归入“+ 杠杆”分类；仅使用备兑或其他期权不算杠杆。

### 原分类说明 / Category descriptions

**Diversified (分散型)**: Broad index or many-company funds, including broad fund-of-funds.

- CNCC: (borderline: 40.47% financial services)
- HLIF: (borderline: diversified across Canadian sectors, like ZWC)
**Diversified + leverage (分散型 + 杠杆)**: Diversified funds whose official site or ETF Facts states fund-level borrowing leverage.

- SDAY: (borderline: diversified across sectors, but a selected group of dividend growers)
- CNCL: (borderline: 40.4% financial services)
**Concentrated diversified (集中型分散)**: Several stocks, concentrated in a few mega-caps, a narrow index such as the Nasdaq-100, or a portfolio of roughly 10–25 stocks.

- CMVP: (borderline: multi-sector, but 25 holdings)
**Concentrated diversified (集中型分散)**: Also see **[QQQY (Defiance)](QQQY.md)** 🇺🇸 (Defiance), listed under Sector specific together with Evolve QQQY because both funds share the ticker. Defiance QQQY (U.S.) sells daily put options on the Nasdaq-100. — 杠杆未核实（美国上市，不再跟进）

**Concentrated + leverage (集中型分散 + 杠杆)**: Concentrated diversified funds whose official site or ETF Facts states fund-level borrowing leverage.

- CDAY: (borderline: multi-sector, but 25 underlying Canadian companies)
- QDAY: (borderline: technology focused)
- PAYG: (borderline: global and multi-sector, but concentrated in about 20 stocks)
**Sector specific (行业型)**: Funds focused on a single sector, industry, or asset theme.

**Sector + leverage (行业型 + 杠杆)**: Sector-specific funds whose official site or ETF Facts states fund-level borrowing leverage.

- CMCL: (borderline: multi-commodity theme)
**Multi-asset (多资产)**: Funds that allocate meaningfully across different asset classes, such as equities and fixed income. No separate leveraged subcategory; fund-level borrowing leverage is noted in each entry.

**Fixed income (固定收益)**: Bond, Treasury and fixed-income-like funds, including funds holding preferred shares of split-share corporations. No separate leveraged subcategory; fund-level borrowing leverage is noted in each entry.

**Fixed income (固定收益)**: Additional funds: diversified income ETFs will be added to the appropriate category as more transcripts are processed.

**单股备兑（不再新增）/ Single-stock covered call (no new additions)**: Existing summaries retained for reference; no new single-stock option-income ETFs will be added.


## 原杠杆条目及来源 / Leverage entries and sources

Harvest Premium Yield 系列的 HPYB、HPYE 和 HPYG 按审核决定保留或归入杠杆类别，并注明「适度杠杆，部分来自期权，具体比例官网未列出」。

- HDIV：~25% — [Hamilton HDIV fund page](https://hamiltonetfs.com/etf/hdiv/)
- USCL：~25% (125% exposure) — [Global X USCL fund page](https://www.globalx.ca/product/uscl)
- HDIF：~25% (1.25x) — [Harvest HDIF fund page](https://harvestportfolios.com/etf/hdif/)
- SDAY：25% — [Hamilton SDAY fund page](https://hamiltonetfs.com/etf/sday/)
- EQCL：~25% (125% exposure) — [Global X EQCL fund page](https://www.globalx.ca/product/eqcl)
- CNCL：~25% (125% exposure) — [Global X CNCL fund page](https://www.globalx.ca/product/cncl)
- RSCL：~25% (125% exposure) — [Global X RSCL fund page](https://www.globalx.ca/product/rscl)
- HYLD：~25% — [Hamilton HYLD fund page](https://hamiltonetfs.com/etf/hyld/)
- HHIS：~25% through underlying ETFs — [Harvest HHIS fund page](https://harvestportfolios.com/high-income-shares/hhis/)
- QQCL：~25% (125% exposure) — [Global X QQCL fund page](https://www.globalx.ca/product/qqcl)
- BIGY：up to 33% — [Evolve BIGY fund page](https://evolveetfs.com/product/bigy/)
- HHIC：~25% — [Harvest HHIC fund page](https://harvestportfolios.com/high-income-shares/hhic/)
- CDAY：25% — [Hamilton CDAY fund page](https://hamiltonetfs.com/etf/cday/)
- ECHI：up to 25% — [Ninepoint ECHI fund page](https://www.ninepoint.com/funds/ninepoint-enhanced-canadian-highshares-etf/)
- QDAY：25% — [Hamilton QDAY fund page](https://hamiltonetfs.com/etf/qday/)
- USHI：up to 33% — [Ninepoint USHI fund page](https://www.ninepoint.com/funds/ninepoint-enhanced-us-equity-highshares-etf/)
- PAYU：~25% of NAV — [Brompton PAYU fund page](https://www.bromptongroup.com/product/brompton-u-s-equity-highpay-etf/)
- YMAG：up to 25% — [Purpose YMAG fund page](https://www.purposeinvest.com/funds/tech-innovators-yield-shares-purpose-etf)
- PAYG：~25% of NAV — [Brompton PAYG fund page](https://www.bromptongroup.com/product/brompton-global-equity-highpay-etf/)
- CANY：up to 33% — [Evolve CANY fund page](https://evolveetfs.com/product/cany/)
- INTY：up to 33% — [Evolve INTY fund page](https://evolveetfs.com/product/inty/)
- EASY：up to 33% in aggregate, through underlying UltraYield ETFs — [Evolve EASY fund page](https://evolveetfs.com/product/easy/)
- HONE：~25% through underlying ETFs; ETF Facts: aggregate leverage generally not above approximately 33% of NAV — [Harvest HONE fund page](https://harvestportfolios.com/high-income-shares/hone/)
- EGHI：up to 33% of NAV through cash borrowing — [Ninepoint EGHI fund page](https://www.ninepoint.com/funds/ninepoint-global-all-in-one-highshares-etf/)
- PAYT：~25% of NAV — [Brompton PAYT fund page](https://www.bromptongroup.com/product/brompton-technology-highpay-etf/)
- PAYB：~25% of NAV — [Brompton PAYB fund page](https://www.bromptongroup.com/product/brompton-financials-highpay-etf/)
- BANK：up to 25% (1.25x) — [Evolve BANK fund page](https://evolveetfs.com/product/bank/)
- SIXY：up to 33% (1.33x NAV) — [Evolve SIXY fund page](https://evolveetfs.com/product/sixy/)
- OILY：up to 25% (up to 1.25x) — [Evolve OILY fund page](https://evolveetfs.com/product/oily/)
- TECY：up to 33% (up to 1.33x) — [Evolve TECY fund page](https://evolveetfs.com/product/tecy/)
- SVCL：约 25% (leverage ratio approximately 125%, cash borrowing) — [Global X SVCL fund page](https://www.globalx.ca/product/svcl)
- RNCL：约 25% (leverage ratio approximately 125%, cash borrowing; page introduction says “light leverage of 125%”) — [Global X RNCL fund page](https://www.globalx.ca/product/rncl)
- EBHI：up to 33% of NAV through cash borrowing — [Ninepoint EBHI fund page](https://www.ninepoint.com/funds/ninepoint-enhanced-us-banks-highshares-etf/)
- EPHI：up to 33% of NAV through cash borrowing — [Ninepoint EPHI fund page](https://www.ninepoint.com/funds/ninepoint-enhanced-global-commodity-producers-highshares-etf/)
- EQHI：up to 33% of NAV through cash borrowing — [Ninepoint EQHI fund page](https://www.ninepoint.com/funds/ninepoint-enhanced-global-technology-highshares-etf/)
- EUHI：up to 33% of NAV through cash borrowing — [Ninepoint EUHI fund page](https://www.ninepoint.com/funds/ninepoint-enhanced-canadian-utilities-highshares-etf/)
- EDHI：up to 33% of NAV through cash borrowing — [Ninepoint EDHI fund page](https://www.ninepoint.com/funds/ninepoint-enhanced-aerospace-and-defense-highshares-etf/)
- NRGI：约 17% actual bank borrowing per the 2026-09-30 quarterly disclosure (bank indebtedness (17.3)% of NAV); the combined 300% of NAV limit is a permitted cap, not the leverage the fund actually uses — [Ninepoint NRGI quarterly portfolio disclosure](https://www.ninepoint.com/media/vbzltyut/qpd-q3-ninepoint-energy-income-fund.pdf)
- EMCL：约 25% (leverage ratio approximately 125%, cash borrowing) — [Global X EMCL fund page](https://www.globalx.ca/product/emcl)
- EACL：约 25% (leverage ratio approximately 125%, cash borrowing) — [Global X EACL fund page](https://www.globalx.ca/product/eacl)
- HPYE：（「适度杠杆，部分来自期权，具体比例官网未列出」） — [Harvest HPYE fund page](https://harvestportfolios.com/etf/hpye/)
- ENCL：~25% (125% exposure) — [Global X ENCL fund page](https://www.globalx.ca/product/encl)
- HBTE：~25% — [Harvest HBTE fund page](https://harvestportfolios.com/etf/hbte/)
- BTCY：up to 25%; ETF Facts permit up to 33% — [Purpose BTCY fund page](https://www.purposeinvest.com/funds/purpose-bitcoin-yield-etf)
- HFIN：25% — [Hamilton HFIN fund page](https://hamiltonetfs.com/etf/hfin/)
- CMCL：~25% (125% exposure) — [Global X CMCL fund page](https://www.globalx.ca/product/cmcl)
- HBIX：约 25% — [Harvest HBIX fund page](https://harvestportfolios.com/etf/hbix/)
- BKCL：~25% (125% exposure) — [Global X BKCL fund page](https://www.globalx.ca/product/bkcl)
- ETHY：up to 25%; ETF Facts permit up to 33% — [Purpose ETHY fund page](https://www.purposeinvest.com/funds/purpose-ether-yield-etf)
- GLCL：~25% (125% exposure) — [Global X GLCL fund page](https://www.globalx.ca/product/glcl)
- HCAL：25% — [Hamilton HCAL fund page](https://hamiltonetfs.com/etf/hcal/)
- HUTS：25% — [Hamilton HUTS fund page](https://hamiltonetfs.com/etf/huts/)
- CBNK：25%, up to 25% per investor presentation — [Mulvihill CBNK fact sheet](https://www.mulvihill.com/fact_sheets/Fact_Sheet_CBNK.pdf)
- UTES：up to 25% — [Evolve UTES fund page](https://evolveetfs.com/product/utes/)
- HTAE：约 25% — [Harvest HTAE fund page](https://harvestportfolios.com/etf/htae/)
- BDAY：25% — [Hamilton BDAY fund page](https://hamiltonetfs.com/etf/bday/)
- HUTE：约 25% — [Harvest HUTE fund page](https://harvestportfolios.com/etf/hute/)
- BCCL：约 25% (1.25x) — [Global X BCCL fund page](https://www.globalx.ca/product/bccl)
- HHLE：~25% through cash borrowing — [Harvest HHLE ETF Facts](https://harvestportfolios.com/wp-content/uploads/fund_facts/HHLE_Fund_Facts_EN.pdf)
- PAYI：~25% of NAV — [Brompton PAYI fund page](https://www.bromptongroup.com/product/brompton-utilities-infrastructure-highpay-etf/)
- HPYB：（「适度杠杆，部分来自期权，具体比例官网未列出」） — [Harvest HPYB fund page](https://harvestportfolios.com/etf/hpyb/)
- HPYG：（「适度杠杆，部分来自期权，具体比例官网未列出」） — [Harvest HPYG fund page](https://harvestportfolios.com/etf/hpyg/)
- BMAX：target 33% of NAV — [Brompton BMAX fund page](https://www.bromptongroup.com/product/brompton-enhanced-multi-asset-income-etf/)
- HBIE：约 25% — [Harvest HBIE fund page](https://harvestportfolios.com/etf/hbie/)
- SPLT：permitted up to 15% of NAV (ETF Facts of March 27, 2025: no current intention to use leverage) — [Brompton SPLT fund page](https://www.bromptongroup.com/product/brompton-split-corp-preferred-share-etf/)
- SPFD：strategic leverage up to 50% — [Mulvihill SPFD fact sheet](https://www.mulvihill.com/fact_sheets/Fact_Sheet_SPFD.pdf)
