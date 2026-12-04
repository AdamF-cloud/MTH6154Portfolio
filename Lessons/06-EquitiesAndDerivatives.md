6: Equities and Derivatives

Context:

With fixed income securities, future cash flows are pre-determined, and fixed by a contract
This is not the case for equities and derivatives, where valuations are able to fluctuate, certain prices are not guarranteed.

Shares: Certain shares can ownership of a corporation, having $X$ total shares, if you own 1 share you own $1/X$ of companies equity. Some shares also contribute to board/voting writes. 
Market Capitalisation: $X \times S_0$, share count multiplied by share price 

Dividends: you get a percentage of profits given your share in the company, which we assume is zero for simplicity.

Derivatives: Financial contract between at least 2 parties whose price is derived from the future price of an underlying asset. Derivatives can be used to hedge against exposure, or market speculation.

Our assumptions to ensure our mathematics work:
Zero friction & Divisibility: We can buy/sell shares (including fractinoal) with no transaction fees/tax/spreads.
Short Selling: Investors who believe a share is overpriced can borrow a share from a broker to sell today at $S_0$, making an obligation to buy back at $T$.

$Y$ has 400,000,000 shares at 18.50 each share price.
Total market cap is $400,000,000 \times 18.5 = 7,400,000,000$
What ownership is 2500 shares? $\frac{2500}{400000000} = 0.000625\%$.

A fund believes $Y$ is over values, and short-sells 2000 shares at $S_0 = 18.5$
Describe its financial positions:
$t = 0$: Fund receives $2000(18.5) = £37000$, but owes 2000 shares
Share price drops to 14.2: Fund buys shares: $14.2 \times 2000 = 28400$ making $37000 - 28400 = 8600$ profit. BUT alternative scenario:
Share price increases to 21.
Fund buys $2000(21) = 42000$; $37000 - 42000 = -5000$ profit.

Forward contracts:

An agreement at $t = 0$: 
Party A: sells $N$ units of an asset at maturity $T$, at a pre-agreed price $K$ per unit.
Party B: commits to buy $N$ units at maturity $T$ for $K$ per unit.

Forwards vs Futures: Both will guarantee a future transaction price, but forwards are more customised negotiated directly between a bank and corporate client. Futures are more standardised contracts, often with fixed sizes and expiry dates.

A fair, no arbitrage forward price is calculated by:

$$F_T = \frac{S_0}{D(T)}$$

$$= S_0(1+r)^T \quad \text{or} \quad S_0e^{rT}$$

dependent on annual or continuous compounding

A bank can enter a forward contract with zero risk, selling $N$ shares at $K = F_T = \frac{S_0}{D(T)}$
at $t = 0$:
sign the contract, delivering $N$ shares at $T$ in exchange for $N \cdot F_T$ then borrow $N(S_0)$ cash to buy $N$ shares in spot market, and have a net cash of zero:
as: $N S_0 - N S_0 = 0$
at $t = T$: deliver $N$ shares, collect payment $N(F_T)$
repay loan: $\frac{N S_0}{D(T)}$

$$N F_T - \frac{N S_0}{D(T)} = 0 \quad \text{as} \quad F_T = \frac{S_0}{D(T)}$$

However, in reality banks set $K = F_T \pm \text{margin}$ at a risk free rate.

Looking at payoffs: At market expiry: $S_T$, contracted price $K$
Long Foward (buyer): $\text{Payoff}(S_T) = N(S_T - K)$
Short Forward (seller): $\text{Payoff}(S_T) = N(K - S_T)$

We buy $N = 500\text{T}$ of copper in 6 months, $T = 0.5$. Current spot price is 6800 per tonne, $S_0$. $r = 0.04$ continuously compounded.

$$D(0.5) = e^{-0.04(0.5)} = e^{-0.02} = 0.98$$

$$F_{0.5} = 6800e^{0.02} = 6937.37$$

Bank adds spread of 42.63 per tonne, quoting forward price of 6980 per tonne.
What is the banks profit Risk free?
$t = 0$
$500(6800) = 3,400,000$ at 4% interest.

$t = T = 0.5$:
banks delivers copper, for $500(6980) = 3,490,000$, repays loan: $3,400,000e^{0.02} = 3,468,000$

profit of:
$3,490,000 - 3,468,000$.

