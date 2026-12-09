# 3. Immunisation

[Back to contents](../README.md)

## Summary

In your own words, the main ideas of the lesson. Short sentences are fine.

Maths is written between dollar signs. For example `$A = P(1+i)^n$` shows
as $A = P(1+i)^n$, and a displayed formula uses double dollars:

$$
\left(1+\frac{i^{(m)}}{m}\right)^m = 1+i
$$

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




$1c_{i})$    $\frac{0.03 - 0.02}{1 + 0.02} = 0.0098 = 0.98%$

$1c_{ii})$    $\frac{0.0304- 0.02}{1 + 0.02} = 0.0102 = 1.02%$

$1c_{iii})$    1%

$1c_{iv})$    1.03%



$1d)$     $700(1.0302)^{t} = 1000$

$(1.0302)^{t} = \frac{10}{7}$

$tln(1.0302) = ln(\frac{10}{7})$

$t = \frac{ln(\frac{10}{7})}{ln(1.0302)}$

t = 11.99 years ~ 12 years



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

$3a)$ $\bar{r}(t) = \frac{1}{t} \int_{0}^{t} r(u)du$



$3b)$ Balance at time t     $P(t) = P(0)e^{\int_{0}^{t} r(u)du}$


## Spreadsheet

[01-InterestRates.xlsx](../spreadsheets/01-InterestRates.xlsx): what it
does, which cells to change and what to look at.
