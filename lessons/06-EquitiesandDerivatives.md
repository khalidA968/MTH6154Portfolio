# 6. Equities and Derivatives

[Back to contents](../README.md)

## Summary

### Forward Contract

A Forward contract with maturity T and forward price (agreed upon future price) K is a contract whereby:

Party A commits to selling N shares at K per share to party B

Party B commits to buying N shares at K per share from party A

Note: sometimes selling N shares is written as buying -N shares

**Futures vs Forwards**


Futures are freely traded on an exchange with certain standardised dates rather than being strictly between two parties with over the counter (OTC) contracts.


### Fair Forward Price

With $S_{0}$ being the current price of a stock and D(T) being the discount factor to time T. Then the fair forward price is defined as:

$F_{T} = \frac{S_{0}}{D(T)}$

Assuming that the stock pays no dividends

**Theorem**:

A bank can enter a forward contract to buy N shares for K without any risk if the fair forward price $F_{T}$ = K


### Payoffs of a forward

From the perspective of someone buying, the forward has value if the maturity price $S_{T} > K$. This is because they save $S_{T} - K$ by having the forward. Therefore:

Payoff($S_{T}$) = $N(S_{T} - K)$


[Buyer Forward Payoff Image](/Images/BuyerForwardPayoff.png)


The reverse is true for the counterparty selling, the forward has value if the maturity price $S_{T} < K$. This is because they gain $K- S_{T}$ by having the forward and forcing a sale at a higher price than market. Therefore


Payoff($S_{T}$) = $N(K- S_{T})$


[Seller Forward Payoff Image](/Images/SellerForwardPayoff.png)


### Options

An option differs from a forward contract in that it gives the right to buy/sell an asset at a given date, not the obligation to do so

This means that a part can exercise an option only if it benefits them and throw it away otherwise

A call option is an option that gives the right to buy the asset at strike price K, at a maturity date T

A pull option is an option that gives the right to sell the asset at strike price K, at a maturity date T

In the perspective of someone with a call option:

If $S_{T} > K$ the option is used to save $S_{T} - K$

If $S_{T} < K$ the option is not used and the person will buy at the market price instead.


[Call Option Payoff Image](/Images/CallOptionPayoff.png)


In the perspective of someone with a pull option:

Under similar logic as stated earlier their payoff graph looks like:


[Put Option Payoff Image](/Images/PutOptionPayoff.png)


Notation:

$(S_{T} - K)^{+} = (S_{T} - K)$ if it is positive and 0 otherwise.


### Put-Call Parity

Let C(K,T) be the price of a european call option  that has a strike price K and maturity T, and let P(K,T) be the price of a european pull option under the same conditions.

$C(K,T) - P(K,T) = S_{0} - D(T)K$


### American and European options

A European option is an option that can only be exercised on the expiry date

An American option is an option that can be exercised on or before the expiry date

**Theorem**:

It is never optimal to early exercise an american call option

As a result of this $P(\text{American Call Option}) = P(\text{European Call Option})$

## My example

Suppose you bought a call option at strike price K = £50 per share for 20 shares. What would be the payoff if the share price at maturity was:

- $(i) S_{T} = 80$
- $(ii) S_{T} = 20$

### Solution

$(i)$ Since the share price is greater than the strike price, the buyer is happy because they can buy their shares at a cheaper price than the market through their call option.

The amount saved would be equal to:

$N(S_{T}-K) = 20(80-50) = 20(30) = 600$

Thus they would save £600 by using their call option

$(ii)$ 

In this scenario the share price is lower than the strike price. This means it would be cheaper to buy directly from the market than buying using the call option. However as it is an option not a forward, the buyer has the right but not the obligation to buy the shares. Thus the buyer would throw their option away and buy directly from the market

This means they would payoff 0 from having the option (excluding option cost)









## Solved exercises


### Question 1:

Explain briefly what is meant by:

  $\boldsymbol{(a)}$  A forward contract.

  $\boldsymbol{(b)}$  A European call option.

  $\boldsymbol{(c)}$  An American put option.
  

### Solution:

$\boldsymbol{1a)}$ A forward contract is a contract with maturity T and forward price K between two parties where:

Party A commits to buying N shares at K per share from party B

Party B commits to selling N shares at K per share to party A

$\boldsymbol{1b)}$ A European call option is an option that gives the owner the right to buy an asset at the strike price and allows them to buy it on the expiry date

$\boldsymbol{1c)}$ An American put option is an option that gives the owner the right to sell an asset at the strike price and allows them to sell it at any time up to and including the expiry date



### Question 3:

Write down an expression of ‘put-call parity’ if interest is continuously-compounded.
  

### Solution:

Put-call parity: 

P(K,T) and C(K,T) = price of put and call european options, K = strike price, $S_{0}$ = current share price, and T = maturity date

$C(K,T) - P(K,T) = S_{0} - D(T)K$

since it is continuously compounded

$D(T) = e^{-rT}$

Therefore:
$C - P = S_{0} - Ke^{-rT}$


## Spreadsheet

[06-EquitiesandDerivatives.xlsx](../spreadsheets/06-EquitiesandDerivatives.xlsx)

Change any of the following:

- Starting Price
- Strike Price
- Number of Shares

Watch the data and the payoff graphs update