Lets look at the Manufacturers payoff at $T = 0.5$
Let copper's price increase, meaning that as they agreed to pay [for copper] at lets say 7400 instead of 6980, they will generate $500(7400 - 6980) = 210,000$ profit.
alternatively, price could drop to 6500, per tonne. losing the difference $500(6500 - 6980) = -240\text{k}$ profit.

Forwards force buyers to overpay if they do not correctly predict the future, however an option will solve this, giving the buyer the right but not the obligation to buy or sell an asset at a strike price, before the expiry date $T$.

Options give an asymmetric privilege for the buyer, not having to transact at a loss but they pay a premium price to the seller, just like insurance.
Some options include: European Call: Right to buy asset for $K$ at $T$, or Put. Right to sell Asset $K$ at $T$.
American Call and Puts: Right to buy OR Sell $K$ at any time up to and including $T$.

Useful: CALL OPTIONS
At expiry the call option holder will ignore the contract if $S_T < K$, and buy the asset for the market price, $S_T < K$.
$S_T > K$, they use the contract, saving $S_T - K$.

Useful: PUT OPTIONS.
$S_T < K$ they use the option to sell the asset for $K$, instead of $S_T$ saving $K - S_T$
$S_T > K$ they will ignore the contract, sell the asset for $S_T$ instead of $K$.

HS Hockey stick function: 

$$x^+ = \begin{cases} 0 & \text{if } x \le 0 \\ x & \text{if } x > 0 \end{cases}$$

Lets do an example:

Shares in company $Y$ trade at $S_0 = 80$, and the 4 month discount factor is 0.9835. 
$S_0 = 80$, $T = \frac{1}{3}$, $D\left(\frac{1}{3}\right) = 0.9835$

Lets compare 4 month positions on 1 share:
Long forward: $K = F_{1/3} = \frac{S_0}{D(T)} = \frac{80}{0.9835} = 81.34$
Long European Call: $K = 85$, $C = 4.5$
Long European Put: $K = 85$, $P = 7.8$

Lets look at the terminal payoffs after 4 months.

Lets let $S_T$ price of shares increase to 96
Our long forward: $96 - 81.34 = 14.66$
Call: $(96 - 85)^+ - 4.5 = 11 - 4.5 = 6.5$
Put: $(85 - 96)^+ - 7.8 = 0 - 7.8 = -7.8$ LOSS

What if our prices of shares at $S_T$ decreased to 70
Long forward: $70 - 81.34 = -11.34$
Call: $(70 - 85)^+ - 4.5 = 0 - 4.5 = -4.5$ LOSS
Put: $(85 - 70)^+ - 7.8 = 15 - 7.8 = 7.2$.

Principles of model-independent pricing:

To calculate fair premium call or put options prices, we may need to look at binomial or black scholes models, however the no-arbitgrade principle enfornces relationships between instruments that holds for wahtever model due to model-independent results.

Call-put parity:

For a European Call $C(K,T)$ or Putt $P(K,T)$ written on the same stock paying strike $K$ at expiry $T$:

$$C(K,T) - P(K,T) = S_0 - D(T)K$$

re-arrange: 

$$P(K,T) + S_0 = C(K,T) + D(T)K$$

Buying a call then selling the put at $K$ guarrantees at $T$ you will gain $K$ no matter $S_T$, ($S_T > K$ we use call), $S_T < K$ the put buyer will force to to buy at $K$.
This becomes identical to a forward contract at delivery price $K$, so strike $K$ instead of $F_T$ is worth the discounted price difference

So: Knowing the price of a european call, the call-put parity gives you the price of the corresponding put & vice versa) without any option priciing model.

American options will always cost as much as european options, because the american holder can wait until expiry $T$ to excericse the option, whilst also with the option to excierse it early.

In mathematical language: A non dividend paying share under positive interest rates $r > 0$, it is never optimal to excerise an american call option early: $C_{\text{AM}} = C_{\text{EU}}$

Because excerisesing aerly hands over the strike price $K$ at $t < T$, and you lose risk free interest you would earn on $K$ between $t, T$. Keeping the call alive preserves your ability to walk away with no payoff if stock collapses.

Lets do an example:

A non dividend paying stock trades at $S_0 = 50$, continuously compounding $r = 0.06$, on the exchange, 6 month options with strike $K = 52$ are quoted at:
Call $C$: 3.2
Put $P$: 4.1

Finding the price of the discounted strike:

$$D(0.5)K = e^{-0.06(0.5)} \times 52 = 50.46$$

