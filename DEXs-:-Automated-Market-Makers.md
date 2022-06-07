# Traditional Market Maker
Market makers are essentially liquidity providers. In trading, liquidity refers to how quickly and seamlessly an asset can be bought or sold. Let us understand this with an example. Suppose trader A wants to buy one bitcoin. The centralized exchange that oversees the trade provides an automated system to find a seller, trader B, who is willing to sell a bitcoin at the rate quoted by trader A. Here, the exchange is acting as a middleman. But what if no traders are selling a bitcoin that matches trader A's buy order? In this scenario, the liquidity of the asset (in this example, bitcoin) is low. This means that there is less trading activity of the asset, and it is harder to buy or sell it.
This is where the centralized exchange needs market makers. Certain financial institutions or professional traders provide liquidity by creating multiple buy/sell orders to match the orders of retail investors. The entity that provides the liquidity becomes the market maker.

# Automated Market Makers
An automated market maker (AMM) is just a market participant that's a bot that makes sure there are always some outcome tokens for every outcome in its inventory and that there is always a price that can be offered for an outcome token. As long as the AMM is active, traders can buy and sell outcome tokens for a prediction market, and the AMM will aggregate the trade data to produce estimates for the odds of outcomes.

## Mechanism for AMM
### 1. Constant Product Market Maker (CPMM)
The [CPMM](https://github.com/runtimeverification/verified-smart-contracts/blob/uniswap/uniswap/x-y-k.pdf) is a newer market maker using the same mechanism as Uniswap and Balancer pools. It is also known as the fixed product market maker (FPMM). It was originally designed for the more general use case of swapping tokens but has been tailored for the prediction market use case in my contract implementation.

For CPMM, the formula for the invariant is

``invariant = product(numOutcomeTokensInInventoryForOutcome for every outcome)``

#### Buy
{WIP}
#### Sell
{WIP}
### 2. Logarithmic Market Scoring Rule (LMSR) Market Maker
The [LMSR market maker](http://mason.gmu.edu/~rhanson/mktscore.pdf), originally described by Robin Hanson, has a rich academic history. It is a market maker designed specifically for the prediction market use case, and its properties have been well researched.

For LMSR, the formula for the invariant is
``invariant = sum(numOutcomes^(-numOutcomeTokensInInventoryForOutcome / funding) for every outcome)``

#### Buy
{WIP}
#### Sell
{WIP}
