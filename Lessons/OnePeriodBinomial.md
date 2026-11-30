9: The One Period Binomial Model:

To compute actual numerical prices, we must specify a mathematical model to describe how the underlying stock price moves over time.
A single period binomial model is the foundational discrete time model of a stock, over a single time step of length T, (t=0 to t = T), stock price at t= 0 implies s0 either moves up or down

Up: S_u = uS_0
Down: S_d = dS_0

alongside the risky stock, the market contains a risk free bond worth 1 pound growing deterministically, to B_T = 1/D(T) at t = T, as we are dealing with continuous rates, D(T) = e^rT.
If we are to deal with simple period compounding its 1/(1+r)

Lets create a scenario payoff matrix:

Stock / t = 0 Price / Scenario Up t = T / Scenario Down t = T
Asset / s0 /uS0 / ds0
RF Bond / 1 / 1/D(T) / 1/D(T)

For a single period binomial market to be arbitrage free, iff risk free growth sits between the up, down multipliers:

d < 1/D(T) < u
OR
d < e^rT < u  / d < 1 + r < u

Why? In a risk free bank account, £1 grows to 1/D(T). If the stock was to outperform the bank d > 1/D(T), we all borrow capital to buy the stock for a guaranteed profit. 
If the bank beat the stock in best case scenario u > 1/D(T),  everyone would short sell the stock, and deposit in the bank.
-> A bank's return must be somewhere between the best and worst possible returns, otherwise everyone would always exploit the oppourtunity.

when the condition holds:

we have (~pu, ~pd):

~pu = 1/D(T) - d/ u - d , ~pd = 1 - ~pu

we can write ~pu as (e^RT - d)/(u-d) (> 0)

Lets put this into an example for some context: a stock trades today at 80, over the next 1/2 year it will either rise by 25% or fall by 20%:
s0 = 80
T = 0.5
u = 1.25 so Su = 100
d = 0.8, so Sd = 64
Letting r = 6, continuously compounded Verify wether arbitrage free and calculate ~pu

1/D(T) = 1/D(0.5) = e^rT = e^0.06*0.5 = e^0.03 = 1.03
check if d < e^rT < u.
Since 0.8 < 1.03 <1.25, holds true implying arbitrage free

~pu = 1.03-0.8/(1.25-0.8) = 0.23/0.45 = 0.5121 = 51.21%.
~pd = 1-51.21% = 0.4879

Lets take our growth factor, eRT = 1.3 now instead of 1.03 due to monetary policy. is there an arbitrage?

since 1.3 < 1.25, inequality does not hold, meaning we will short-sell the stock immediately.
we short sell for 80 at t=0, put in bank gaining 30%.
at t = 0.5, we if it grows to 100, we buy 1 share for 100, gaining net profit of 104-100
if falls to 64, we buy at 64 1 share so 104-64 = 40 profit.

Lets look into some derivatives pricing, given we know an arbitrage free market.

Lets let a European Derivative Vu, in up pay: uS0, Vd in down pay dS0 at expiry T:

Pricing for a GENERAL European derivative: V(t = 0) =
D(T)~E*V(T)) = D(T)(~puVu+~pdVd(
We weight the 2 possible terminal payoffs by their risk neutral probabilities to find future expected pay-out, then discount to t - 0.








