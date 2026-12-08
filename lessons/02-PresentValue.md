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

  $1)    P = \sum_{i=1}^{n} \frac{a_{i}}{(1+r)^{t_{i}}}$
   
   $1000 = \frac{500}{(1+r)^2} + \frac{750}{(1+r)^4}$
    
   $u = 1+r$
    
   $1000u^4 - 500u^2 - 750 = 0$
    
   $u = 1.073$
    
   $1+r = 1.073$
    
   r= 0.073 = 7.3% 
    

**Question 2:**

After graduation you have two job offers, both for a fixed term of 3 years:

  Company A offers you a salary of £65000 at the end of the first year, £75000 at the end of the second year,and £115000 at the end of your final year.
  
  Company B offers you a signing bonus of £15000 when you start the job, and then a constant salary of £79000 at the end of each of the three years.

By comparing the present values of the pay packages, determine which company offers the better deal if the interest rate is and is compounded

  (i) annually,
  
  (ii) continuously.

  

**Solution:**


$2_{i})         r = 0.00375$

   $PV(A) = \frac{65000}{1+r} + \frac{75000}{(1+r)^{2}} + \frac{115000}{(1+r)^{3}}$

   $PV(A) = £235302$

   $PV(B) = 15000+ \frac{79000}{1+r} + \frac{79000}{(1+r)^{2}} + \frac{79000}{(1+r)^{3}}$

   $PV(B) = £235276$
   

   £235302 > £235276 Therefore Company A's offer is better



$2_{ii})$                  

   $PV(A) = \frac{65000}{e^{0.0375}} + \frac{75000}{e^{0.0375*2}} + \frac{115000}{e^{0.0375*3}}$

   $PV(A) = £234952$

   $PV(B) = 15000+ \frac{79000}{e^{0.0375}} + \frac{79000}{e^{0.0375*2}} + \frac{79000}{e^{0.0375*3}}$

   $PV(B) = £234978$
  

   £234978 > £234952 Therefore Company B's offer is better

   

## Spreadsheet

[01-InterestRates.xlsx](../spreadsheets/01-InterestRates.xlsx): what it
does, which cells to change and what to look at.
