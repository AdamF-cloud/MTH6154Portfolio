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

Lets look at European Call options: 
Vu = (us0-K)+, Vd = (ds0 - K)+

lets plug this into for Vu, Vd in our general pricing for a European Derivative:
(x)+ = max(x,0)
C = D(T)((uSo-K)+ (1/D(T)-d)/(u-d) + (dso - K)+(u-1/D(T)/(u-d)))

If the strike price is lower than both stock prices, K <= dS0
both up and down state > 0 so you always execute the option:
simplifies to C = s0 - KD(T)

If the strike price is between the possible prices: ds0 < K < us0
you either exercise option if price goes up, if down you do not, so vd = 0 
simplifies to C = D(T)~pu(Us0-K) = D(T)(uSo-K)+ (1/D(T)-d)/(u-d)

if strike price K is greater than both us0, ds0, K >= us0
you do not use the option, as buying the strike price
us0 - K <= 0
ds0 - k < 0
So: Vu, Vd = 0 implies C = 0 

What about European Put Options:

P = D(T)((K-s0)=(1/D(T)-d/(u-d) + (K-ds0)+(u-1/D(T)/(u-d)))

Lets put all this information into an example:

Shares today pay 50, non dividend. over 3 months, share either increases by 20% to 60, or decreases by 20 to 40. risks free rate, periodic is 4%. 
s0 = 50, T = 0.25 u = 1.2 Su = 60, d = 0.8, Sd = 40, r = 0.04, 1/D(T)= 1/1+r = 1/1.04 -> D(T) = 1.04

Show that no arbitrage oppourtunity exists and find ~pu, ~pd:
0.8 < 1.04 < 1.2,
~pu =  (!.04 - 0.8)/(1.2-0.8) = 0.6
~pd = 1- ~pu = 0.4

Calculate C, the fair price of a European Call Option, K = 48 strike price
Cu = (60-48)+ = 12
Cd= (40-48)+ = 0
Finding risk neutral expectation:
E(C) = D(T)(~puCu + ~pdCd) = (1/1.04)(0.6*12 + 0) = 6.92

Looking at Put Prices:
Pu = (48-60)+ = 0
Pd = (48-40)+ - 8
E(P) = D(T)(~puPu + ~pdPd) = 1/1.04(0.6(0) + 0.4(0.8)) = 3.08

Use Call-Put Parity: P = C - s0 +KD(T)

3.08 should equal 6.9 - 50 + 48/1.04 = 3.08 yes

American Call Options:
Remember, the difference allows the holder to immediately exercise at t = 0, or hold until expiry.

V_am(t=0) = max(excercise value at t = 0, D(T)E(V(T)))
Our strategy: Exercise at t = 0 iff exercise value exceeds European continuation value.

What is the market risk of unhedged options & delta hedging?

If a bank sells its derivatives at fair price, V(0), and deposits premiums into a bank account. at T, accumulated cash V(0)/D(T) could exceed payoffs in 1 scenario, but in the other they may not and fall short inflicting a loss.

A replicating portfolio of delta = Ψshares, $\Phi$ units of cash,
to match terminal value of the derivatives payoff Vu, Vd to cover in both future scenarios.

To replicate a derivative paying Vu at Su =us0, Vd = Sd = ds0, the replicating portfolio of (Ψ,phi) at t = 0:

delta = (Vu-Vd)/(us0 - ds0), phi = D(T)((uVd-dVu)/(u-d)) = V(0) - deltaS0

What does this mean?
Firstly, delta is the change in  option payoff divided by the change in price, so how sensitive the option is to movement in stock price
For a call option, Vu>=Vd, to hedge a sold call, the bank must buy delta shares (and borrow cash phi<0)
For a put option, Vu<=Vd) Delta < 0 so the bank short sells delta shares then puts the deposits in a bank, phi > 0
Because the replicating portfolios at t = 0 is: deltas0 + phi = V(0), the banks net position is guaranteed to be 0 in both states.

From our last example: s0 = 50, T = 0.25 u = 1.2 Su = 60, d = 0.8, Sd = 40, r = 0.04, 1/D(T)= 1/1+r = 1/1.04 -> D(T) = 1.04
A bank sells 10000 call options with the same strike price K = 48, at fair price P = 3.076 per option.
collecting 30769 total premium.

Compute the unhedged position at t = 4 (remember r = 4%) in both scenarios.
premium 30799*1.04 = 32000
Up scenario:
Su = 60, put options expire Pu = 0, so profit of 32k
Down scenario:
Sd = 40, Each put pays 8, costing 10000(8) = 80000
32000-80000 = 48000

Lets calculate a replicating portfolio (delta, phi) per option, and specify the shares we short sell, our cash deposits/loans at t = 0 to hedge all sold puts.
So:
Pu = 0, Pd = 8, Su = 60, Sd = 40.
delta = (pu-pd)/(su-sd)= (0-8)/(60-40) = -8/20 = -0.4 shares per option.
phi = P - delta(s0) = 3.07 - (-0.4)(50) = 3.07+20 = 23.07

Scale:
4000 shares at 50,generating 200000 in cash
sum 23070 + 200000 = 230769 in risk free account 4%.

Settlement at t = T? 230769 * 1.04 = 240000

Create a table of scenario payoffs situations:

t = t / scenario up / scenario down
maturing of deposit / +240 / + 240
close short position of 4000 shares / -4000(60) = -240000 / -4000(40) = -160000
settle 10000 sold puts / -10000*0 = 0 / -10000(8) = -80000
net position / 0 / 0 

By hedging we eliminate downside risk.















