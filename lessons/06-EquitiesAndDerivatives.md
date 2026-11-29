6: Equities and Derivatives

Context:

As their name suggests, with fixed income securities, future cash flows are contractually pre-determined.
This is not the case for equities and derivatives

Shares: Represent fractional ownership of a corporation, having  X total shares, if you own 1 share you own 1/x of companies equity. 
Market Capitalisation: X * s_o, share count multiplied by share price 

Dividends: you get a percentage of profits given your share in the company, which we assume is zero for simplicity.

Derivatives: Financial contract between at least 2 parties whose price is derived from the future price of an underlying asset. Derivatives can be used to hedge against exposure, or market speculation.

Our assumptions to ensure our mathematics work:
Zero friction & Divisibility: We can buy/sell shares (including fractinoal) with no transaction fees/tax/spreads.
Short Selling: Investors who believe a share is overpriced can borrow a share from a broker to sell today at s0, making an obligation to buy back at T.

Y has 400,000,000 shares at 18.50 each share price.
Total market cap is 400,000,000*18.5 = 7,400,000,000
What ownership is 2500 shares? 2500/400000000 = 0.000625%.

A fund believes Y is over values, and short-sells 2000 shares at sO=18.5
Describe its financial positions:
t = 0: Fund receives  2000(18.5) = £37000, but owes 2000 shares
Share price drops to 14.2: Fund buys shares: 14.2*2000 making 30000-28400 = 8600 profit. BUT alternative scenario:
Share price increases to 21.
Fund buys 2000(21) = 42000; 37000-42000 = -5000 profit.

Forward contracts:

An agreement at t=0: 
Party A: sells N units of an asset at maturity T, at a pre-agreed price K per unit.
Party B: commits to buy N units at maturity T for K per unit.

Forwards vs Futures: Both lock in a future transaction price, but forwards are more customised negotiated directly between a bank and corporate client. Futures are more standardised contracts, often with fixed sizes and expiry dates.

A fair, no arbitrage forward price is calculated by:

F_t = S_0/D(T) 

= S0(1+r)^T OR S0e^rT dependent on annual or continuous compounding

A bank can enter a forward contract with zero risk, selling N shares at K = F_T = S0/D(T)
at t = 0:
sign the contract, delivering N shares at T in exchange for N*F_T then borrow N(S0) shares to buy N shares in spot market, and have a net cash of zero:
as: NS0 - nS0 = 0
at T = T: deliver N shares, collect payment N(F_t)
repay loan: Ns0/D(T)
NFt-Ns0/D(T) = 0 as F_t = So/D(T)
However, in reality banks set K = F_t +- margin at a risk free rate.

Looking at payoffs: At market expiry: S_T, contracted price K
Long Foward (buyer): Payoff(S_T) = N(S_t - K)
Short Forward (seller): Payoff(S_T) = N(K - S_T)

We buy N = 500T of copper in 6 months, T = 0.5 Current spot price is 6800 per tonne, s0. R = 0.04 continuously compounded.

D(0.5) = e^-0.04(0.5) e^-0.02= 0.98
F_0.5 = 6800e^0.02 = 6937.37

Bank adds spread of 42.63 per tonne, quoting forward price of 6980 per tonne.
What is the banks profit Risk free?
t = 0
500(6800) = 3,400,000 at 4% interest.

t = T = 0.5:
banks delivers copper, for 500(6980) = 3,490,000, repays loan: 3,400,000e^0.02. = 3468000

profit of:
3,490,000 - 3,468,000 .

Lets look at the Manufacturers payoff at T = 0.5
Let copper's price increase, meaning that as they agreed to pay [for copper] at lets say 7400 instead of 6980, they will generate 500(7400-6980) = 210,000 profit.
alternatively, price could drop to 6500, per tonne. losing the difference 500(6500-6980) = -240k profit.

Forwards force buyers to overpay if they do not correctly predict the future, however an option will solve this, giving the buyer the right but not the obligation to buy or sell an asset at a strike price, before the expiry date T.

