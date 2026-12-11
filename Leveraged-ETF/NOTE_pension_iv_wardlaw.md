# The pension purchase-rate instrument and the Wardlaw (2020) critique

11 December 2026. On Section 4.2.2 of Danny's coauthor note of 10 December 2026 (Table 4, pension shift-share
instrument for fund size). Nothing here has been run; it is algebra on his definitions plus a proposed
specification. Not sent to Danny.

References: Wardlaw (2020, *Journal of Finance*), "Measuring mutual fund flow pressure as shock to stock
returns"; Parker, Schoar and Sun (2023, *Journal of Finance*), "Retail financial innovation and stock market
dynamics: the case of target date funds" (published version). The Edmans–Goldstein–Jiang formula in section 2 is
written from memory and should be checked against the original.

## 1. Summary

- **The problem.** Danny's purchase rate values share increases at the *end-of-quarter* price and divides by the
  manager's assets *four quarters earlier*. Algebraically it equals a quantity term times (one plus the
  same-quarter return on what was bought) times (the manager's asset growth over the three earlier quarters).
- **Why it is Wardlaw's problem.** Wardlaw shows that a flow-pressure measure built with prices dated inside the
  measurement window is mechanically a function of realized returns. Here the instrument is a function of returns
  over quarters $u-3,\dots,u$, and the variable it instruments, log AUM, is a function of the fund's returns over
  the same quarters. Part of the first stage is valuation, not pension demand.
- **Consequence.** The Table 4 estimate is a weighted average of a demand-identified slope and a
  return-identified slope. The second is what the return instrument in Table 3 already delivers, so Table 4 is not
  an independent check. Under Bertrand conduct the inferred cost is also a function of returns, through the markup.
- **Recommended specification.** Build the shift from *net share changes at start-of-quarter prices*, scale by
  *start-of-quarter assets*, use *ownership fractions in shares* as exposures, control for the fund's own returns
  and asset-class-by-quarter effects, and use it for ETFs only. For mutual funds, use target-date funds'
  *flow-driven* trades as in Parker, Schoar and Sun, leaving out their return-driven rebalancing.

## 2. Wardlaw's critique in one line

The flow-pressure measure of Edmans, Goldstein and Jiang (2012) for stock $i$ in quarter $t$ is

$$
\text{MFFlow}_{i,t}=\sum_j \frac{F_{j,t}}{TA_{j,t-1}}\cdot\frac{\text{Shares}_{ij,t-1}\,P_{i,t-1}}{\text{VOL}_{i,t}},
\qquad \text{VOL}_{i,t}=\bar P_{i,t}\times\text{ShareVol}_{i,t},
$$

where $F_{j,t}$ is fund $j$'s dollar outflow and $\text{VOL}_{i,t}$ is the stock's dollar trading volume in the
same quarter. Separating quantities from prices,

$$
\text{MFFlow}_{i,t}=\underbrace{\sum_j \frac{F_{j,t}}{TA_{j,t-1}}\cdot\frac{\text{Shares}_{ij,t-1}}{\text{ShareVol}_{i,t}}}_{\text{quantities}}
\;\times\;\underbrace{\frac{P_{i,t-1}}{\bar P_{i,t}}}_{\approx\,1/(1+r_{i,t})}.
$$

The measure is a function of the stock's own return in quarter $t$, which is the outcome it is meant to shock.
Wardlaw's fix is to express the measure in quantities only (shares traded over share volume, or over shares
outstanding).

**The general rule:** a measure built from quantities times prices must use prices dated *before* the window of
the variable it is meant to move. Otherwise it is mechanically a function of realized returns.

## 3. Danny's measure

Outcome quarter $q$; purchase quarter $u=q-1$. For pension manager $m$ and ETF $e$ (his equations 4.11–4.12):

$$
\Delta N_{mk,u}=N_{mk,u}-N_{mk,u-1}\frac{F_{k,u-1}}{F_{k,u}},\qquad
G_{me,u}=\sum_{k\in D_{me,u}}P_{k,u}\,[\Delta N_{mk,u}]_+ ,\qquad
g_{me,q}=\frac{G_{me,u}}{M_{m,u-4}},
$$

$$
Z^{ETF}_{e,q}=\sum_{m}\omega_{me}\,g_{me,q},\qquad
\omega_{me}=\frac{H_{me,u-1}}{\sum_{n}H_{ne,u-1}} .
$$

$D_{me,u}$ is everything the manager reports except ETF $e$; $P_{k,u}$ is the price at the *end* of quarter $u$;
$M_{m,u-4}$ is the manager's total reported assets four quarters before the purchases (his $M_{m,q-5}$); $H$ is the
manager's dollar position in $e$. The second stage regresses inferred cost $c_{e,q}$ on $x_{e,q}=\log A_{e,q}$,
instrumented by $Z$.

