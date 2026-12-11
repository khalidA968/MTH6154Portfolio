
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

You place a deposit of in a year’s time for one year. Find how much money you will have at the end of the deposit term, and its expected value, under each of the following conventions.

 (a)   is the continuously compounded rate, so that cash grows by a factor of $e^R$

 (b)   is the effective (spot) rate, so that cash grows by a factor of $(1+R)$
  

**Solution:**

$1a_{i})$    $700(1.03)^3 = 765$

$1a_{ii})$   $700(1 + \frac{0.03}{12})^{36} = 766$

$1a_{iii})$  $700(1+\frac{0.03}{2})^6 = 765$

$1a_{iv})$    $700e^{0.09} = 766$



$1b_{i})$   3%

$1b_{ii})$    $(1 + \frac{0.03}{12})^{12} - 1 = 0.0304 = 3.04%$

$1b_{iii})$    $(1 + \frac{0.03}{2})^2 - 1 = 0.0302 = 3.02%$

$1b_{iv})$    $e^{0.03} -1 = 0.0305 = 3.05%$



$1c_{i})$    $\frac{0.03 - 0.02}{1 + 0.02} = 0.0098 = 0.98%$

$1c_{ii})$    $\frac{0.0304- 0.02}{1 + 0.02} = 0.0102 = 1.02%$

$1c_{iii})$    1%

$1c_{iv})$    1.03%



$1d)$     $700(1.0302)^{t} = 1000$

$(1.0302)^{t} = \frac{10}{7}$

$tln(1.0302) = ln(\frac{10}{7})$

$t = \frac{ln(\frac{10}{7})}{ln(1.0302)}$

t = 11.99 years ~ 12 years



**Question 3:**

Take the same random interest rate as in Exercise 1,
and treat it as a continuously compounded annual rate, so that over one year a deposit grows by the factor .

 (a)   Find the expected rate $E(R)$

 (b)   Find $e^E(R)$, the growth factor of your deposit using the expected rate.

 (c)   Find $e^E(R)$, the expected growth factor.

 (d)  Should $E(e^R) $not be the same as $e^E(R)$?
  

**Solution:**

$3a)$ $\bar{r}(t) = \frac{1}{t} \int_{0}^{t} r(u)du$



$3b)$ Balance at time t     $P(t) = P(0)e^{\int_{0}^{t} r(u)du}$


## Spreadsheet

[01-InterestRates.xlsx](../spreadsheets/01-InterestRates.xlsx): what it
does, which cells to change and what to look at.
