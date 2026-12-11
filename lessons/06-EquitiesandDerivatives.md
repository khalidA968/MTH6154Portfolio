# 1. Interest rates

[Back to contents](../README.md)

## Summary

**Interest Rate**

Let P = Principle, r = nominal interest rate, and n = the number of times the principle is compounded per year

Interest Rate Formula: $P_{\text{final}} = P(1 + \frac{r}{n})^n$

However comparing interest rates is difficult when things are compounding at different rates, so we use effective interest rate $r_{\text{eff}}$ instead.

$r_{\text{eff}}$ = the equivalent interest rate if the Principle was compounded annually instead = $\frac{P_{final} -P}{P} = (1+\frac{r}{n})^n - 1$

If it is compounded continuously:

$r_{\text{eff}} = e^r - 1 \text{ as } lim_{n}^{\infty} P(1+\frac{r}{n})^n \approx Pe^r$

**Inflation**

$r_{inf}  = \text{inflation rate}$

$r_{\text{adjusted for inflation}}= \frac{r-r_{inf}}{1+r}$

**Variable Interest Rate**

Variable interest rates always assume a continuously compounded r.

$r(t)$ = interest rate at time t

$r(t) = \frac{P'(t)}{P(t)} = \frac{\Delta text{ principle function at time t}}{\text{principle function at time t}}$

$P(t) = P(0)e^{\int_{0}^{t} r(u)du}$

**Yield Curve**

$\bar{r}(t)$ = average rate of interest over the interval 0 to t

$\bar{r}(t) = \frac{1}{t}\int_{0}^{t} r(u)d(u)$

Using this, we can rewrite the $P(t)$ and $r_{\text{eff}}$ formulas as:

$P(t) = P(0)e^{\bar{r}(t)t}$

$r_{eff}(T) = e^{\bar{r}(T)} - 1$


























## My example

A situation you made up (your own numbers, not the ones in the lecture
notes), worked step by step.

## Solved exercises


**Question 1:**

Explain briefly what is meant by:

  (a)  A forward contract.

  (b)  A European call option.

  (c)  An American put option.
  

**Solution:**

$1_{a})$ A forward contract is a promise to buy/sell an asset at a future date $n_{2}$ having agreed upon a price $f_{n_{1},n_{2}}$ at an earlier time n_{1}

$1_{b})$ A European call option is an option that gives the owner the right to buy an asset at the strike price and allows them to buy it on the expiry date

$1_{c})$ A American put option is an option that gives the owner the right to sell an asset at the strike price and allows them to sell it at any time up to and including the expiry date



**Question 3:**

Write down an expression of ‘put-call parity’ if interest is continuously-compounded.
  

**Solution:**

Put-call parity: 

P and C = price of put and call european options, K = strike price, S(0) = current share price

$C - P = S(0) - D(T)K$

since it is continuously compounded

$D(T) = e^{-rT}$

Therefore:
$C - P = S(0) - Ke^{-rT}$


## Spreadsheet

[06-EquitiesandDerivatives.xlsx](../spreadsheets/06-EquitiesandDerivatives.xlsx): what it
does, which cells to change and what to look at.