## 4. Decomposition: where the returns enter

Write the end-of-quarter price as $P_{k,u}=P_{k,u-1}(1+r_{k,u})$. Define

- the **quantity purchase rate** at start-of-quarter prices and assets:
  $\;b_{me,u}=\dfrac{\sum_{k}P_{k,u-1}[\Delta N_{mk,u}]_+}{M_{m,u-1}}$;
- the **purchase-weighted return** in the purchase quarter:
  $\;1+r^{buy}_{me,u}=\dfrac{\sum_k P_{k,u-1}[\Delta N_{mk,u}]_+(1+r_{k,u})}{\sum_k P_{k,u-1}[\Delta N_{mk,u}]_+}$;
- the manager's **asset growth**. Since $M_{m,s}=M_{m,s-1}(1+r^{p}_{m,s})+\text{NetTrade}_{m,s}$, with $r^p$ the
  return on start-of-quarter holdings and $n_{m,s}=\text{NetTrade}_{m,s}/M_{m,s-1}$,
  $\;\dfrac{M_{m,u-1}}{M_{m,u-4}}=\prod_{s=u-3}^{u-1}\bigl(1+r^{p}_{m,s}+n_{m,s}\bigr)$.

Then, exactly,

$$
g_{me,q}\;=\;b_{me,u}\;\times\;\bigl(1+r^{buy}_{me,u}\bigr)\;\times\;\prod_{s=u-3}^{u-1}\bigl(1+r^{p}_{m,s}+n_{m,s}\bigr),
$$

and in logs

$$
\log g_{me,q}\;\approx\;\underbrace{\log b_{me,u}}_{\text{quantity decision}}
\;+\;\underbrace{r^{buy}_{me,u}}_{\text{same-quarter return}}
\;+\;\underbrace{\sum_{s=u-3}^{u-1}r^{p}_{m,s}}_{\text{three quarters of portfolio returns}}
\;+\;\underbrace{\sum_{s=u-3}^{u-1}n_{m,s}}_{\text{stale net trading}} .
$$

One more split: gross purchases equal net trading plus gross sales, all at start-of-quarter prices,
$b_{me,u}=n^{0}_{m,u}+\sigma_{m,u}$, with $n^{0}$ the net trading rate and $\sigma\ge 0$ the sales rate. Turnover
enters one for one.

**Example.** A manager that always buys 5% of its start-of-quarter assets has $b=0.05$. If what it bought rose 10%
during the quarter and its portfolio grew 20% over the three earlier quarters, the measured rate is
$0.05\times1.10\times1.20=0.066$. The "purchase rate" rises by 32% with no change in behaviour.

## 5. Why this matters for the scale regression

**The endogenous variable contains the same returns.** For fund $e$,

$$
x_{e,q}=\log A_{e,q}=\log A_{e,u-4}+\sum_{s=u-3}^{q}\log\bigl(1+r_{e,s}+f_{e,s}\bigr),
$$

with $r_{e,s}$ the fund's return and $f_{e,s}$ its net flow rate. Linearizing $Z$ around its mean $\bar g$,

$$
Z_{e,q}\;\approx\;Z^{Q}_{e,q}+Z^{R}_{e,q},\qquad
Z^{R}_{e,q}=\bar g\sum_m\omega_{me}\Bigl[r^{buy}_{me,u}+\sum_{s=u-3}^{u-1}r^{p}_{m,s}\Bigr],
$$

where $Z^Q$ collects the quantity terms and $Z^R$ the return terms. The first-stage covariance is

$$
\text{Cov}(Z,x)=\text{Cov}(Z^{Q},x)+\underbrace{\text{Cov}\Bigl(Z^{R},\;\sum_{s=u-3}^{u}r_{e,s}\Bigr)}_{\text{valuation, not demand}}+\dots
$$

The second term is positive whenever the pension managers holding ETF $e$ hold other securities whose returns
move with $e$'s benchmark: equity-heavy managers hold equity ETFs, bond-heavy managers hold bond ETFs. Quarter
effects remove only the part of returns common to all funds.

**The IV estimand is a mixture.** With $\lambda=\text{Cov}(Z^{Q},x)/\text{Cov}(Z,x)$,

$$
\hat\gamma_{IV}\;\to\;\frac{\text{Cov}(Z,c)}{\text{Cov}(Z,x)}=\lambda\,\gamma^{Q}+(1-\lambda)\,\gamma^{R},\qquad
\gamma^{Q}=\frac{\text{Cov}(Z^{Q},c)}{\text{Cov}(Z^{Q},x)},\quad
\gamma^{R}=\frac{\text{Cov}(Z^{R},c)}{\text{Cov}(Z^{R},x)} .
$$

