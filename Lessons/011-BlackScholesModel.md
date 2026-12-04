week 11: Black Scholes Model

We saw that increasing the numbers to sum over thousands of tiny time steps. A black Scholes model resolves this through option risk and continuous delta hedging.

However, volatility is the central challenge, unlike stock price, strike price or expiry, volatility cannot be observed at t = 0, we estimate sigma from historical returns, statistically.

Some limitations include:
Volatility is assumed to be constant, which over time can fluctuate.
Equity markets crashing can cause volatility to spike.

Key formulae:

We have N intervals to partition of ΔT, so ΔT/n. 
We assume multiplicative returns, so: Yi = s_iΔT/s_i-1ΔT over each sub interval
