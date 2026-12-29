# Passive Income Investing ETF Summaries

This repository contains detailed summaries of high-yield and covered call ETFs, primarily for Canadian investors, covering funds from Hamilton, YieldMax, NEOS, Purpose, Brompton, Harvest, JPMorgan, and others.

The channel emphasizes total return (income + capital appreciation), NAV stability, distribution sustainability, leverage strategies (often 25%), and comparisons to pure index ETFs like the S&P 500 or TSX.

## 文件格式 / File Format

内容整理自 Passive Income Investing 频道的视频，部分来自赞助视频或发行人访谈。文件以中文为主，开头为基金标题和基本信息，包括类别行。

每个文件的结构如下：

1. **一句话概述**
2. **基金经理如何管理**：投资策略、期权、杠杆、选股与再平衡、派息政策等。
3. **优点**
4. **缺点 / 风险**
5. **视频内容总结**：市场表现、派息变化、基金比较、主持人和嘉宾的观点，以及历史变化。
6. **官网核实 / Official-site fact check**：官方数据、链接和日期。
7. **持仓 / Holdings（截至日期）**

文件末尾注明「信息整理，不是买卖建议」。

## Funds by Category

**How funds are ranked**: within each category, funds are ordered by cleaned case-insensitive mention counts across all 867 Passive Income Investing transcripts. Tickers are counted only where they refer to a real fund, based on fund-related context (such as ETF, issuer, distribution, yield, or nearby fund tickers). Ambiguous ticker mentions were checked for context; ordinary-word uses and known references to a different fund were removed. Most distinct tickers were already unambiguous. Weekly portfolio-update videos repeat holdings and therefore inflate these counts. JEPI/JEPQ and PAYU/PAYI each share a file and are listed separately by category. QQQY counts combine two different funds.

**Top-10 sampling check**: 20 random contexts per top-10 ticker, hit rate applied. For each of HYLD, HHIS, HDIV, QQCL, TSLY / YieldMax series, USCL, BIGY, QYLD, MSTE and QQQY, all 20 sampled contexts referred to the fund or its fund series (20/20). Specific exclusions previously identified across the full corpus for HDIV and BIGY (no fund context, or a different fund) are still applied. Ordinary words such as "his" and "hold" are not counted as tickers.

**Listing flags**: 🇨🇦 = listed in Canada; 🇺🇸 = listed in the U.S.; both flags indicate separate Canadian and U.S. funds or listings under the same ticker. The flag refers to the listing market, not the underlying investments.

**Classification criteria / 分类标准**: Funds are grouped into eight categories: Diversified (broad indexes and broad fund-of-funds), Diversified + leverage, Concentrated diversified (a narrow index or a portfolio concentrated in relatively few companies), Concentrated + leverage, Sector specific (a single sector, industry or asset theme), Sector + leverage, Multi-asset (meaningful allocation across different asset classes), and Fixed income (bonds, Treasuries and fixed-income-like investments). Multi-asset and Fixed income have no separate leveraged subcategories; if a fund in either category has fund-level borrowing leverage, its README entry (with source) and file category line state the leverage ratio. Cash or Treasury holdings used only as collateral for equity options do not make a fund fixed income or multi-asset. A fund is placed in a "+ leverage" category only when the issuer's official site or ETF Facts explicitly states fund-level leverage through borrowing or cash leverage; covered calls and other options alone do not count as leverage. Funds whose official documents do not state such leverage remain in the corresponding base category. Existing single-stock covered call funds remain in their separate section at the end. 八个分类为：分散型、分散型 + 杠杆、集中型分散、集中型分散 + 杠杆、行业型、行业型 + 杠杆、多资产、固定收益。多资产和固定收益不另设杠杆子类；这两个分类中有基金层面借款杠杆的基金，在 README 条目（附来源）和文件类别行注明杠杆比例。现金或国债仅作为股票期权保证金的基金，按其所承担的股票期权风险分类。只有发行商官网或 ETF Facts 明确说明基金层面使用借款或现金杠杆的基金，才归入“+ 杠杆”分类；仅使用备兑或其他期权不算杠杆。

## Diversified (分散型)

Broad index or many-company funds, including broad fund-of-funds.