$\gamma^{R}$ is the slope identified by returns, which is what the benchmark-loss instrument in Table 3 estimates.
So agreement between Tables 3 and 4 is partly built in, and exclusion has to hold for returns as well as for
pension demand.

**Under Bertrand, the outcome is contaminated too.** Inferred cost is $c=p-\mu(s)$, and the markup rises with the
fund's share. For a single-product logit, $\mu=1/(|\alpha|(1-s))$, so with $d\log s=dx$,

$$
\frac{\partial c}{\partial x}=-\frac{s}{|\alpha|(1-s)^2}<0
$$

even when true marginal cost is constant. With multi-product sponsors and profit weights the own share is replaced
by an ownership-weighted share, which is much larger for the big three. A return-driven rise in share lowers
inferred cost mechanically. Under perfect competition this channel is absent, but then the outcome is the fee
itself.

**How this maps to Wardlaw.**

| | Wardlaw's case | Danny's instrument |
|---|---|---|
| Price dated inside the window | Dollar volume in quarter $t$ (denominator) | End-of-quarter price in $u$ (numerator); assets at $u-4$ (denominator) |
| Mechanical term | $1/(1+r_{i,t})$ | $(1+r^{buy}_{u})\prod_{s=u-3}^{u-1}(1+r^{p}_{s}+n_s)$ |
| What is contaminated | The outcome: the stock's return | The first stage: AUM moves with the same returns. Under Bertrand, the outcome too |
| Fix | Quantities only | Quantities only (section 7) |

**What I cannot say without the data:** how large $1-\lambda$ is. Section 8 gives two checks that settle it.

## 6. What Parker, Schoar and Sun do

Their measures avoid the problem, and they separate the return-driven part of trades from the flow-driven part.

- **Trades net of returns.** For target-date fund $k$ and underlying share class $c$:
  $\text{TotalTrade}_{ck,q}=MV_{ck,q}-MV_{ck,q-1}(1+r_{c,q})$.
- **Two components** (their Table II, per dollar of lagged assets, target equity share $S^*$, net inflow $F$):

  | | Equity funds | Bond funds |
  |---|---|---|
  | Flow-driven purchases | $F\,S^*$ | $F\,(1-S^*)$ |
  | Rebalancing purchases | $-S^*(1-S^*)(R^E-R^B)$ | $+S^*(1-S^*)(R^E-R^B)$ |

  Flow-driven trades are the fund's net inflow allocated pro rata to lagged portfolio weights. Rebalancing is a
  function of asset-class returns.
- **Exposure as an ownership fraction.** $\text{Frac.TDF}_{j,q-1}$ = target-date holdings of fund $j$ divided by
  fund $j$'s size, at the end of the previous quarter.
- **Fund flow** as the outcome: $\bigl(TNA_{j,m}-TNA_{j,m-1}(1+r_{j,m})\bigr)/TNA_{j,m-1}$.
- **Stock-level regressor:** lagged ownership times the aggregate equity-minus-bond return. Nothing is scaled by a
  price or volume from the outcome period.

One refinement: $MV_q-MV_{q-1}(1+r_q)$ equals the share change valued at the end-of-quarter price, so it still
carries a factor $(1+r_q)$ on the traded amount. Valuing the share change at the start-of-quarter price removes it.

## 7. Recommended specification

### 7.1 ETFs: repaired pension instrument

**Shift: net quantity flow, leave-one-out, at start-of-quarter prices.**

$$
n_{m,-e,u}=\frac{\sum_{k\neq e}P_{k,u-1}\,\Delta N_{mk,u}}{\sum_{k\neq e}P_{k,u-1}\,N^{adj}_{mk,u-1}},
\qquad N^{adj}_{mk,u-1}=N_{mk,u-1}\frac{F_{k,u-1}}{F_{k,u}} .
$$

- Net, not gross: sales count. This is the manager's new money as a share of its start-of-quarter portfolio.
- Leave out ETF $e$ so the shift does not contain the manager's own decision about $e$, which responds to $e$'s
  fee and demand shocks. Preferably leave out every fund on $e$'s benchmark: with net flows, a switch from $e$ to a
  same-benchmark rival would otherwise show up as new money for $e$.
- No end-of-quarter price and no stale denominator.
- A manager's first filing is missing, not a purchase. Winsorize at the 1st and 99th percentiles by quarter.

**Idiosyncratic part.** Each quarter, regress $n_{m,-e,u}$ across managers on the manager's portfolio return
$r^p_{m,u}$ and log start-of-quarter portfolio size; keep the residual $\tilde n_{m,-e,u}$. This removes the common
movement in each quarter and the part of trading that follows the manager's own returns. (An earlier draft also
used the lagged equity share. It is dropped: quarterly filings cover mainly listed stocks and ETFs, so that share
is close to one for most managers and carries little information.)

**Exposure: ownership fraction in shares.**