Options give an asymmetric privilege for the buyer, not having to transact at a loss but they pay a premium price to the seller, just like insurance.
Some options include: European Call: Right to buy asset for K at T, or Put. Right to sell Asset K at T.
American Call and Puts: Right to buy OR Sell K at any time up to and including T.

Useful: CALL OPTIONS
At expiry the call option holder will ignore the contract if S_t < K, and buy the asset for the market price, St < K.
S_t > K, they use the contract, saving S_t - K.

Useful: PUT OPTIONS.
S_t < K they use the option to sell the asset for K, instead of S_t saving S_t - K
S_T > K they will ignore the contract, sell the asset for K instead of S_t.

HS Hockey stick function: x+ = 0 if x <= 0, or x if x > 0 

Lets do an example:

Shares in company Y trade at s0 = 80, and the 4 month discount factor is 0.9835. 
S0 = 80, T = 1/3, D(1/3) = 0.9835

Lets compare 3 month positions on 1 share:
Long forward: K + f1/3 = so/D(T) = 80/0.9835 = 81.34
Long European Call: K = 85, C = 4.5
Long European Put: K = 85, P = 7.8

Lets look at the terminal payoffs after 3 months.

Lets let S_t price of shares increase to 96
Our long forward: 96- 81.34 = 14.66
Call: (96-85)+ = 11-4.5 = 6.5
Put (85-96)+ = 0 - 7.8 = -7.8 LOSS

What if our prices of shares at s_t decreased to 70
Long forward: 70-81.34 = -11.34
Call: (70-85)+ = 0-4.5 = -4.5 LOSS
Put (85-70)+ = 15 - 7.8 = 7.2.

Principles of model-independent pricing:

To calculate fair premium call or put options prices, we may need to look at binomial or black scholes models, however the no-arbitgrade principle enfornces relationships between instruments that holds for wahtever model due to model-independent results.

Call-put parity:

For a European Call C(K,T) or Putt P(K,T) written on the same stock paying strike K at expiry T:
C(K,T) - P(K,T) = s0 - D(T)*K
re-arrange: P(K,T)+s0 = C(K,T) + D(T)*K

Buying a call then selling the put at K guarrantees at T you will gain K no matter S_T, (S>K we use call), ST<K the put buyer will force to to buy at K.
This becomes identical to a forward contract at delivery price K, so strike K instead of F_T is worth the discounted price difference

So: Knowing the price of a european call, the call-put parity gives you the price of the corresponding put & vice versa) without any option priciing model.

American options will always cost as much as european options, because the american holder can wait until expiry T to excericse the option, whilst also with the option to excierse it early.

In mathematical language: A non dividend paying share under positive interest rates r > 0, it is never optimal to excerise an american call option early: C_AM = C_EU

Because excerisesing aerly hands over the strike price K at t < T, and you lose risk free interest you would earn on K between t, T. Keeping the call alive preserves your ability to walk away with no payoff if stock collapses.

Lets do an example:

A non dividend paying stock trades at s0 = 50, continuously compounding r = 0.06, on the exchange, 6 month options with strike K  = 52 are quoted at:
Call C: 3.2
Put P: 4.1

Finding the price of the discounted strike:
D(0.5)*K = e^-0.06(*0.5) [E^-rt] * 52 = 50.46
Use P + s0 = C + D(0.5)K
LHS 4.1 + 50 = 54 [Put + Share]
RHS 3.2+50.46 = 53.66 [Call + cash]
as LHS =! RHS, portfolio A would be overpriced, by 0.44 relative to B.

Our strategy: sell A, buy B.

We: sell 1 share, sell 1 put
then buy 1 call, deposit the money in the bank
so:
at t = 0: 50 + 4 = 54, then minus the call and deposit
54 - 3.2 - 50.46 = 0.44 per share profit.

if at T = 0.5 , S_0.5 strike price increases to 60 > K, our deposit grows to 52, however we use our call to buy a share for -52, then return to close position to break even.
If price decreases to 45 < K, our call is worthless, the buyer of put exercises it so we lose 52, paid using bank deposit and we break even.