1. **[JEPI](JEPI-JEPQ.md)** 🇺🇸 - JPMorgan Equity Premium Income ETF, S&P 500-style U.S. stocks with an income overlay — 杠杆未核实（美国上市，不再跟进） (452 mentions)
2. **[YMAX](YMAX.md)** 🇺🇸 - YieldMax Universe Fund of Option Income ETFs, U.S.-listed equal-weighted fund of funds — 杠杆未核实（美国上市，不再跟进） (312 mentions)
3. **[USCC](USCC.md)** 🇨🇦 - Global X S&P 500 Covered Call ETF, Canadian-listed unleveraged U.S. large-cap exposure with index calls (194 mentions)
4. **[ESPX](ESPX.md)** 🇨🇦 - Evolve S&P 500 Enhanced Yield Fund, Canadian-listed S&P 500 exposure with active covered calls on up to 33% and no leverage (164 mentions)
5. **[ZWC](ZWC.md)** 🇨🇦 - BMO Canadian High Dividend Covered Call ETF, diversified Canadian high-dividend companies across sectors with dynamic covered calls (158 mentions)
6. **[SPYI](SPYI.md)** 🇺🇸 - NEOS S&P 500 High Income ETF — 杠杆未核实（美国上市，不再跟进） (118 mentions)
7. **[CNCC](CNCC.md)** 🇨🇦 - Global X S&P/TSX 60 Covered Call ETF, Canadian large-cap index with dynamic covered calls and no leverage (borderline: 40.47% financial services) (84 mentions)
8. **[ZWG](ZWG.md)** 🇨🇦 - BMO Global High Dividend Covered Call ETF, global dividend stocks with a large U.S. weighting (83 mentions)
9. **[TSPY](TSPY.md)** 🇺🇸 - TappAlpha S&P 500 Covered Call ETF — 杠杆未核实（美国上市，不再跟进） (76 mentions)
10. **[ZWQT](ZWQT.md)** 🇨🇦 - BMO Global Enhanced Income Fund, all-in-one global fund of funds predominantly using BMO covered call ETFs (70 mentions)
11. **[HLIF](HLIF.md)** 🇨🇦 - Harvest Canadian Dividend Leaders Income ETF, 30 equally weighted large-cap Canadian dividend stocks with covered calls and no leverage (borderline: diversified across Canadian sectors, like ZWC) (48 mentions)
12. **[ZPAY](ZPAY.md)** 🇨🇦 - BMO Premium Yield ETF, U.S. large-cap stocks and cash with written put and call options, lower-volatility monthly income and no stated borrowing (48 mentions)
13. **[SMVP](SMVP.md)** 🇨🇦 - Hamilton Champions U.S. Dividend Index ETF, equal-weight portfolio of U.S. dividend growers, CAD-hedged, no covered calls or stated borrowing (46 mentions)
14. **[EQCC](EQCC.md)** 🇨🇦 - Global X All-Equity Asset Allocation Covered Call ETF, global index covered call fund of funds with monthly distributions and no leverage (42 mentions)
15. **[ZWH](ZWH.md)** 🇨🇦 - BMO US High Dividend Covered Call ETF, diversified U.S. dividend stocks with dynamic covered calls, not hedged to CAD (31 mentions)
16. **[ZWS](ZWS.md)** 🇨🇦 - BMO US High Dividend Covered Call Hedged to CAD ETF, U.S. dividend stocks across sectors through ZWH, hedged to CAD (29 mentions)
17. **[USSX](USSX.md)** 🇨🇦 - Global X S&P 500 Index ETF, Canadian-listed unleveraged S&P 500 index ETF, no covered calls (29 mentions)
18. **[ZPW](ZPW.md)** 🇨🇦 - BMO US Put Write ETF, U.S. large-cap stocks and cash with written put options, monthly income and no stated borrowing (28 mentions)
19. **[ZWE](ZWE.md)** 🇨🇦 - BMO Europe High Dividend Covered Call Hedged to CAD ETF, European dividend stocks with covered calls, hedged to CAD (27 mentions)
20. **[HRIF](HRIF.md)** 🇨🇦 - Harvest Diversified Equity Income ETF, unleveraged all-in-one of Harvest equity covered call ETFs (22 mentions)
21. **[IMAX](IMAX.md)** 🇨🇦 - Hamilton International Equity YIELD MAXIMIZER ETF, developed-market equities outside North America through EFA and IEFA with covered calls, no leverage (20 mentions)
22. **[RSCC](RSCC.md)** 🇨🇦 - Global X Russell 2000 Covered Call ETF, U.S. small-cap Russell 2000 exposure with dynamic covered calls, no stated leverage (20 mentions)
23. **[PDIV](PDIV.md)** 🇨🇦 - Purpose Enhanced Dividend Fund, Canadian and U.S. dividend stocks with covered calls and cash-backed puts, no leverage (20 mentions)
24. **[CMAX](CMAX.md)** 🇨🇦 - Hamilton Canadian Equity YIELD MAXIMIZER ETF, fund of Hamilton sector covered call ETFs predominantly focused on Canada, no leverage (19 mentions)
25. **[HVOI](HVOI.md)** 🇨🇦 - Harvest Low Volatility Canadian Equity Income ETF, about 40 Canadian low-volatility stocks with active covered calls (16 mentions)
26. **[CNDX](CNDX.md)** 🇨🇦 - Global X S&P/TSX 60 Index ETF, unleveraged Canadian large-cap index fund with quarterly distributions (15 mentions)
27. **[EQLI](EQLI.md)** 🇨🇦 - Invesco S&P 500 Equal Weight Income Advantage ETF, managed by CI, equal-weight S&P 500 with options-based monthly income (15 mentions)

## Diversified + leverage (分散型 + 杠杆)

Diversified funds whose official site or ETF Facts states fund-level borrowing leverage.

