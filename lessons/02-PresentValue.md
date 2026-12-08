# 2 Present Value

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

Calculate the internal rate of return of an investment that, for an initial £1000, gives payments of £500 at the end of the second year and £750 at the end of the fourth year.

Remark: In general you cannot find the IRR with a closed formula, but in this case you can.
  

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



**Question 2:**

After graduation you have two job offers, both for a fixed term of 3 years:

  Company A offers you a salary of £65000 at the end of the first year, £75000 at the end of the second year,and £115000 at the end of your final year.
  
  Company B offers you a signing bonus of £15000 when you start the job, and then a constant salary of £79000 at the end of each of the three years.

By comparing the present values of the pay packages, determine which company offers the better deal if the interest rate is and is compounded

  (i) annually,
  
  (ii) continuously.

  

**Solution:**

$3a)$ $\bar{r}(t) = \frac{1}{t} \int_{0}^{t} r(u)du$



$3b)$ Balance at time t     $P(t) = P(0)e^{\int_{0}^{t} r(u)du}$



## Spreadsheet

[01-InterestRates.xlsx](../spreadsheets/01-InterestRates.xlsx): what it
does, which cells to change and what to look at.
