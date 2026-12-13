# 2 Present Value

[Back to contents](../README.md)

## Summary

A cash-flow stream is defined as a series of payments, each with an amount and the time they were received

However it is difficult to compare cash-flow streams as the value of each future payment is different based on the time it was received due to inflation, interest, etc.

Instead we will use the current value of every future payment as a comparison tool instead

**Present Value (PV)**: Used to compare cash-flow streams by comparing the cumulative current value of each of their payments while accounting for interest

$\textbf{Net Present Value NPV} = \sum_{i=1}^{n} \frac{a_{i}}{(1+r)^{i}}$

For an infinite cash stream, also known as a **perpetual**, it is:

$NPV(a) = \frac{a}{r}$

To balance Present Values we must have the PV of all assets held be equal to the PV of all liabilities held

$PV(A) = PV(L)$


### Discount Factor

The Discount factor is the present value of a payment of 1 unit of cash in T years' time.

In other words, 1 unit of cash in T years' time is worth D(T) now.

$D(T) = \frac{1}{(1+r_{\text{eff}})^T}$

Therefore:

$NPV = \sum_{i=1}^{n} D(t_{i})a_{i} $

Examples of D(T) at different compounding frequencies:

**Monthly**: 

$\frac{1}{(1 + \frac{1}{12}r)^{12T}}$

**Continously**: 

$\frac{1}{e^{rT}}$

**With instantaneous** $\boldsymbol{r(t)}$: 

$\frac{1}{e^{\bar{r}(T)T}}$


### Rates of Return

$R = \frac{P_{\text{final}} - P}{P}$

However Rates of return is a poor way of comparing investments.

Annualised rate of return $r = \frac{R}{T}$ is also not the best method of comparison.

It is best to consider an equivalent effective interest rate $r$ that a bank would need to offer to match the investment return.

$r = (1+R)^{\frac{1}{T}} - 1$

This is known as the **Internal rate of return (IRR)** that makes $PV(a) = P$ in the bank.

$P = \sum_{i=1}^{n} \frac{a_{i}}{(1+r)^{t_{i}}}$

**Theorem:**

If $P > 0 , a_{i}, t_{i} > 0$ Then the equation above always have a unique solution.

After solving for r. if $r > r_{\text{eff (market)}}$ Then the investment is a good one

### Market Risk

Risk Management: manipulating cash flows to minimise exposure to market fluctuations

Hedging: entering into transactions to manage risk

Reputational Risk: events that affect the image and standing of a company/investment

Credit Risk: Bankruptcy and liquidity issues that can result in the failure of a company/investment

Settlement Risk: counterparties that fail to go through with their end of an agreement.





## My example

A cash-flow stream generates £2000 every 2 years and £3000 every 3 years for a total of 9 years

The effective interest rate is 6%

What is the Present Value of the cash-flow stream?

### Solution

Since this cash flow stream goes on for only 9 years we will map it out using the PV function covered above:

Firstly we generate £2000 on the second,fourth,sixth, and eight years

Secondly we generate £3000 on the third,sixth, and ninth years

$PV(a) = \frac{2000}{(1+0.06)^2} + \frac{2000}{(1+0.06)^4} + \frac{2000}{(1+0.06)^6} + \frac{2000}{(1+0.06)^8} + \frac{3000}{(1+0.06)^3} + \frac{3000}{(1+0.06)^6} + \frac{3000}{(1+0.06)^9}$

Then we calculate the PV:

$PV(a) = \text{£}12438.36$













## Solved exercises


### Question 1:

Calculate the internal rate of return of an investment that, for an initial **£1000**, gives payments of **£500** at the end of the second year and **£750** at the end of the fourth year.

Remark: In general you cannot find the **IRR** with a closed formula, but in this case you can.



### Solution:



  $\boldsymbol{1)}$    $P = \sum_{i=1}^{n} \frac{a_{i}}{(1+r)^{t_{i}}}$
   
   $1000 = \frac{500}{(1+r)^2} + \frac{750}{(1+r)^4}$
    
   $u = 1+r$
    
   $1000u^4 - 500u^2 - 750 = 0$
    
   $u = 1.073$
    
   $1+r = 1.073$
    
   r= 0.073 = 7.3% 
    


### Question 2:

After graduation you have two job offers, both for a fixed term of **3** years:

  Company **A** offers you a salary of **£65000** at the end of the first year, **£75000** at the end of the second year,and **£115000** at the end of your final year.
  
  Company **B** offers you a signing bonus of **£15000** when you start the job, and then a constant salary of **£79000** at the end of each of the three years.

By comparing the present values of the pay packages, determine which company offers the better deal if the interest rate is 3.75% and is compounded

  $\boldsymbol{(i)}$ annually,
  
  $\boldsymbol{(ii)}$ continuously.

  

### Solution:


$\boldsymbol{2_{i})}$         r = 0.00375$

   $PV(A) = \frac{65000}{1+r} + \frac{75000}{(1+r)^{2}} + \frac{115000}{(1+r)^{3}}$

   $PV(A) = £235302$

   $PV(B) = 15000+ \frac{79000}{1+r} + \frac{79000}{(1+r)^{2}} + \frac{79000}{(1+r)^{3}}$

   $PV(B) = £235276$
   

   £235302 > £235276 Therefore Company A's offer is better



$\boldsymbol{2_{ii})}$                  

   $PV(A) = \frac{65000} {e^{0.0375}} + \frac{75000}{e^{0.075}} + \frac{115000}{e^{0.1125}}$

   $PV(A) = £234952$

   $PV(B) = 15000 + \frac{79000}{e^{0.0375}} + \frac{79000}{e^{0.075}} + \frac{79000}{e^{0.1125}}$

   $PV(B) = £234978$
  

   £234978 > £234952 Therefore Company B's offer is better

   

## Spreadsheet

[02-PresentValue.xlsx](../spreadsheets/02-PresentValue.xlsx)

Change/add cash flow entries in the Cash flow column, and change the nominal interest rate and see the new NPV

Compare this NPV to the one calculated by the excel function
