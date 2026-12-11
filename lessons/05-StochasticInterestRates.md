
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


$1_{a}$




$1_{b}$




**Question 2:**

Take the same random interest rate as in Exercise 1,
and treat it as a continuously compounded annual rate, so that over one year a deposit grows by the factor .

 (a)   Find the expected rate $E(R)$

 (b)   Find $e^{E(R)}$, the growth factor of your deposit using the expected rate.

 (c)   Find $e^{E(R)}$, the expected growth factor.

 (d)  Should $E(e^R)$ $not be the same as $e^{E(R)}$?
  

**Solution:**

$2_{a}$




$2_{b}$




$2_{c}$



$2_{d}$




## Spreadsheet

[01-StochasticInterestRates.xlsx](../spreadsheets/05-StochasticInterestRates.xlsx): what it
does, which cells to change and what to look at.
