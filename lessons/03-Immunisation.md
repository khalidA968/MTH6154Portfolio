# 3. Immunisation

[Back to contents](../README.md)

## Summary

Immunisation: structuring assets so that r changes as little as possible

Risk Management: manipulating cash flows to minimise exposure to market fluctuations

Hedging: entering into transactions to manage risk

Let $V(r)$ be the Present Value of a cash flow at interest rate r

Given $V(r) > 0$

$1)$  Effective Duration: 

$\nu = \frac{-V'(r)}{V(r)}$

This is nice comparison measure as it is unitless, and since $V(r)$ is decreasing in $r$, \nu is normally positive.

$2)$ Duration of a Cash-flow stream:

$\tau = \frac{\sum_{i=1}^{\infty} C_{i}D(t_{i})t_{i}}{\sum_{i=1}^{\infty} PV(C_{i})}$








## My example

A situation you made up (your own numbers, not the ones in the lecture
notes), worked step by step.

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

Suppose the nominal interest rate is 4% and is continuously compounded. Compute the

  present value,
  
  duration,
  
  effective duration, and
  
  convexity

of the following cash-flow streams:


  (a) An investment that pays you £1000 at the end of year 2 and £500 at the end of year 3.

  (b) A liability that requires you to pay £1500 at the end of years 3 and 4.

  

**Solution:**

$2_{a})$

$PV = \frac{1000}{e^{0.08}} + \frac{500}{e^{0.12}} = £1370$

$\tau = \nu$ as $c_{0} = 1$ if continuously compounded 

$\tau = \nu = \frac{\frac{2000}{e^{0.08}} + \frac{1500}{e^{0.12}}}{1370} = 2.32$ years

$c = \frac{\frac{4000}{e^{0.08}} + \frac{4500}{e^{0.12}}}{1370} = 5.61$ years



$2_{b})$

$PV = \frac{1500}{e^{0.12}} + \frac{500}{e^{0.16}} = £2609$

$\tau = \nu = \frac{\frac{4500}{e^{0.12}} + \frac{6000}{e^{0.16}}}{2609} = 3.49$ years

$c = \frac{\frac{13500}{e^{0.12}} + \frac{24000}{e^{0.16}}}{2609} = 12.4$ years











## Spreadsheet

[01-InterestRates.xlsx](../spreadsheets/01-InterestRates.xlsx): what it
does, which cells to change and what to look at.