1. **[HDIV](HDIV.md)** 🇨🇦 - Hamilton Enhanced Canadian Covered Call ETF — leverage ~25%, [Hamilton HDIV fund page](https://hamiltonetfs.com/etf/hdiv/) (1,446 mentions)
2. **[USCL](USCL.md)** 🇨🇦 - Global X Enhanced S&P 500 Covered Call ETF — leverage ~25% (125% exposure), [Global X USCL fund page](https://www.globalx.ca/product/uscl) (711 mentions)
3. **[HDIF](HDIF.md)** 🇨🇦 - Harvest Diversified Monthly Income ETF, all-in-one of Harvest covered call ETFs, 25% leverage — leverage ~25% (1.25x), [Harvest HDIF fund page](https://harvestportfolios.com/etf/hdif/) (417 mentions)
4. **[SDAY](SDAY.md)** 🇨🇦 - Hamilton Enhanced U.S. Equity DayMAX ETF, SMVP U.S. dividend growers plus leveraged S&P 500 exposure with daily call options and semi-monthly distributions (borderline: diversified across sectors, but a selected group of dividend growers) — leverage 25%, [Hamilton SDAY fund page](https://hamiltonetfs.com/etf/sday/) (227 mentions)
5. **[EQCL](EQCL.md)** 🇨🇦 - Global X Enhanced All-Equity Asset Allocation Covered Call ETF, global index covered call fund of funds with 25% leverage — leverage ~25% (125% exposure), [Global X EQCL fund page](https://www.globalx.ca/product/eqcl) (220 mentions)
6. **[CNCL](CNCL.md)** 🇨🇦 - Global X Enhanced S&P/TSX 60 Covered Call ETF, Canadian large-cap index with covered calls and about 25% leverage (borderline: 40.4% financial services) — leverage ~25% (125% exposure), [Global X CNCL fund page](https://www.globalx.ca/product/cncl) (92 mentions)
7. **[RSCL](RSCL.md)** 🇨🇦 - Global X Enhanced Russell 2000 Covered Call ETF, U.S. small-cap Russell 2000 covered call exposure — leverage ~25% (125% exposure), [Global X RSCL fund page](https://www.globalx.ca/product/rscl) (19 mentions)

## Concentrated diversified (集中型分散)

Several stocks, concentrated in a few mega-caps, a narrow index such as the Nasdaq-100, or a portfolio of roughly 10–25 stocks.

1. **[QYLD](QYLD.md)** 🇺🇸 - Global X Nasdaq 100 Covered Call ETF, U.S.-listed — 杠杆未核实（美国上市，不再跟进） (628 mentions)
2. **[QDTE](QDTE.md)** 🇺🇸 - Roundhill Innovation-100 0DTE Covered Call Strategy ETF, U.S.-listed Nasdaq-100 daily covered calls with weekly distributions — 杠杆未核实（美国上市，不再跟进） (331 mentions)
3. **[JEPQ](JEPI-JEPQ.md)** 🇺🇸 - JPMorgan Nasdaq Equity Premium Income ETF, Nasdaq-100-focused income strategy — 杠杆未核实（美国上市，不再跟进） (310 mentions)
4. **[QQQI](QQQI.md)** 🇺🇸 - NEOS Nasdaq-100 covered call ETF, U.S.-listed, rules-based monthly index calls — 杠杆未核实（美国上市，不再跟进） (244 mentions)
5. **[QQCC](QQCC.md)** 🇨🇦 - Global X Nasdaq-100 Covered Call ETF, Canadian-listed unleveraged Nasdaq-100 exposure with partial index calls (232 mentions)
6. **[SMAX](SMAX.md)** 🇨🇦 - Hamilton U.S. Equity Yield Maximizer ETF, 25 equal-weighted large-cap U.S. stocks with partial at-the-money covered calls and no leverage (102 mentions)
7. **[QQCI](QQCI.md)** 🇨🇦 - Invesco NASDAQ 100 Income Advantage ETF, now managed by CI; Nasdaq-100 income strategy with no stated borrowing leverage (55 mentions)
8. **[HBF](HBF.md)** 🇨🇦 - Harvest US Equity Leaders Income ETF, equal-weighted portfolio of 20 large U.S. companies with active covered calls (40 mentions)
9. **[CMVP](CMVP.md)** 🇨🇦 - Hamilton Champions Canadian Dividend Index ETF, 25 equally weighted Canadian dividend growers, without covered calls or stated borrowing (borderline: multi-sector, but 25 holdings) (31 mentions)

Also see **[QQQY (Defiance)](QQQY.md)** 🇺🇸 (Defiance), listed under Sector specific together with Evolve QQQY because both funds share the ticker. Defiance QQQY (U.S.) sells daily put options on the Nasdaq-100. — 杠杆未核实（美国上市，不再跟进）

## Concentrated + leverage (集中型分散 + 杠杆)

Concentrated diversified funds whose official site or ETF Facts states fund-level borrowing leverage.

1. **[HYLD](HYLD.md)** 🇨🇦 - Hamilton Enhanced U.S. Covered Call ETF, fund of Hamilton ETFs concentrated in SMAX/QMAX (US large-cap and tech), with about 25% leverage — leverage ~25%, [Hamilton HYLD fund page](https://hamiltonetfs.com/etf/hyld/) (1,879 mentions)
2. **[HHIS](HHIS.md)** 🇨🇦 - Harvest Diversified High Income Shares ETF — leverage ~25% through underlying ETFs, [Harvest HHIS fund page](https://harvestportfolios.com/high-income-shares/hhis/) (1,609 mentions)
3. **[QQCL](QQCL.md)** 🇨🇦 - Global X Enhanced Nasdaq-100 Covered Call ETF — leverage ~25% (125% exposure), [Global X QQCL fund page](https://www.globalx.ca/product/qqcl) (766 mentions)
4. **[BIGY](BIGY.md)** 🇨🇦 - Evolve Ultra Yield U.S. covered call ETF, 33% leverage — leverage up to 33%, [Evolve BIGY fund page](https://evolveetfs.com/product/bigy/) (643 mentions)
5. **[HHIC](HHIC.md)** 🇨🇦 - Harvest Canadian High Income Shares ETF, concentrated Canadian stocks with covered calls and 25% leverage — leverage ~25%, [Harvest HHIC fund page](https://harvestportfolios.com/high-income-shares/hhic/) (240 mentions)
6. **[CDAY](CDAY.md)** 🇨🇦 - Hamilton Enhanced Canadian Equity DayMAX ETF, CMVP Canadian dividend stocks plus leveraged S&P 500 exposure with daily call options and semi-monthly distributions (borderline: multi-sector, but 25 underlying Canadian companies) — leverage 25%, [Hamilton CDAY fund page](https://hamiltonetfs.com/etf/cday/) (239 mentions)
7. **[ECHI](ECHI.md)** 🇨🇦 - Ninepoint Enhanced Canadian HighShares ETF, yield-weighted portfolio of Canadian single-stock covered call ETFs with up to 25% leverage — leverage up to 25%, [Ninepoint ECHI fund page](https://www.ninepoint.com/funds/ninepoint-enhanced-canadian-highshares-etf/) (206 mentions)
8. **[QDAY](QDAY.md)** 🇨🇦 - Hamilton Enhanced Technology DayMAX ETF, U.S. big-tech stocks plus leveraged Nasdaq-100 exposure with daily call options and semi-monthly distributions (borderline: technology focused) — leverage 25%, [Hamilton QDAY fund page](https://hamiltonetfs.com/etf/qday/) (90 mentions)
9. **[USHI](USHI.md)** 🇨🇦 - Ninepoint Enhanced U.S. Equity HighShares ETF, about 25 large-cap U.S. stocks with covered calls, more S&P 500-like than Nasdaq-like — leverage up to 33%, [Ninepoint USHI fund page](https://www.ninepoint.com/funds/ninepoint-enhanced-us-equity-highshares-etf/) (64 mentions)
10. **[PAYU](PAYU-PAYI.md)** 🇨🇦 - Brompton U.S. Equity HighPay ETF, leveraged active covered call fund paying twice monthly — leverage ~25% of NAV, [Brompton PAYU fund page](https://www.bromptongroup.com/product/brompton-u-s-equity-highpay-etf/) (57 mentions)
11. **[YMAG](YMAG.md)** 🇨🇦 - Purpose Tech Innovators Yield Shares ETF, Canadian-listed technology and innovation basket with covered calls (separate from the U.S. YieldMax fund with the same ticker) — leverage up to 25%, [Purpose YMAG fund page](https://www.purposeinvest.com/funds/tech-innovators-yield-shares-purpose-etf) (52 mentions)
12. **[PAYG](PAYG.md)** 🇨🇦 - Brompton Global Equity HighPay ETF, about 20 leading global companies with covered calls and semi-monthly distributions (borderline: global and multi-sector, but concentrated in about 20 stocks) — leverage ~25% of NAV, [Brompton PAYG fund page](https://www.bromptongroup.com/product/brompton-global-equity-highpay-etf/) (50 mentions)
13. **[HPYE](HPYE.md)** 🇨🇦 - Harvest Premium Yield Enhanced ETF, 20 large-cap U.S. blue chips with calls and puts and twice-monthly distributions — 「适度杠杆，部分来自期权，具体比例官网未列出」, [Harvest HPYE fund page](https://harvestportfolios.com/etf/hpye/) (13 mentions)

## Sector specific (行业型)

Funds focused on a single sector, industry, or asset theme.

1. **[QQQY](QQQY.md)** 🇨🇦🇺🇸 - 🇨🇦 Evolve NASDAQ Technology Enhanced Yield Index Fund (Canada); 🇺🇸 Defiance NASDAQ 100 Enhanced Option Income ETF (U.S.) — 杠杆未核实（美国上市，不再跟进）. Mentions combine both funds (519 mentions)
2. **[HHL](HHL.md)** 🇨🇦 - Harvest Healthcare Leaders Income ETF, 20 large healthcare companies with partial covered calls (251 mentions)
3. **[HMAX](HMAX.md)** 🇨🇦 - Hamilton Canadian Financials Yield Maximizer ETF, at-the-money covered calls with no leverage (237 mentions)
4. **[QMAX](QMAX.md)** 🇨🇦 - Hamilton Technology Yield Maximizer ETF, equal-weighted U.S. technology stocks with partial at-the-money covered calls (169 mentions)
5. **[ENCC](ENCC.md)** 🇨🇦 - Global X Canadian Oil and Gas Equity Covered Call ETF, equal-weighted large Canadian oil and gas producers and pipelines with dynamic covered calls and no leverage (167 mentions)
6. **[HTA](HTA.md)** 🇨🇦 - Harvest Tech Leaders Income ETF, 20 equal-weighted large technology companies with active covered calls and no leverage (160 mentions)
7. **[TXF](TXF.md)** 🇨🇦 - CI Tech Giants Covered Call ETF, equal-weighted large North American technology companies with covered calls and no leverage (157 mentions)
8. **[GLCC](GLCC.md)** 🇨🇦 - Global X Gold Producer Equity Covered Call ETF, large North American-listed gold producers with dynamic covered calls and no leverage (148 mentions)
9. **[ZWU](ZWU.md)** 🇨🇦 - BMO Covered Call Utilities ETF, North American utilities, telecom and pipeline companies with dynamic covered calls (146 mentions)
10. **[NXF](NXF.md)** 🇨🇦 - CI Energy Giants Covered Call ETF, equal-weighted large global oil and gas producers with covered calls (144 mentions)
11. **[ZWB](ZWB.md)** 🇨🇦 - BMO Covered Call Canadian Banks ETF, six major Canadian banks with partial out-of-the-money covered calls and no leverage (144 mentions)
12. **[KLIP](KLIP.md)** 🇺🇸 - KraneShares China Internet and Covered Call Strategy ETF, U.S.-listed full at-the-money covered calls on KWEB — 杠杆未核实（美国上市，不再跟进） (135 mentions)
13. **[UMAX](UMAX.md)** 🇨🇦 - Hamilton Utilities Yield Maximizer ETF, Canadian utilities with 50% at-the-money covered calls and no leverage (135 mentions)
14. **[CGXF](CGXF.md)** 🇨🇦 - CI Gold+ Giants Covered Call ETF, equal-weighted large gold and precious-metals companies with covered calls (124 mentions)
15. **[HUTL](HUTL.md)** 🇨🇦 - Harvest Utilities Leaders Income ETF, 30 equal-weighted global utilities, telecom and pipeline companies with covered calls (105 mentions)
16. **[BTCI](BTCI.md)** 🇺🇸 - NEOS Bitcoin High Income ETF — 杠杆未核实（美国上市，不再跟进） (84 mentions)
17. **[ZWK](ZWK.md)** 🇨🇦 - BMO Covered Call US Banks ETF, covered calls on a portfolio of U.S. banks (82 mentions)
18. **[EMAX](EMAX.md)** 🇨🇦 - Hamilton Energy Yield Maximizer ETF, covered calls mainly on U.S. oil and gas producers, without leverage (77 mentions)
19. **[MREL](MREL.md)** 🇨🇦 - Middlefield Real Estate Dividend ETF, actively managed real estate companies without covered calls (74 mentions)
20. **[AMAX](AMAX.md)** 🇨🇦 - Hamilton Gold Producer Yield Maximizer ETF, covered calls on large gold producers and royalty companies, without leverage (66 mentions)
21. **[HGY](HGY.md)** 🇨🇦 - Global X Gold Yield ETF, physical gold exposure hedged to Canadian dollars with covered calls (66 mentions)
22. **[QMVP](QMVP.md)** 🇨🇦 - Hamilton Champions U.S. Technology Index ETF, profitable U.S. technology companies with modified market-cap weighting, no covered calls and no stated borrowing (60 mentions)
23. **[ZWT](ZWT.md)** 🇨🇦 - BMO Covered Call Technology ETF, North American technology stocks with dynamic covered calls and no stated borrowing leverage (52 mentions)
24. **[BCCC](BCCC.md)** 🇨🇦 - Global X Bitcoin Covered Call ETF, Bitcoin exposure through iShares Bitcoin Trust with covered calls, semi-monthly distributions and no stated borrowing leverage (51 mentions)
25. **[FMAX](FMAX.md)** 🇨🇦 - Hamilton U.S. Financials Yield Maximizer ETF, equal-weighted U.S. banks, insurers, asset managers and payment companies with covered calls and no leverage (41 mentions)
26. **[LMAX](LMAX.md)** 🇨🇦 - Hamilton Healthcare Yield Maximizer ETF, equal-weighted large healthcare companies with covered calls and no leverage (41 mentions)
27. **[BKCC](BKCC.md)** 🇨🇦 - Global X Equal Weight Canadian Bank Covered Call ETF, six major Canadian banks with covered calls and no stated borrowing leverage (unleveraged counterpart of BKCL) (38 mentions)
28. **[HPF](HPF.md)** 🇨🇦 - Harvest Energy Leaders Income ETF, 20 large global energy companies with covered calls and no stated borrowing leverage (37 mentions)
29. **[RMAX](RMAX.md)** 🇨🇦 - Hamilton REITs YIELD MAXIMIZER ETF, unleveraged Canadian and U.S. REITs with active covered calls (35 mentions)
30. **[HMMJ](HMMJ.md)** 🇨🇦 - Global X Marijuana Life Sciences Index ETF, North American cannabis industry index with no stated borrowing leverage (29 mentions)
31. **[HUBL](HUBL.md)** 🇨🇦 - Harvest US Bank Leaders Income ETF, about 16 large U.S. banks and financial companies with active covered calls, no leverage (29 mentions)
32. **[CMCC](CMCC.md)** 🇨🇦 - Global X All-In-One Commodity Producers Equity Covered Call ETF, unleveraged basket of energy, metals and uranium producers; unleveraged counterpart of CMCL (25 mentions)
33. **[HGR](HGR.md)** 🇨🇦 - Harvest REIT Leaders Income ETF, global REITs mainly outside Canada with active covered calls and monthly distributions (20 mentions)
34. **[ZWGD](ZWGD.md)** 🇨🇦 - BMO Covered Call Spread Gold Bullion ETF, physical gold through ZGLD with a call spread strategy (13 mentions)
35. **[TRVI](TRVI.md)** 🇨🇦 - Harvest Travel & Leisure Income ETF, mainly U.S. travel and leisure companies with covered calls, no leverage (10 mentions)

## Sector + leverage (行业型 + 杠杆)

Sector-specific funds whose official site or ETF Facts states fund-level borrowing leverage.

1. **[ENCL](ENCL.md)** 🇨🇦 - Global X Enhanced Canadian Oil And Gas Equity Covered Call ETF, Canadian energy producers and pipelines with 25% leverage — leverage ~25% (125% exposure), [Global X ENCL fund page](https://www.globalx.ca/product/encl) (236 mentions)
2. **[HBTE](HBTE.md)** 🇨🇦 - Harvest Bitcoin Leaders Enhanced Income ETF, Bitcoin-ecosystem companies and IBIT with covered calls and 25% leverage — leverage ~25%, [Harvest HBTE fund page](https://harvestportfolios.com/etf/hbte/) (189 mentions)
3. **[BTCY](BTCY.md)** 🇨🇦 - Purpose Bitcoin Yield ETF, Bitcoin exposure through Purpose Bitcoin ETFs with covered calls and up to 25% leverage — leverage up to 25%; ETF Facts permit up to 33%, [Purpose BTCY fund page](https://www.purposeinvest.com/funds/purpose-bitcoin-yield-etf) (187 mentions)
4. **[HFIN](HFIN.md)** 🇨🇦 - Hamilton Enhanced Canadian Financials ETF, equal-weight 12 largest Canadian financial companies (banks, insurers, asset managers) with 25% leverage and no covered calls — leverage 25%, [Hamilton HFIN fund page](https://hamiltonetfs.com/etf/hfin/) (167 mentions)
5. **[CMCL](CMCL.md)** 🇨🇦 - Global X Enhanced All-In-One Commodity Producers Equity Covered Call ETF, commodity-producer covered call ETFs across oil and gas, gold, copper, silver, lithium, natural gas and uranium with about 25% leverage (borderline: multi-commodity theme) — leverage ~25% (125% exposure), [Global X CMCL fund page](https://www.globalx.ca/product/cmcl) (129 mentions)
6. **[HBIX](HBIX.md)** 🇨🇦 - Harvest Bitcoin Enhanced Income ETF, holds IBIT and writes covered calls on it — leverage 约 25%, [Harvest HBIX fund page](https://harvestportfolios.com/etf/hbix/) (123 mentions)
7. **[BKCL](BKCL.md)** 🇨🇦 - Global X Enhanced Equal Weight Canadian Banks Covered Call ETF, six major Canadian banks with covered calls and approximately 25% leverage — leverage ~25% (125% exposure), [Global X BKCL fund page](https://www.globalx.ca/product/bkcl) (114 mentions)
8. **[ETHY](ETHY.md)** 🇨🇦 - Purpose Ether Yield ETF, Ether exposure through Purpose Ether ETFs with covered calls and leverage up to 25% — leverage up to 25%; ETF Facts permit up to 33%, [Purpose ETHY fund page](https://www.purposeinvest.com/funds/purpose-ether-yield-etf) (99 mentions)
9. **[GLCL](GLCL.md)** 🇨🇦 - Global X Enhanced Gold Producer Equity Covered Call ETF, leveraged gold producer covered calls through GLCC — leverage ~25% (125% exposure), [Global X GLCL fund page](https://www.globalx.ca/product/glcl) (96 mentions)
10. **[HCAL](HCAL.md)** 🇨🇦 - Hamilton Enhanced Canadian Bank ETF, equal-weight six largest Canadian banks with 25% leverage and no covered calls — leverage 25%, [Hamilton HCAL fund page](https://hamiltonetfs.com/etf/hcal/) (96 mentions)
11. **[HUTS](HUTS.md)** 🇨🇦 - Hamilton Enhanced Utilities ETF, Canadian utility, telecom and pipeline companies with 25% leverage and no covered calls — leverage 25%, [Hamilton HUTS fund page](https://hamiltonetfs.com/etf/huts/) (89 mentions)
12. **[CBNK](CBNK.md)** 🇨🇦 - Mulvihill Canadian Bank Enhanced Yield ETF, Big Six Canadian banks with about 25% leverage and option writing mainly on the leveraged portion — leverage 25%, up to 25% per investor presentation, [Mulvihill CBNK fact sheet](https://www.mulvihill.com/fact_sheets/Fact_Sheet_CBNK.pdf) (84 mentions)
13. **[UTES](UTES.md)** 🇨🇦 - Evolve Canadian Utilities Enhanced Yield Index Fund, ten Canadian utilities, telecom and pipeline companies with covered calls — leverage up to 25%, [Evolve UTES fund page](https://evolveetfs.com/product/utes/) (74 mentions)
14. **[HTAE](HTAE.md)** 🇨🇦 - Harvest Tech Leaders Enhanced Income ETF, leveraged exposure to Harvest's technology covered call fund — leverage 约 25%, [Harvest HTAE fund page](https://harvestportfolios.com/etf/htae/) (66 mentions)
15. **[BDAY](BDAY.md)** 🇨🇦 - Hamilton Enhanced Bitcoin DayMAX ETF, Bitcoin through IBIT plus leveraged Nasdaq-100 exposure with daily call options and semi-monthly distributions — leverage 25%, [Hamilton BDAY fund page](https://hamiltonetfs.com/etf/bday/) (66 mentions)
16. **[HUTE](HUTE.md)** 🇨🇦 - Harvest Utilities Leaders Enhanced Income ETF, leveraged global utilities covered call fund holding HUTL — leverage 约 25%, [Harvest HUTE fund page](https://harvestportfolios.com/etf/hute/) (60 mentions)
17. **[BCCL](BCCL.md)** 🇨🇦 - Global X Enhanced Bitcoin Covered Call ETF, leveraged Bitcoin exposure through BCCC with semi-monthly distributions — leverage 约 25% (1.25x), [Global X BCCL fund page](https://www.globalx.ca/product/bccl) (55 mentions)
18. **[HHLE](HHLE.md)** 🇨🇦 - Harvest Healthcare Leaders Enhanced Income ETF, leveraged exposure to Harvest Healthcare Leaders Income ETF (HHL) — leverage ~25% through cash borrowing, [Harvest HHLE ETF Facts](https://harvestportfolios.com/wp-content/uploads/fund_facts/HHLE_Fund_Facts_EN.pdf) (29 mentions)
19. **[PAYI](PAYU-PAYI.md)** 🇨🇦 - Brompton Utilities and Infrastructure HighPay ETF, leveraged active covered call fund paying twice monthly — leverage ~25% of NAV, [Brompton PAYI fund page](https://www.bromptongroup.com/product/brompton-utilities-infrastructure-highpay-etf/) (23 mentions)
20. **[HPYB](HPYB.md)** 🇨🇦 - Harvest Premium Yield Canadian Bank ETF, Big Six Canadian banks with calls and puts and twice-monthly distributions — 「适度杠杆，部分来自期权，具体比例官网未列出」, [Harvest HPYB fund page](https://harvestportfolios.com/etf/hpyb/) (14 mentions)
21. **[HPYG](HPYG.md)** 🇨🇦 - Harvest Premium Yield Gold ETF, gold miners and a smaller physical gold allocation with calls and puts — 「适度杠杆，部分来自期权，具体比例官网未列出」, [Harvest HPYG fund page](https://harvestportfolios.com/etf/hpyg/) (8 mentions)

## Multi-asset (多资产)

Funds that allocate meaningfully across different asset classes, such as equities and fixed income. No separate leveraged subcategory; fund-level borrowing leverage is noted in each entry.

1. **[BMAX](BMAX.md)** 🇨🇦 - Brompton Enhanced Multi-Asset Income ETF, about 70% covered call equity ETFs and 30% fixed income, 33% leverage — leverage target 33% of NAV, [Brompton BMAX fund page](https://www.bromptongroup.com/product/brompton-enhanced-multi-asset-income-etf/) (353 mentions)
2. **[HBIE](HBIE.md)** 🇨🇦 - Harvest Balanced Income & Growth Enhanced ETF, leveraged balanced all-in-one of Harvest equity income and fixed income ETFs (about 60/40) — leverage 约 25%, [Harvest HBIE fund page](https://harvestportfolios.com/etf/hbie/) (64 mentions)
3. **[GRCC](GRCC.md)** 🇨🇦 - Global X Growth Asset Allocation Covered Call ETF, unleveraged global portfolio of about 80% equities and 20% fixed income with covered calls (12 mentions)

## Fixed income (固定收益)

Bond, Treasury and fixed-income-like funds, including funds holding preferred shares of split-share corporations. No separate leveraged subcategory; fund-level borrowing leverage is noted in each entry.

1. **[SPLT](SPLT.md)** 🇨🇦 - Brompton Split Corp. Preferred Share ETF, actively managed ETF holding preferred shares of split-share corporations across providers, similar to fixed income, lower-risk monthly income（持有拆分股份公司优先股，类似固定收益） — leverage permitted up to 15% of NAV (ETF Facts of March 27, 2025: no current intention to use leverage), [Brompton SPLT fund page](https://www.bromptongroup.com/product/brompton-split-corp-preferred-share-etf/) (168 mentions)
2. **[HPYT](HPYT.md)** 🇨🇦 - Harvest Premium Yield Treasury ETF, portfolio of longer-dated U.S. Treasury bond ETFs with covered calls on up to 100% and no leverage — 「美国国债备兑，非股票」 (82 mentions)
3. **[HBND](HBND.md)** 🇨🇦 - Hamilton U.S. Bond YIELD MAXIMIZER ETF, long-term U.S. Treasury ETFs with covered calls, CAD-hedged and no leverage (65 mentions)
4. **[HPYM](HPYM.md)** 🇨🇦 - Harvest Premium Yield 7-10 Year Treasury ETF, intermediate 7-10 year U.S. Treasury bond ETFs with covered calls and no leverage — 「美国国债备兑，非股票」 (49 mentions)
5. **[SPAY](SPAY.md)** 🇨🇦 - Global X Short-Term U.S. Treasury Premium Yield ETF, short-term U.S. Treasuries with dynamic call and put options and monthly distributions — 「美国国债期权收入，非股票」 (42 mentions)
6. **[MPAY](MPAY.md)** 🇨🇦 - Global X Mid-Term U.S. Treasury Premium Yield ETF, mid-term U.S. Treasuries with a dynamic option program and monthly distributions (36 mentions)
7. **[LPAY](LPAY.md)** 🇨🇦 - Global X Long-Term U.S. Treasury Premium Yield ETF, mainly long-term U.S. Treasuries with a dynamic option program and monthly distributions (18 mentions)
8. **[HBIL](HBIL.md)** 🇨🇦 - Hamilton U.S. T-Bill YIELD MAXIMIZER ETF, unleveraged mix of mainly short-term U.S. Treasuries and TLT with covered calls (14 mentions)

Additional funds: diversified income ETFs will be added to the appropriate category as more transcripts are processed.

## 单股备兑（不再新增）/ Single-stock covered call (no new additions)

Existing summaries retained for reference; no new single-stock option-income ETFs will be added.

1. **[TSLY / YieldMax series](TSLY.md)** 🇺🇸 - YieldMax Option Income ETFs (single-stock and others) — 杠杆未核实（美国上市，不再跟进） (751 mentions)
2. **[MSTE](MSTE.md)** 🇨🇦 - Harvest Strategy Enhanced High Income Shares ETF, leveraged single-stock covered calls on MSTR (624 mentions)
3. **[MSTY](MSTY.md)** 🇺🇸🇨🇦 - YieldMax MSTR covered call ETF, U.S.-listed unleveraged single-stock income on Strategy (Harvest has a separate Canadian ETF with the same ticker) — 🇺🇸 YieldMax MSTY — 杠杆未核实（美国上市，不再跟进）; 🇨🇦 separate Harvest MSTY (318 mentions)
4. **[YTSL](YTSL.md)** 🇨🇦 - Purpose Tesla Yield Shares (89 mentions)

## Key Themes Across Transcripts

- **NAV Erosion Concerns**: High yields can come from return of capital or capped upside; 25% leverage is used to offset the yield-return trade-off and aim for index-like total returns.
- **Canadian Tax Efficiency**: Many CAD-listed funds are preferred for TFSA/RRSP; U.S.-listed ones have withholding tax implications.
- **Distribution Increases**: Frequent positive updates on dividend raises for Hamilton funds (HYLD, HDIV, etc.).
- **Portfolio Role**: Core income generators for passive income, complementary to growth holdings, with monthly or weekly payouts.
- **Risks**: Concentration in tech/single stocks for some, leverage amplifies downside, options strategies underperform in strong bull markets.

**Disclaimer**: These summaries are educational compilations from videos on the Passive Income Investing channel. Not financial advice. Always verify with official fund documents, prospectus, and consult a qualified advisor. Data is as discussed in the videos (circa 2021-2025).

> 信息整理，不是买卖建议

## Full List of Individual Summaries

- [HYLD.md](HYLD.md)
- [HHIS.md](HHIS.md)
- [HFIN.md](HFIN.md)
- [HDIV.md](HDIV.md)
- [QQCL.md](QQCL.md)
- [USCL.md](USCL.md)
- [BIGY.md](BIGY.md)
- [QYLD.md](QYLD.md)
- [QQQY.md](QQQY.md)
- [JEPI-JEPQ.md](JEPI-JEPQ.md)
- [HDIF.md](HDIF.md)
- [BMAX.md](BMAX.md)
- [QDTE.md](QDTE.md)
- [YMAX.md](YMAX.md)
- [HHL.md](HHL.md)
- [QQQI.md](QQQI.md)
- [HHIC.md](HHIC.md)
- [HMAX.md](HMAX.md)
- [ENCL.md](ENCL.md)
- [ENCC.md](ENCC.md)
- [QQCC.md](QQCC.md)
- [EQCL.md](EQCL.md)
- [ECHI.md](ECHI.md)
- [USCC.md](USCC.md)
- [HBTE.md](HBTE.md)
- [BTCY.md](BTCY.md)
- [QMAX.md](QMAX.md)
- [SPLT.md](SPLT.md)
- [KLIP.md](KLIP.md)
- [UMAX.md](UMAX.md)
- [SPYI.md](SPYI.md)
- [SMAX.md](SMAX.md)
- [BTCI.md](BTCI.md)
- [TSPY.md](TSPY.md)
- [PAYU-PAYI.md](PAYU-PAYI.md)
- [ESPX.md](ESPX.md)
- [HTA.md](HTA.md)
- [ZWC.md](ZWC.md)
- [TXF.md](TXF.md)
- [GLCC.md](GLCC.md)
- [ZWU.md](ZWU.md)
- [NXF.md](NXF.md)
- [ZWB.md](ZWB.md)
- [CMCL.md](CMCL.md)
- [CGXF.md](CGXF.md)
- [BKCL.md](BKCL.md)
- [HUTL.md](HUTL.md)
- [HPYT.md](HPYT.md)
- [ETHY.md](ETHY.md)
- [GLCL.md](GLCL.md)
- [HCAL.md](HCAL.md)
- [HUTS.md](HUTS.md)
- [CBNK.md](CBNK.md)
- [CNCC.md](CNCC.md)
- [CNCL.md](CNCL.md)
- [QDAY.md](QDAY.md)
- [ZWG.md](ZWG.md)
- [ZWK.md](ZWK.md)
- [EMAX.md](EMAX.md)
- [MREL.md](MREL.md)
- [UTES.md](UTES.md)
- [YMAG.md](YMAG.md)
- [ZWQT.md](ZWQT.md)
- [AMAX.md](AMAX.md)
- [HGY.md](HGY.md)
- [HTAE.md](HTAE.md)
- [HBIE.md](HBIE.md)
- [USHI.md](USHI.md)
- [HBIX.md](HBIX.md)
- [HUTE.md](HUTE.md)
- [BCCL.md](BCCL.md)
- [QQCI.md](QQCI.md)
- [ZWT.md](ZWT.md)
- [BCCC.md](BCCC.md)
- [PAYG.md](PAYG.md)
- [HPYM.md](HPYM.md)
- [HLIF.md](HLIF.md)
- [SMVP.md](SMVP.md)
- [EQCC.md](EQCC.md)
- [SPAY.md](SPAY.md)
- [FMAX.md](FMAX.md)
- [LMAX.md](LMAX.md)
- [HBF.md](HBF.md)
- [BKCC.md](BKCC.md)
- [MPAY.md](MPAY.md)
- [RMAX.md](RMAX.md)
- [CMVP.md](CMVP.md)
- [ZWH.md](ZWH.md)
- [HMMJ.md](HMMJ.md)
- [ZWS.md](ZWS.md)
- [USSX.md](USSX.md)
- [HUBL.md](HUBL.md)
- [HHLE.md](HHLE.md)
- [ZPW.md](ZPW.md)
- [HPF.md](HPF.md)
- [CDAY.md](CDAY.md)
- [QMVP.md](QMVP.md)
- [SDAY.md](SDAY.md)
- [BDAY.md](BDAY.md)
- [HBND.md](HBND.md)
- [ZPAY.md](ZPAY.md)
- [ZWE.md](ZWE.md)
- [CMCC.md](CMCC.md)
- [HRIF.md](HRIF.md)
- [IMAX.md](IMAX.md)
- [RSCC.md](RSCC.md)
- [PDIV.md](PDIV.md)
- [HGR.md](HGR.md)
- [CMAX.md](CMAX.md)
- [RSCL.md](RSCL.md)
- [LPAY.md](LPAY.md)
- [HVOI.md](HVOI.md)
- [CNDX.md](CNDX.md)
- [EQLI.md](EQLI.md)
- [HPYB.md](HPYB.md)
- [HBIL.md](HBIL.md)
- [HPYE.md](HPYE.md)
- [ZWGD.md](ZWGD.md)
- [GRCC.md](GRCC.md)
- [TRVI.md](TRVI.md)
- [HPYG.md](HPYG.md)
- [TSLY.md](TSLY.md)
- [MSTE.md](MSTE.md)
- [MSTY.md](MSTY.md)
- [YTSL.md](YTSL.md)

More summaries can be added as additional transcripts are processed.
