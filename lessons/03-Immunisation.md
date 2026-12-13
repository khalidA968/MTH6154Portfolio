# 3. Immunisation

[Back to contents](../README.md)

## Summary

Immunisation: structuring assets so that r changes as little as possible



### First Order Properties



Let $V(r)$ be the Present Value of a cash flow at interest rate $r$

Given $V(r) > 0$

$\boldsymbol{1)}$  **Effective Duration**: 

$\nu = \frac{-V'(r)}{V(r)}$

This is nice comparison measure as it is unitless, and since $V(r)$ is decreasing in $r$, $\nu$ is normally positive.

$\boldsymbol{2)}$ **Duration of a Cash-flow stream**:

$\tau = \frac{\sum_{i=1}^{m} C_{i}D(t_{i})t_{i}}{\sum_{i=1}^{m} C_{i}D(t_{i})}$

Given $C_{i}$ > 0 $\tau$ is also the weighted average of times $t_{i}$

$\tau = \frac{w_{1}t_{1} + w_{2}t_{2} + .... + w_{m}t_{m}}{t_{1} + t_{2} + .... + t_{m}}$


### Second Order Properties

**Proposition**:

There exists a constant   $c_{0} \text{ s.t. } \nu = c_{0}\tau$

If interest rate is continuously compounded then $c_{0} = 1$ and $\nu = \tau$

Otherwise, $\nu = \frac{n}{(1+r)}\tau$

Note: A cash flow with the same $V(r)$ but a larger duration will decrease faster with r than the other


$\boldsymbol{3)}$  **Convexity**:

$c =  \frac{V''(r)}{V(r)}$

f interest rate is continuously compounded then $c = \frac{\sum_{i=1}^{m} (t_{i})^2C_{i}e^{-rt_{i}}}{C_{i}e^{-rt_{i}}}$


### Redington immunisation

A cash-flow is redington immune if it satisfies 3 properties

$\boldsymbol{1)}$  **Zero Order Immune**: 

$PV(\text{assets}) = PV(\text{liabilities})$   or  $V_{A}(r_{0}) = V_{L}(r_{0})$

$\boldsymbol{2)}$  **First Order Immune**:

The cash-flow is zero order immune AND the effective durations of the asset and liability cash-flows are equal:

$\nu_{A} = \nu_{L}$ which is equivalent to $\tau_{A} = \tau_{L}$

$\boldsymbol{3)}$  **Convexity**: 

The convexities of all the assets is greater than or equal to the convexities of all the liabilities

$C_{A} \geq C_{L}$



If a cash-flow is redington immune, small changes in $r$ (market fluctuations) don't decrease $V(r)$








## My example


Suppose the nominal interest rate is 7% and is continuously compounded. Compute the duration and effective duration

of a cash-flow stream that returns £25000 every year.

### Solution:

This is a cash flow in perpetuity as it does not have an end Therefore:

PV(Cash flow in perpetuity) = $\frac{C}{1+r} + \frac{C}{(1+r)^2} + \frac{C}{(1+r)^3} + ...$

$PV = \frac{C}{r}$

so after entering our cash payments C as 2500 and our interest r as 7% we get:

$PV = \frac{2500}{e^{0.07}} = 2330.98$

Now as the interest rate is continuously compounded we know that the effective duration and duration are equal:

$c=\nu$

And we calculate the duration using the formula:

$\tau = \nu = \frac{\frac{2500}{e^{0.07}} + \frac{1500}{e^{0.12}}}{1370}



## Solved exercises


**Question 1:**

Find the duration of a perpetuity. 

Before any calculation, try to guess intuitively what happens to the duration if the interest rate is very large or very small.

**Solution:**

PV(Cash flow in perpetuity) = $\frac{C}{1+r} + \frac{C}{(1+r)^2} + \frac{C}{(1+r)^3} + ...$

$PV = \frac{C}{r}$

$\tau = \frac{\sum_{i=1}^{\infty} PV(C_{i})t_{i}}{\sum_{i=1}^{\infty} PV(C_{i})} = \frac{\frac{C}{1+r} + 2(\frac{C}{(1+r)^2}) + 3(\frac{C}{(1+r)^3}) + ...}{\frac{C}{r}}$

$\tau = r(\frac{1}{1+r} + 2(\frac{1}{(1+r)^2}) + 3(\frac{1}{(1+r)^3}) + ...)$

$x = \frac{1}{(1+r)}$

$\tau = r(x + 2x^2 + 3x^3 + ...) = r(\sum_{i=1}^{\infty} ix^{i})$

Hint: $\sum_{i=1}^{\infty} (x^{i})  =  \frac{x}{1-x}$

$\frac{d}{dx}(\sum_{i=1}^{\infty} x^{i}) = \frac{d}{dx}(\frac{x}{1-x})$

$\sum_{i=1}^{\infty} (ix^{i-1}) = \frac{ 1 - x - (-x)}{(1-x)^2} = \frac{1}{(1-x)^2}$

$\sum_{i=1}^{\infty} (ix^{i}) = \frac{x}{(1-x)^2}$

$\tau = r(\frac{x}{(1-x)^2}) = r(\frac{\frac{1}{1+r}}{ (1 - \frac{1}{1+r})^2} = \frac{r}{\frac{r^2}{1+r}} = \frac{1+r}{r} $

$\tau = \frac{1+r}{r} $

intuitively, if r is very large the duration tends to 1 and if r is very small the duration tends to infinity




**Question 2:**

Suppose the nominal interest rate is 4% and is continuously compounded. Compute the following:

-  present value
-  duration
-  effective duration
-  convexity

of the following cash-flow streams:


  $\boldsymbol{(a)}$ An investment that pays you £1000 at the end of year 2 and £500 at the end of year 3.

  $\boldsymbol{(b)}$ A liability that requires you to pay £1500 at the end of years 3 and 4.

  

**Solution:**

$\boldsymbol{2a)}$

$PV = \frac{1000}{e^{0.08}} + \frac{500}{e^{0.12}} = £1370$

$\tau = \nu$ as $c_{0} = 1$ if continuously compounded 

$\tau = \nu = \frac{\frac{2000}{e^{0.08}} + \frac{1500}{e^{0.12}}}{1370} = 2.32$ years

$c = \frac{\frac{4000}{e^{0.08}} + \frac{4500}{e^{0.12}}}{1370} = 5.61$ years



$\boldsymbol{2b)}$

$PV = \frac{1500}{e^{0.12}} + \frac{500}{e^{0.16}} = £2609$

$\tau = \nu = \frac{\frac{4500}{e^{0.12}} + \frac{6000}{e^{0.16}}}{2609} = 3.49$ years

$c = \frac{\frac{13500}{e^{0.12}} + \frac{24000}{e^{0.16}}}{2609} = 12.4$ years











## Spreadsheet

[03-Immunisation.xlsx](../spreadsheets/03-Immunisation.xlsx)

Change/add entries in the cash flow column, and the nominal interest rate

See how the present values update as well as the durations and convexity