Use $P + S_0 = C + D(0.5)K$
LHS: $4.1 + 50 = 54.1$ [Put + Share]
RHS: $3.2 + 50.46 = 53.66$ [Call + cash]
as $\text{LHS} \neq \text{RHS}$, portfolio A would be overpriced, by 0.44 relative to B.

Our strategy: sell A, buy B.

We: sell 1 share, sell 1 put
then buy 1 call, deposit the money in the bank
so:
at $t = 0$: $50 + 4.1 = 54.1$, then minus the call and deposit
$54.1 - 3.2 - 50.46 = 0.44$ per share profit.

if at $T = 0.5$, $S_{0.5}$ strike price increases to $60 > K$, our deposit grows to 52, however we use our call to buy a share for $-52$, then return to close position to break even.
If price decreases to $45 < K$, our call is worthless, the buyer of put exercises it so we lose 52, paid using bank deposit and we break even.

Looking at 2 solved solutions:
<img width="882" height="287" alt="image" src="https://github.com/user-attachments/assets/c0af3c3c-c19e-4a4f-986c-a298f9dde9a0" />

Question 2:
A:

$$\text{Payoff}(S_T) = N(S_T - K)^+$$

$N = 3$, $K = 40$

$$\text{Payoff}(S_T) = 3(S_T - 40)^+$$

using properties $x^+ = \max(x, 0)$
If $S_T \le 40$, $\text{Payoff} = 0$ as $S_T - 40 \le 0$
$S_T > 40$, $= 3(S_T - 40)$ 

So 

$$\text{Payoff}(S_T) = \begin{cases} 0 & \text{if } S_T \le 40 \\ 3(S_T - 40) & \text{if } S_T > 40 \end{cases}$$

<img width="1522" height="641" alt="image" src="https://github.com/user-attachments/assets/39f35f58-bff5-4b70-9a30-ff41a12b969b" />
Features: Flat 0, to kink at $(40,0)$. then slope 3.

B:
$N = 2$, $K = 100$

$$\text{Payoff}(S_T) = 2(100 - S_T)^+$$

So:

$$\text{Payoff}(S_T) = \begin{cases} 200 - 2S_T & \text{if } S_T < 100 \\ 0 & \text{if } S_T \ge 100 \end{cases}$$

<img width="1387" height="677" alt="image" src="https://github.com/user-attachments/assets/ff668a79-b094-4cfb-b89a-ba17cc2c96d5" />
Features: Vertical intercept $(0,200)$, slope $-2$ until kink $(100,0)$ then zero, for all $S_T \ge 100$

C:
$N = 2$, $K = 80$

$$\text{Payoff}(S_T) = 160 - 2S_T$$

<img width="1397" height="665" alt="image" src="https://github.com/user-attachments/assets/a0cfc27f-0340-4c04-afdb-4ddc8a4ed27a" />
Features: Slope $-2$, vertical intercept $(0,160)$, horizontal intercept $(80,0)$, continuous below zero at $S_T > 80$ unlike hockey stick functions.

Question 3:
<img width="1268" height="187" alt="image" src="https://github.com/user-attachments/assets/0036d2a7-9bff-49a4-821c-a1352bf0d122" />

What is the call-put parity?

It is the relations between Calls and Puts, (European & both non-dividend paying shares).
Where the Call Option price - Put Option Price is equal to the stock price currently - discounted strike price.

$$C(K,T) - P(K,T) = S_0 - D(T)K$$

When interest is continuously compounded:
$D(T) = e^{-rT}$

$$C(K,T) - P(K,T) = S_0 - Ke^{-rT}$$

At expiry $T$, both sides guarantee the exact payoff regardless of the final share price, $S_T$. 
Re-Arrange to get: 

$$P(K,T) + S_0 = C(K,T) + Ke^{-rT}$$

So, a put option plus a share, worth: $\max(K - S_T, 0) + S_T = \max(K, S_T)$. Call this LHS of equation portfolio A, is equal to:
A call option + A deposit of $Ke^{-rT}$, worth $\max(S_T - K, 0) + K = \max(S_T, K)$ at $T$, let RHS be portfolio B.
So $\text{Portfolio A} = \text{Portfolio B}$, $\text{LHS} = \text{RHS}$, and law of one price forces their price at $t = 0$ to be equal.

In our excel model, we looked at price trajectories over a 1 year period incorporating randomness, analysed potential no arbitrage forward rates, discounting present values, and probabilities for Calls & Puts.







