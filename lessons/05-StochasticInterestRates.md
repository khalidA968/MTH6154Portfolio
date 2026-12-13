
# 5. Stochastic Interest Rates

[Back to contents](../README.md)

## Summary



### Spot Rates

$\textbf{Spot Rates}$ are the  "effective rates" of term dependent interest rates

$(1+s_{T})^T = (1+r_{T})T$

solving for $s_{T}$ will result in the spot rate curve



### Forward Rate Agreement (FRA)}

A FRA is a contract between two times, $n_{1}$ and $n_{2}$, where a party agrees to place the principle in a loan/deposit with an $r_{\text{eff}}$ of $f$ for the full duration.

A principle $P$ at time $n_{1}$ will be worth $P(1+f)^{n_{2} - n_{1}}$ at time $n_{2}$.

After signing the agreement the party must deposit the money and fair $f$ is determined using today's spot rate:

$(1+f_{n_{1},n_{2}})^{n_{2} - n_{1}} = \frac{(1+s_{n_{2}})^{n_{2}}}    {(1+s_{n_{1}})^{n_{1}}}$



### Continuously Compounded Rates

Consider future time $t$, let $R(t, t + \Delta T)$ be the continuously compounded rate for deposit valid at time t and maturing at time t + $\Delta T$

An investment $P$ would then grow to $Pe^{R(t,t + \Delta T)\Delta T}$

We can model this using a normal random variable $R(t, t + \Delta T) ~ N(\mu,\sigma^{2})$

$\mu =$ expected interest rate

$\sigma =$ standard deviation of the interest rate


### Lognormal Distribution

A lognormal random variable is the exponential of a normal random variable:

$X \sim \text{Lognormal}(\mu,\sigma^{2})  = e^{Y} \text{ where } Y \sim N(\mu,\sigma^{2})$

It is always positive and is used to model stock prices and interest rates

Note: $E(X) \neq e^{E(Y)} $

**Proposition 1**:

if X is $\text{Lognormal}(\mu,\sigma^{2})$ then:

$E(X) = e^{(\mu + \frac{\sigma^{2})}{2}}$


**Proposition 2**:


$\text{Var}(X) = e^{2\mu + \sigma^{2}} (e^{\sigma^2}-1)$


**Proposition 3**:

if $`X_{1} \sim \text{Lognormal}(\mu_{1},\sigma_{1}^{2})  \cdots X_{n} \sim \text{Lognormal}(\mu_{n},\sigma_{n}^{2})`$ are independent then:


$`X_{1}....X_{n} \sim \text{Lognormal}(\mu_{1}+......+\mu_{n},\sigma^{2}_{1}+......\sigma^{2}_{n})`$


### Rolling deposits

**Assumptions**:

- $1$) Continuously compounded interest rate between $i$ and $i+1$ denoted $R(i,i+1)$
- $2$) $R(1,2),.....,R(n-1,n)$ are normal
- $3$) $R(1,2),.....,R(n-1,n)$ are independent (unrealistic as interest rates tend to affect one another)
- $4$) $R(1,2),.....,R(n-1,n)$ are identically distributed (unrealistic as the greater uncertainty in a later date's rate will affect the distribution)


$R(0,1)$ is the rate set by the banks for a 1 year deposit and so is a number not a R.V. The rest $R_{2},......,R_{n}$ are iid random variables $N \sim (\mu,\sigma^{2})$


**Proposition**:

Cash deposited at time $n$ is equal to:

$P_{n} = Pe^{R_{1}}(e^{R_{2} + R_{3} + ....... + R_{n}})$

Note: $R(1)$ is separated as it is known at time 0

Furthermore, the latter half of the equation follows a lognormal distribution:

$(e^{R_{2} + R_{3} + ....... + R_{n}}) \sim \text{Lognormal}((n-1)\mu,(n-1)\sigma^{2})$

This equation excluding the $\sigma$ term can be used as a measure for the expected value of a deposit as $\mu$ is expected interest rate.





## My example

The interest rate applicable in one year’s time for a one year deposit is modelled by the random variable

R  = **3%** with probability **0.3** , **3.5%** with probability **0.7**

The inerest rate for a one year deposit is the following:

R  = 5% with probability 0.6 , 8% with probability 0.4

Suppose the amount deposited for 1 year is £500 and the interest rate is continuously compounded so that the principle grows by $e^R$ 

Calculate the Expected Value of the principle after 1 year

interest rate is continuously compounded with the principle growing

### Solution

First we need to calculate the expected value of the interest rate R before we find out how much the principle grows to:


E(R) = (first probability)(associated interest rate) + (second probability)(associated interest rate)

$E(R) = (0.6)(0.05) + (0.4)(0.08) = 0.03 + 0.032 = 0.062 =$ 6.2% 

Then we multiply the principle by its growth factor:

$500 * e^{0.062} = 531.98

Therefore the expected value of the principle after the one year deposit is £531.98


## Solved exercises


### Question 1:

The interest rate applicable in one year’s time for a one year deposit is modelled by the random variable

R  = **3%** with probability **0.3** , **3.5%** with probability **0.7**

You place a deposit of in a year’s time for one year. Find how much money you will have at the end of the deposit term, and its expected value, under each of the following conventions:

- $\boldsymbol{(a)}$   is the continuously compounded rate, so that cash grows by a factor of $e^R$
- $\boldsymbol{(b)}$   is the effective (spot) rate, so that cash grows by a factor of $(1+R)$
  

### Solution:


$\boldsymbol{1a)}$

$E(Pe^{R}) = Pe^{0.03}(0.3) + Pe^{0.035}(0.7) = 0.3091P + 0.7249P = 1.03407P$

$\boldsymbol{1b)}$

(1+R) = 1.03 with probability 0.3, 1.035 with probability 0.7

P(1+R) = 1.03P with probability 0.3, 1.035P with probability 0.7

$E(P(1+R) = 1.03P(0.3) + 1.035P(0.7) = 1.0335P$


### Question 2:

Take the same random interest rate as in Exercise 1,
and treat it as a continuously compounded annual rate, so that over one year a deposit grows by the factor .

 - $\boldsymbol{(a)}$   Find the expected rate $E(R)$
 - $\boldsymbol{(b)}$   Find $e^{E(R)}$, the growth factor of your deposit using the expected rate.
 - $\boldsymbol{(c)}$   Find $e^{E(R)}$, the expected growth factor.
 - $\boldsymbol{(d)}$  Should $E(e^R)$ $not be the same as $e^{E(R)}$?
  

### Solution:

$\boldsymbol{2a)}$

$E(R) = 0.03 * 0.3 + 0.035*0.7 = 0.035 = 3.35%$


$\boldsymbol{2b)}$

$e^{E(R)} = e^{0.0335} = 1.03406744$


$\boldsymbol{2c)}$

E(e^{R}) = 0.3e^{0.03} + 0.7e^{0.035} = 1.034070

$\boldsymbol{2d)}$

No because $e$ is not a linear function.


## Spreadsheet

[05-StochasticInterestRates.xlsx](../spreadsheets/05-StochasticInterestRates.xlsx)

Change any of the following:

- Principle
- Starting Interest Rate
- Expected Interest Rate
- Final Time in years
- Standard Deviation

See how the Histogram updates