$$
s_{me,u-1}=\frac{N_{me,u-1}}{SO_{e,u-1}},\qquad E_{e,u-1}=\sum_m s_{me,u-1}\le 1 ,
$$

with $SO$ the ETF's shares outstanding. Danny's weights sum to one across pension holders, so an ETF that is 0.1%
pension-held gets the same exposure as one that is 20% pension-held. Ownership fractions keep that difference.

**Instrument.**

$$
Z_{e,q}=\sum_m s_{me,u-1}\,\tilde n_{m,-e,u},\qquad
Z^{(H)}_{e,q}=\sum_{h=0}^{H-1}Z_{e,q-h},\quad H=4\ \text{(main)},\ 8 .
$$

$Z$ is the predicted fractional change in the ETF's shares outstanding from its pension holders' new money. The
cumulative version allows fees to respond over a year or two.

**Regressions** (ETF $e$, quarter $q$, asset class $a(e)$):

$$
x_{e,q}=\pi\,Z^{(H)}_{e,q}+\sum_{h=0}^{H}\rho_h\,r_{e,q-h}+\delta_q\,E_{e,u-1}+\theta'W_{e,q}+\lambda_e+\lambda_{a(e),q}+v_{e,q},
$$

$$
c_{e,q}=\gamma\,x_{e,q}+\sum_{h=0}^{H}\tilde\rho_h\,r_{e,q-h}+\tilde\delta_q\,E_{e,u-1}+\tilde\theta'W_{e,q}+\lambda_e+\lambda_{a(e),q}+\omega_{e,q}.
$$

- $r_{e,q-h}$: the fund's own benchmark returns, so size is identified from flows and not from valuation.
- $\delta_q E_{e,u-1}$: total pension ownership interacted with quarter. It is required because the exposures do
  not sum to one (Borusyak, Hull and Jaravel 2022).
- $\lambda_{a(e),q}$: asset-class-by-quarter effects. $W$: log age and tracking error, as now.
- Also report the first stage with log shares outstanding in place of log AUM.

**Inference.** Standard errors robust to common shocks at the manager level (the shock-level regression of
Borusyak, Hull and Jaravel), alongside quarter clustering. Report the effective number of manager shocks and the
weight of the five largest managers.

### 7.2 Mutual funds: target-date flow-driven instrument

Replace the transfer through rival ETFs with the flow-driven trades of Parker, Schoar and Sun.

For target-date fund $k$: $\;f_{k,u}=\dfrac{TNA_{k,u}-TNA_{k,u-1}(1+r_{k,u})}{TNA_{k,u-1}}$ (net inflow rate).

Its flow-driven purchase of underlying fund $j$ is $w_{jk,u-1}\,f_{k,u}\,TNA_{k,u-1}$, with $w$ the lagged portfolio
weight. Dividing by fund $j$'s size gives

$$
Z^{TDF}_{j,q}=\sum_k \text{Frac.TDF}_{jk,u-1}\times f_{k,u},\qquad
\text{Frac.TDF}_{jk,u-1}=\frac{MV_{jk,u-1}}{TNA_{j,u-1}} .
$$

- **Leave out rebalancing**, $-S^*(1-S^*)(R^E-R^B)$: it is a function of returns.
- **Purge return-chasing from $f_{k,u}$:** use the inflow rate of the same target-year vintage at *other* fund
  families, which moves with payroll contributions and demographics.
- **Same regression** as in 7.1, with sponsor-by-quarter effects added, because target-date funds hold their own
  family's funds.

### 7.3 What to report

| Column | Sample | Instrument |
|---|---|---|
| 1 | ETFs | Danny's current score |
| 2 | ETFs | Current score, plus own-return controls and asset-class-by-quarter effects |
| 3 | ETFs | Repaired score $Z^{(4)}$ |
| 4 | Mutual funds | Target-date flow-driven $Z^{TDF}$ |
| 5 | Pooled | Columns 3 and 4 together |

## 8. Two checks on the existing data, before any rebuilding

1. **Is the current score a function of returns?** Regress Danny's $Z^{ETF}_{e,q}$ on the fund's own benchmark
   returns in $q-4,\dots,q-1$ with his fixed effects. Under the decomposition in section 4 the coefficients are
   positive.
2. **Does the estimate survive return controls?** Re-run Table 4 adding those returns, and asset-class-by-quarter
   effects, to both stages. If the first-stage F and the scale slope fall sharply, the valuation channel is
   carrying the result.

## 9. Limits of this note

- The algebra in section 4 is exact given his definitions. The size of the return component is an empirical
  question I have not answered.
- I do not have his 13F panel, so nothing in section 7 has been run.
- The repaired instrument will be weaker than the current one if returns are doing much of the work now. That
  would be informative, not a failure of the repair.
