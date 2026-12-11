# Instruments for fund size from institutional flows

11 December 2026. For Danny, from Gene; written up with Claude. On Section 4.2.2 and Table 4 of the coauthor
note of 10 December 2026. Nothing here has been run: it is algebra on that note's definitions plus two proposed
constructions.

1. Recommended instrument for ETFs (pension managers' net new money).
2. Instrument for mutual funds following Parker, Schoar and Sun (2023), built from the CRSP mutual fund database.
3. Why the current instrument is exposed to the Wardlaw (2020) critique.

References: Parker, Schoar and Sun (2023, *Journal of Finance*), "Retail financial innovation and stock market
dynamics: the case of target date funds"; Wardlaw (2020, *Journal of Finance*), "Measuring mutual fund flow
pressure as shock to stock returns"; Borusyak, Hull and Jaravel (2022, *Review of Economic Studies*).

**Timing used throughout.** The outcome (fund cost and fund size) is measured in quarter $q$. Trades are measured
in the purchase quarter $u=q-1$. A variable with subscript $t$ is measured at the *end* of quarter $t$, so
"start of quarter $u$" means subscript $u-1$.

---

## 1. Recommended instrument for ETFs

### 1.1 Notation

| Symbol | Meaning |
|---|---|
| $e$ | The ETF whose instrument is being built |
| $b(e)$ | The exact benchmark that ETF $e$ tracks |
| $L(e)$ | The leave-out set: every fund on benchmark $b(e)$, including $e$ itself |
| $m$ | A pension manager (one filer of quarterly holdings) |
| $k$ | A security in the manager's reported portfolio (a stock or another ETF) |
| $P_{k,t}$ | Price of security $k$ at the end of quarter $t$ |
| $r_{k,t}$ | Total return of security $k$ during quarter $t$ |
| $N_{mk,t}$ | Number of shares of $k$ held by manager $m$ at the end of quarter $t$; zero if not reported |
| $F_{k,t}$ | CRSP cumulative share adjustment factor of $k$ (for splits). Not a flow |
| $N^{adj}_{mk,u-1}$ | Start-of-quarter shares restated on the end-of-quarter share basis |
| $\Delta N_{mk,u}$ | Split-adjusted change in shares during quarter $u$; negative for a sale |
| $M^{0}_{me,u-1}$ | Value of manager $m$'s start-of-quarter portfolio outside $L(e)$ |
| $n_{me,u}$ | The shift: manager $m$'s net new money in quarter $u$ outside $L(e)$, as a fraction of $M^0_{me,u-1}$ |
| $r^{p}_{me,u}$ | Return in quarter $u$ on that start-of-quarter portfolio. The superscript $p$ is a label ("portfolio") |
| $\tilde n_{me,u}$ | The shift after residualization (the idiosyncratic part) |
| $SO_{e,t}$ | Shares outstanding of ETF $e$ at the end of quarter $t$ |
| $s_{me,u-1}$ | The exposure: fraction of ETF $e$'s shares held by manager $m$ at the start of quarter $u$ |
| $E_{e,u-1}$ | Total fraction of ETF $e$ held by pension managers |
| $Z_{e,q}$, $Z^{(H)}_{e,q}$ | The instrument for quarter $q$, and its sum over the last $H$ quarters |
| $A_{e,q}$, $x_{e,q}$ | Assets of fund $e$ and $x_{e,q}=\log A_{e,q}$ |
| $c_{e,q}$ | Inferred marginal cost (the outcome) |
| $r_{e,t}$ | The fund's own benchmark return in quarter $t$ |

### 1.2 The shift: net new money at start-of-quarter prices

$$
N^{adj}_{mk,u-1}=N_{mk,u-1}\frac{F_{k,u-1}}{F_{k,u}},\qquad
\Delta N_{mk,u}=N_{mk,u}-N^{adj}_{mk,u-1},\qquad
M^{0}_{me,u-1}=\sum_{k\notin L(e)}P_{k,u-1}\,N^{adj}_{mk,u-1},
$$

$$
n_{me,u}=\frac{\sum_{k\notin L(e)}P_{k,u-1}\,\Delta N_{mk,u}}{M^{0}_{me,u-1}} .
$$

- **Net, not gross.** Sales count as negative, so pure turnover nets to zero.
- **Start-of-quarter prices in both numerator and denominator.** No price from inside the quarter enters.
- **Why $e$ is left out.** The manager's own trade in $e$ responds to $e$'s fee and demand shocks, which also move
  $e$'s size and cost. The shift should measure the manager's new money from what it did elsewhere.
- **Why the whole benchmark is left out.** With sales counted, a switch from $e$ to a rival on the same benchmark
  would otherwise appear as new money in $e$'s instrument.
- **Sample rules.** The manager must file in both $u-1$ and $u$. A manager's first filing is missing, not a
  purchase. Winsorize $n_{me,u}$ at the 1st and 99th percentiles within each quarter.

**Example.** A manager starts the quarter with 100 shares of A at \$50 and 200 shares of B at \$25 (\$10,000). It
buys 20 shares of A and sells 10 of B. Then $n=(20\times50-10\times25)/10{,}000=7.5\%$.

### 1.3 Recommended residualization

Portfolio return on start-of-quarter holdings:

$$
r^{p}_{me,u}=\frac{\sum_{k\notin L(e)}P_{k,u-1}\,N^{adj}_{mk,u-1}\,r_{k,u}}{M^{0}_{me,u-1}} .
$$

Each quarter $u$, estimate across managers (one observation per manager, using the manager's whole reported
portfolio):

$$
n_{m,u}=a_u+b_u\,r^{p}_{m,u}+d_u\,\log M_{m,u-1}+\text{error},
$$

then apply the estimated coefficients to each manager–ETF pair:

$$
\tilde n_{me,u}=n_{me,u}-\hat a_u-\hat b_u\,r^{p}_{me,u}-\hat d_u\,\log M^{0}_{me,u-1}.
$$

- $\hat a_u$ removes what is common to all managers in the quarter.
- $\hat b_u$ removes the part of trading that follows the manager's own returns (return-chasing, rebalancing).
- $\hat d_u$ removes systematic differences between large and small managers.
- **Not used: the lagged equity share.** Quarterly filings cover mainly listed stocks and ETFs, so that share is
  close to one for most managers.

### 1.4 The exposure: ownership fraction in shares

$$
s_{me,u-1}=\frac{N_{me,u-1}}{SO_{e,u-1}},\qquad E_{e,u-1}=\sum_m s_{me,u-1}\le 1 .
$$

Both are share counts at the start of the quarter; no price enters. The exposures do not sum to one, so an ETF
that pensions barely hold gets a small shock.

### 1.5 The instrument

$$
Z_{e,q}=\sum_m s_{me,u-1}\,\tilde n_{me,u},\qquad
Z^{(H)}_{e,q}=\sum_{h=0}^{H-1}Z_{e,q-h},\qquad H=4\ \text{(main)},\ 8\ \text{(robustness)}.
$$

**What it measures.** $Z_{e,q}$ is the predicted growth in ETF $e$'s *total* shares outstanding that comes from its
pension holders, if each scaled its position in $e$ by its own percentage flow. Equivalently, it is (fraction of
$e$ held by pensions) × (holding-weighted average flow of those managers). If pensions hold 10% of an ETF and
their weighted average flow is +5%, then $Z=0.5\%$. The actual change in pension holdings of $e$ is never used.

### 1.6 Estimating equations

For ETF $e$ in asset class $a(e)$:

$$
x_{e,q}=\pi\,Z^{(H)}_{e,q}+\sum_{h=0}^{H}\rho_h\,r_{e,q-h}+\delta_q\,E_{e,u-1}+\theta'W_{e,q}+\lambda_e+\lambda_{a(e),q}+v_{e,q},
$$

$$
c_{e,q}=\gamma\,x_{e,q}+\sum_{h=0}^{H}\tilde\rho_h\,r_{e,q-h}+\tilde\delta_q\,E_{e,u-1}+\tilde\theta'W_{e,q}+\lambda_e+\lambda_{a(e),q}+\omega_{e,q}.
$$

| Term | Role |
|---|---|
| $\gamma$ | The cost–size slope of interest |
| $r_{e,q-h}$ | The fund's own returns, so that size is identified from flows and not from valuation |
| $\delta_q E_{e,u-1}$ | Total pension ownership interacted with quarter. Required because exposures do not sum to one |
| $W_{e,q}$ | Log age and tracking error, as in the current Table 4 |
| $\lambda_e$, $\lambda_{a(e),q}$ | Fund effects; asset-class-by-quarter effects |

Also report the first stage with log shares outstanding in place of $x_{e,q}$.

**Inference.** Standard errors that allow for common shocks at the manager level (the shock-level regression of
Borusyak, Hull and Jaravel), shown next to quarter-clustered ones. Report the effective number of managers and
the weight of the five largest.

**Checks.** $Z^{(H)}_{e,q}$ should not be predicted by the fund's own past returns, and should not predict the
fund's size or fee before quarter $u$.

### 1.7 Scope: which funds this instrument covers

- **ETFs.** Yes.
- **Mutual-fund share classes of the same portfolio as an ETF** (for example, Vanguard, where the ETF is a share
  class of the mutual fund). Yes, if the size variable is the portfolio's total assets: pension money into the ETF
  class raises the assets of the whole portfolio.
- **Other mutual funds on the same benchmark.** No. Leaving out the benchmark makes the *shift* clean for any fund
  on it, but the *exposure* is the fraction of that particular fund the managers hold, and filings do not show
  mutual-fund holdings. Borrowing a different sponsor's ETF exposure turns the instrument into a rival's demand
  shock: it can move the fund's fee directly through competition, and the fund's assets move with it mainly
  through the common benchmark return. For these funds use section 2.

---

## 2. Instrument for mutual funds: target-date fund flows (Parker, Schoar and Sun)

Target-date funds hold other mutual funds, and those holdings are observed. Money flowing into a target-date fund
is allocated to its underlying funds in proportion to existing weights. That allocation is a demand shifter for
each underlying fund.

### 2.1 Notation

| Symbol | Meaning |
|---|---|
| $k$ | A target-date fund (TDF). (In section 1, $k$ was a security; here it follows the paper) |
| $j$ | An underlying mutual fund held by target-date funds |
| $v(k)$, $\phi(k)$ | The target-year vintage of TDF $k$ (2030, 2035, …) and its fund family |
| $TNA_{k,t}$, $TNA_{j,t}$ | Total net assets at the end of quarter $t$ |
| $r_{k,t}$, $r_{j,t}$ | Net return during quarter $t$ |
| $MV_{jk,t}$ | Market value of TDF $k$'s holding of fund $j$ at the end of quarter $t$ |
| $w_{jk,u-1}$ | Weight of fund $j$ in TDF $k$'s portfolio at the start of quarter $u$ |
| $\text{Flow}_{k,u}$, $f_{k,u}$ | TDF $k$'s dollar net inflow in quarter $u$, and the same as a rate |
| $\text{Frac}_{jk,u-1}$ | Fraction of fund $j$ owned by TDF $k$ at the start of quarter $u$ |
| $S^*$ | A TDF's target equity share |
| $R^E$, $R^B$ | Equity and bond asset-class returns |

### 2.2 The paper's decomposition of a target-date fund's trades

The paper measures a fund's total trade in a holding as the change in value beyond what returns explain:

$$
\text{TotalTrade}_{jk,u}=MV_{jk,u}-MV_{jk,u-1}\,(1+r_{j,u}),
$$

and splits it in two (their Table II, per dollar of the TDF's start-of-quarter assets):

| Component | Equity funds | Bond funds | Driven by |
|---|---|---|---|
| Flow-driven purchases | $f\,S^*$ | $f\,(1-S^*)$ | Investors' net inflow into the TDF |
| Rebalancing purchases | $-S^*(1-S^*)(R^E-R^B)$ | $+S^*(1-S^*)(R^E-R^B)$ | Asset-class returns |

The paper studies the rebalancing part. **For an instrument for fund size we want the flow-driven part only**,
because rebalancing is a function of returns.

### 2.3 The instrument

Net inflow of TDF $k$, and its rate:

$$
\text{Flow}_{k,u}=TNA_{k,u}-TNA_{k,u-1}(1+r_{k,u}),\qquad f_{k,u}=\frac{\text{Flow}_{k,u}}{TNA_{k,u-1}} .
$$

Flow-driven purchase of fund $j$ by TDF $k$ (inflow allocated pro rata to start-of-quarter weights, as in the
paper):

$$
\text{FlowDriven}_{jk,u}=w_{jk,u-1}\,\text{Flow}_{k,u},\qquad w_{jk,u-1}=\frac{MV_{jk,u-1}}{TNA_{k,u-1}} .
$$

Divide by fund $j$'s own size and sum over the target-date funds that hold it:

$$
\frac{\text{FlowDriven}_{jk,u}}{TNA_{j,u-1}}=\underbrace{\frac{MV_{jk,u-1}}{TNA_{j,u-1}}}_{\text{Frac}_{jk,u-1}}\times f_{k,u}
\qquad\Longrightarrow\qquad
Z^{TDF}_{j,q}=\sum_k \text{Frac}_{jk,u-1}\times \tilde f_{k,u} .
$$

$Z^{TDF}_{j,q}$ is the predicted growth in fund $j$'s assets from target-date inflows. It has the same form as the
ETF instrument: an ownership fraction times a flow rate.

**Recommended residualization of the flow rate.** Use the inflow rate of the same vintage at *other* families:

$$
\tilde f_{k,u}=\frac{\sum_{k':\,v(k')=v(k),\ \phi(k')\neq\phi(k)}\text{Flow}_{k',u}}{\sum_{k':\,v(k')=v(k),\ \phi(k')\neq\phi(k)}TNA_{k',u-1}} .
$$

This keeps the part of the inflow that moves with payroll contributions and the age cohort, and drops anything
specific to TDF $k$ or its family (performance, fees, marketing). The raw rate $f_{k,u}$ is the robustness version.

**Regressions.** As in section 1.6, with $Z^{TDF}$ in place of $Z$, total target-date ownership
$\sum_k\text{Frac}_{jk,u-1}$ interacted with quarter, and sponsor-by-quarter effects added, because target-date
funds mostly hold their own family's funds.

**The Wardlaw problem does not arise here.** Exposures are start-of-quarter ownership fractions and the shift is a
flow rate net of returns. Nothing is scaled by a price or volume from the outcome period.

### 2.4 Building it from the CRSP mutual fund database on WRDS

Parker, Schoar and Sun use only the CRSP Survivor-Bias-Free US Mutual Fund Database. Table names below are from
memory; check them against the WRDS data dictionary.

| Step | What to do | CRSP mutual fund table |
|---|---|---|
| 1 | Identify target-date funds: names containing a target year from 2000 to 2065 at five-year intervals | `fund_names` / `fund_hdr` |
| 2 | Map each fund to its portfolio identifier | `portnomap` |
| 3 | Pull quarterly holdings of those portfolios: CUSIP, shares, market value | `holdings` |
| 4 | Match each holding's CUSIP to an underlying share class, which gives its CRSP fund number | `fund_hdr` (CUSIP) |
| 5 | Pull assets and returns of the target-date funds and the underlying funds | `monthly_tna_ret_nav` |
| 6 | Compute $\text{Flow}_{k,u}$, $\text{Frac}_{jk,u-1}$, $\tilde f_{k,u}$ and $Z^{TDF}_{j,q}$ | |

- **Link to our sample.** The sample's fund identifier is the CRSP share-class number, so step 4 links directly.
- **Filters from the paper.** Drop a holding larger than the underlying class's assets; drop TDF-quarters where
  holdings sum to more than 110% or less than 90% of assets; drop quarters where the TDF grows more than 50%
  (mergers); drop TDFs under \$10 million.

**Limits.**
- Collective investment trusts are not in CRSP, and a large and growing share of target-date assets sits in them.
- Holdings quality before about 2010 is uneven. Our sample starts in 2010.
- Coverage will be concentrated in a few sponsors, and some underlying holdings are internal "series" funds that
  may not be in the estimation sample.

**First check before building anything.** Count how many of the 469 passive mutual-fund classes in the sample ever
appear in a target-date fund's holdings, and what share of their assets that is. If it is a handful of classes,
this instrument is too narrow to carry the mutual-fund side.

---

## 3. Why the current instrument is exposed to the Wardlaw critique

### 3.1 Wardlaw's critique

The flow-pressure measure of Edmans, Goldstein and Jiang (2012) for stock $i$ in quarter $t$ (formula from memory)
is

$$
\text{MFFlow}_{i,t}=\sum_j \frac{\text{Outflow}_{j,t}}{TA_{j,t-1}}\cdot\frac{\text{Shares}_{ij,t-1}\,P_{i,t-1}}{\text{VOL}_{i,t}},
\qquad \text{VOL}_{i,t}=\bar P_{i,t}\times\text{ShareVol}_{i,t},
$$

with $j$ a mutual fund, $TA$ its assets, and $\text{VOL}_{i,t}$ the stock's dollar trading volume in the same
quarter. Separating quantities from prices:

$$
\text{MFFlow}_{i,t}=\underbrace{\sum_j \frac{\text{Outflow}_{j,t}}{TA_{j,t-1}}\cdot\frac{\text{Shares}_{ij,t-1}}{\text{ShareVol}_{i,t}}}_{\text{quantities}}
\times\underbrace{\frac{P_{i,t-1}}{\bar P_{i,t}}}_{\approx\,1/(1+r_{i,t})}.
$$

The measure is mechanically a function of the stock's own return in quarter $t$, which is the outcome it is meant
to shock. The fix is to build it from quantities only.

**The rule:** a measure built from quantities times prices must use prices dated before the window of the variable
it is meant to move.

### 3.2 The current instrument

For pension manager $m$ and ETF $e$ (equations 4.11–4.12 of the 10 December note; notation as in section 1.1, plus):

| Symbol | Meaning |
|---|---|
| $D_{me,u}$ | Everything manager $m$ reports except ETF $e$ |
| $[\,\cdot\,]_+$ | The positive part: increases only, decreases set to zero |
| $G_{me,u}$ | Dollar value of the manager's gross purchases in quarter $u$, at end-of-quarter prices |
| $M_{m,t}$ | Manager $m$'s total reported assets at the end of quarter $t$ |
| $g_{me,q}$ | The purchase rate in the note |
| $H_{me,u-1}$, $\omega_{me}$ | Manager $m$'s dollar position in $e$, and its share of all pension-held dollars of $e$ |

$$
G_{me,u}=\sum_{k\in D_{me,u}}P_{k,u}\,[\Delta N_{mk,u}]_+ ,\qquad
g_{me,q}=\frac{G_{me,u}}{M_{m,u-4}},\qquad
Z^{cur}_{e,q}=\sum_m\omega_{me}\,g_{me,q},\quad \omega_{me}=\frac{H_{me,u-1}}{\sum_{m'}H_{m'e,u-1}} .
$$

Three features matter: purchases are valued at the **end-of-quarter** price $P_{k,u}$; the denominator is assets
**four quarters earlier** ($M_{m,u-4}$, the note's $M_{m,q-5}$); and only **increases** are counted.

### 3.3 Decomposition: where returns enter

Write $P_{k,u}=P_{k,u-1}(1+r_{k,u})$ and define

- the quantity purchase rate: $\;b_{me,u}=\dfrac{\sum_{k}P_{k,u-1}[\Delta N_{mk,u}]_+}{M_{m,u-1}}$;
- the purchase-weighted return: $\;1+r^{buy}_{me,u}=\dfrac{\sum_k P_{k,u-1}[\Delta N_{mk,u}]_+(1+r_{k,u})}{\sum_k P_{k,u-1}[\Delta N_{mk,u}]_+}$;
- asset growth: $\;\dfrac{M_{m,u-1}}{M_{m,u-4}}=\prod_{t=u-3}^{u-1}\bigl(1+r^{p}_{m,t}+\nu_{m,t}\bigr)$, where
  $r^{p}_{m,t}$ is the return on start-of-quarter holdings and $\nu_{m,t}$ the net trading rate in quarter $t$.

Then, exactly,

$$
g_{me,q}=b_{me,u}\times\bigl(1+r^{buy}_{me,u}\bigr)\times\prod_{t=u-3}^{u-1}\bigl(1+r^{p}_{m,t}+\nu_{m,t}\bigr),
$$

$$
\log g_{me,q}\approx\underbrace{\log b_{me,u}}_{\text{quantity decision}}
+\underbrace{r^{buy}_{me,u}}_{\text{same-quarter return}}
+\underbrace{\sum_{t=u-3}^{u-1}r^{p}_{m,t}}_{\text{three quarters of portfolio returns}}
+\underbrace{\sum_{t=u-3}^{u-1}\nu_{m,t}}_{\text{stale net trading}} .
$$

Also, gross purchases equal net trading plus gross sales, so turnover enters $b_{me,u}$ one for one.

**Example.** A manager that always buys 5% of its start-of-quarter assets has $b=0.05$. If what it bought rose 10%
in the quarter and its portfolio grew 20% over the three earlier quarters, the measured rate is
$0.05\times1.10\times1.20=0.066$: a 32% rise with no change in behaviour.

### 3.4 Why that matters in the scale regression

**The endogenous variable contains the same returns.** With $\phi_{e,t}$ the fund's net flow rate,

$$
x_{e,q}=\log A_{e,u-4}+\sum_{t=u-3}^{q}\log\bigl(1+r_{e,t}+\phi_{e,t}\bigr).
$$

Linearizing the instrument around the mean purchase rate $\bar g$ gives $Z^{cur}_{e,q}\approx Z^{Q}_{e,q}+Z^{R}_{e,q}$,
a quantity part and a return part, with

$$
Z^{R}_{e,q}=\bar g\sum_m\omega_{me}\Bigl[r^{buy}_{me,u}+\sum_{t=u-3}^{u-1}r^{p}_{m,t}\Bigr],
\qquad
\text{Cov}(Z^{cur},x)=\text{Cov}(Z^{Q},x)+\underbrace{\text{Cov}\Bigl(Z^{R},\sum_{t=u-3}^{u}r_{e,t}\Bigr)}_{\text{valuation, not demand}}+\dots
$$

The second term is positive whenever the managers holding $e$ hold other securities whose returns move with $e$'s
benchmark (equity-heavy managers hold equity ETFs). Quarter effects remove only the return common to all funds.

**The estimate is a mixture.** With $\lambda=\text{Cov}(Z^{Q},x)/\text{Cov}(Z^{cur},x)$,

$$
\hat\gamma_{IV}\to\lambda\,\gamma^{Q}+(1-\lambda)\,\gamma^{R},\qquad
\gamma^{Q}=\frac{\text{Cov}(Z^{Q},c)}{\text{Cov}(Z^{Q},x)},\quad
\gamma^{R}=\frac{\text{Cov}(Z^{R},c)}{\text{Cov}(Z^{R},x)} .
$$

$\gamma^{R}$ is the slope identified by returns, which is what the benchmark-loss instrument in Table 3 estimates.
Agreement between Tables 3 and 4 is therefore partly built in.

**Under Bertrand the outcome is contaminated too.** Inferred cost is fee minus markup, and the markup rises with
the fund's share $\sigma$. For a single-product logit with fee coefficient $\alpha$, the markup is
$1/(|\alpha|(1-\sigma))$, so

$$
\frac{\partial c}{\partial x}=-\frac{\sigma}{|\alpha|(1-\sigma)^2}<0
$$

even when true marginal cost is constant. A return-driven rise in share lowers inferred cost mechanically.

### 3.5 Side by side

| | Wardlaw's case | Current instrument | Recommended (section 1) |
|---|---|---|---|
| Price inside the window | Same-quarter dollar volume | End-of-quarter price; assets four quarters earlier | None: start-of-quarter prices and assets |
| Mechanical term | $1/(1+r_{i,t})$ | $(1+r^{buy}_{u})\prod_t(1+r^{p}_{t}+\nu_t)$ | None |
| Trades counted | Forced sales | Increases only | Net |
| Exposure | | Share of pension-held dollars (sums to one) | Fraction of the ETF's shares |
| What is contaminated | The outcome | The first stage; under Bertrand, the outcome too | |

### 3.6 Two checks on the existing data

1. **Is the current score a function of returns?** Regress $Z^{cur}_{e,q}$ on the fund's own benchmark returns in
   $q-4,\dots,q-1$ with the Table 4 fixed effects. The decomposition predicts positive coefficients.
2. **Does the estimate survive return controls?** Re-run Table 4 adding those returns and asset-class-by-quarter
   effects to both stages. If the first-stage F and the slope fall sharply, the valuation channel is carrying the
   result.

### 3.7 Limits of this note

- The algebra in section 3.3 is exact given the note's definitions. How large the return component is has not been
  measured.
- Neither instrument has been built. We had neither the filings panel nor WRDS access when writing this.
- The repaired ETF instrument will be weaker than the current one if returns are doing much of the work now. That
  would be informative, not a failure of the repair.
