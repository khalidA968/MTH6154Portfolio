
# 1. Interest rates

[Back to contents](../README.md)

## Summary



**Spot Rates**

$\textbf{Spot Rates}$ are the  "effective rates" of term dependent interest rates

$(1+s_{T})^T = (1+r_{T})T$

solving for $s_{T}$ will result in the spot rate curve



**Forward Rate Agreement (FRA)}**

A FRA is a contract between two times, $n_{1}$ and $n_{2}$, where a party agrees to place the principle in a loan/deposit with an $r_{\text{eff}}$ of $f$ for the full duration.

A principle $P$ at time $n_{1}$ will be worth $P(1+f)^{n_{2} - n_{1}}$ at time $n_{2}$.

After signing the agreement the party must deposit the money and fair $f$ is determined using today's spot rate:

$(1+f_{n_{1},n_{2}})^{n_{2} - n_{1}} = \frac{(1+s_{n_{2}})^{n_{2}}}    {(1+s_{n_{1}})^{n_{1}}}$



**Continuously Compounded Rates**



























## My example

A situation you made up (your own numbers, not the ones in the lecture
notes), worked step by step.

## Solved exercises


**Question 1:**

The interest rate applicable in one year’s time for a one year deposit is modelled by the random variable

R  = 3% with probability 0.3 , 3.5% with probability 0.7

You place a deposit of in a year’s time for one year. Find how much money you will have at the end of the deposit term, and its expected value, under each of the following conventions.

 (a)   is the continuously compounded rate, so that cash grows by a factor of $e^R$

 (b)   is the effective (spot) rate, so that cash grows by a factor of $(1+R)$
  

**Solution:**


$1_{a}$

$E(Pe^{R}) = Pe^{0.03}(0.3) + Pe^{0.035}(0.7) = 0.3091P + 0.7249P = 1.03407P$

$1_{b}$

(1+R) = 1.03 with probability 0.3, 1.035 with probability 0.7

P(1+R) = 1.03P with probability 0.3, 1.035P with probability 0.7

$E(P(1+R) = 1.03P(0.3) + 1.035P(0.7) = 1.0335P$


**Question 2:**

Take the same random interest rate as in Exercise 1,
and treat it as a continuously compounded annual rate, so that over one year a deposit grows by the factor .

 (a)   Find the expected rate $E(R)$

 (b)   Find $e^{E(R)}$, the growth factor of your deposit using the expected rate.

 (c)   Find $e^{E(R)}$, the expected growth factor.

 (d)  Should $E(e^R)$ $not be the same as $e^{E(R)}$?
  

**Solution:**

$2_{a}$

$E(R) = 0.03 * 0.3 + 0.035*0.7 = 0.035 = 3.35%$


$2_{b}$

$e^{E(R)} = e^{0.0335} = 1.03406744$


$2_{c}$

E(e^{R}) = 0.3e^{0.03} + 0.7e^{0.035} = 1.034070

$2_{d}$

No because e is not a linear function.


## Spreadsheet

[01-StochasticInterestRates.xlsx](../spreadsheets/05-StochasticInterestRates.xlsx): what it
does, which cells to change and what to look at.
