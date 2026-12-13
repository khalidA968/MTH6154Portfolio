# 1. Interest rates

[Back to contents](../README.md)

## Summary

### Interest Rate

Let P = principal, r = nominal interest rate, T is total duration in years, and n = the number of times the principal is compounded per year

**Interest Rate Formula**: $P_{\text{final}} = P(1 + \frac{r}{n})^{nT}$

However comparing interest rates is difficult when things are compounding at different rates, so we use effective interest rate $r_{\text{eff}}$ instead.

$r_{\text{eff}}$ = the equivalent interest rate if the principal was compounded annually instead = $\frac{P_{final} -P}{P} = (1+\frac{r}{n})^n - 1$

If interest rate is compounded continuously this changes to:

$r_{\text{eff}} = e^r - 1 $

as we limit n to infinity of the original formula to get:

$lim_{\text{n to}}^{\infty} (1+\frac{r}{n})^n \approx e^r$

### Inflation

$r_{inf}  = \text{inflation rate}$

Inflation rate can also affect how the principal grows so we need to account for its effect to find the true interest rate $r$

$r_{\text{adjusted for inflation}}= \frac{r-r_{inf}}{1+r_{inf}}$

### Variable Interest Rate

Note: Variable interest rates always assume a continuously compounded r


Interest rates are not always static and can changing depending on the time t

$r(t)$ = interest rate at time t

$r(t) = \frac{P'(t)}{P(t)} = \frac{\Delta \text{ principal function at time t}}{\text{principal function at time t}}$

$P(t) = P(0)e^{\int_{0}^{t} r(u)du}$

### Yield Curve

$\bar{r}(t)$ = average rate of interest over the interval 0 to t

$\bar{r}(t) = \frac{1}{t}\int_{0}^{t} r(u)du$

Using this, we can rewrite the $P(t)$ and $r_{\text{eff}}$ formulas as:

$P(t) = P(0)e^{\bar{r}(t)t}$

$r_{eff}(T) = e^{\bar{r}(T)} - 1$

This gives us an equation for effective interest rate for a given time T that is similar to the one for static interest rates







## My example

A situation you made up (your own numbers, not the ones in the lecture
notes), worked step by step.

A bank has a nominal interest rate of 5.5%. Calculate the time it would take to reach £10000 starting from £1000 if the interest rate compounded:

- (i) Yearly
- (ii) Monthly 

### Solution:

$\boldsymbol{1_{i}}$

The formula used is:

$P_{final} = P(1 + \frac{r}{n})^{nT} $

we are solving for T, the number of years it takes to reach £10000. 

n = 1 as we are compounding yearly

After adding what we know:

$10000 = 1000(1 + \frac{0.055}{1})^{T}$

Then we divide through by 1000 and log both sides:

$ln(10) = ln((1 + \frac{0.055}{1})^{T})$

Then we pull out the T from the log and bring both ln parts to 1 side:

$\frac{ln(10)}{ln(1 + 0.055)} = T$

After solving we get:

T = 43.006 Years

Therefore it will take 44 years to reach £10000

$\boldsymbol{1_{ii}}$

now we repeat the same steps, this time with n = 12 as it is compounding monthly:

After adding what we know:

$10000 = 1000(1 + \frac{0.055}{12})^{12T}$

Then we divide through by 1000 and log both sides:

$ln(10) = ln((1 + \frac{0.055}{12})^{12T})$

Then we pull out the 12T from the log and bring both ln parts to 1 side:

$\frac{ln(10)}{ln(1+\frac{0.055}{12})} = 12T$

After solving we get:

12T = 503.53 Years

T = 41.96 Years

Therefore it will take 42 years to reach £10000

## Solved exercises


### Question 1:

Suppose you put £700 in a bank account with nominal interest rate 3%.

  How much money will be in the bank account three years from now if the interest is:

  $\boldsymbol{(i)}$ Compounded annually?

  $\boldsymbol{(ii)}$ Compounded monthly?

  $\boldsymbol{(iii)}$ Compounded semi-annually?

   $\boldsymbol{(iv)}$ Compounded continuously?

  Find the effective interest rates **$r_{eff}$** for each case $\boldsymbol{(i)}$– $\boldsymbol{(iv)}$ from part $\boldsymbol{(a)}$.

  Suppose the inflation rate is **$r_{inf}$** = 2%. Calculate the ‘inflation adjusted interest rate’ for each case $\boldsymbol{(i)}$– $\boldsymbol{(iv)}$ from part $\boldsymbol{(a)}$.

  Suppose interest is compounded semi-annually. How long will it take for the bank balance to grow to £1000?
  

### Solution:

$\boldsymbol{1a_{i})}$    $700(1.03)^3 = 765$

$\boldsymbol{1a_{ii})}$   $700(1 + \frac{0.03}{12})^{36} = 766$

$\boldsymbol{1a_{iii})}$  $700(1+\frac{0.03}{2})^6 = 765$

$\boldsymbol{1a_{iv})}$    $700e^{0.09} = 766$



$\boldsymbol{1b_{i})}$   3%

$\boldsymbol{1b_{ii})}$    $(1 + \frac{0.03}{12})^{12} - 1 = 0.0304 =$ 3.04%

$\boldsymbol{1b_{iii})}$    $(1 + \frac{0.03}{2})^2 - 1 = 0.0302 =$ 3.02%

$\boldsymbol{1b_{iv})}$    $e^{0.03} -1 = 0.0305 =$ 3.05%



$\boldsymbol{1c_{i})}$   $\frac{0.03 - 0.02}{1 + 0.02} = 0.0098 = $ 0.98%

$\boldsymbol{1c_{ii})}$    $\frac{0.0304- 0.02}{1 + 0.02} = 0.0102 =$ 1.02%

$\boldsymbol{1c_{iii})}$   1%

$\boldsymbol{1c_{iv})}$    1.03%



$\boldsymbol{1d)}$     $700(1.0302)^{t} = 1000$

$(1.0302)^{t} = \frac{10}{7}$

$tln(1.0302) = ln(\frac{10}{7})$

$t = \frac{ln(\frac{10}{7})}{ln(1.0302)}$

t = 11.99 years ~ 12 years



### Question 3:

Suppose **$P$** is deposited in a bank account with interest continuously compounded at rate $r(t)$. Write down an expression, in terms of $r(t)$, for:

  $\boldsymbol{(a)}$ The yield curve $\bar{t}(t)$.

  $\boldsymbol{(b)}$ The bank balance at time.
  

### Solution:

$\boldsymbol{3a)}$ $\bar{r}(t) = \frac{1}{t} \int_{0}^{t} r(u)du$



$\boldsymbol{3b)}$ Balance at time t     $P(t) = P(0)e^{\int_{0}^{t} r(u)du}$


## Spreadsheet

[01-InterestRates.xlsx](../spreadsheets/01-InterestRates.xlsx)

The spreadsheet takes in the principal, nominal interest, compounding frequency, and total years of growth as inputs and calculates the final principal value and the effective interest rate.

Change any of the inputs and see how the effective interest rate and final value are affected.

