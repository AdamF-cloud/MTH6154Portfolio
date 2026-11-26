[Back to contents](../README.md)

Week 3: Immunisation

We looked at in week 2, how to evaluate cash flows, with a fixed interest rate. In reality, interest rates can fluctuate, causing the NPV of a portfolio to rise, or fall. 
This exposure is called market risk, which we can try to protect against, through structuring assets and liabilities.

Definitions:
Immunisation: Protecting a portfolio against interest rate shifts.
Hedging: Equivalent term, used in banking & trading
Delta: NPV'(r), measuring sensitivity to small rate changes. NPV'(r) = 0 implies delta neutral.
Gamma: NPV''(r), measuring curvature. NPV''(r) > 0 implies portfolio gains value when rates move in either direction.

Zero Order- Immunisation, meaning at todays rate the assets have equal present value,
NPV(r_0) = 0

first order immunisation, where there is no sensitivity so small market rate shifts
NPV'(r_0) = 0 and NPV(r_0) = 0

Reddington Immunisation, where alongside first order immunisation, shifts in either direction generate returns > 0.
NPV''(r_0) >= 0, NPV'(r_0) = 0 and NPV(r_0) = 0

Note: We use a taylor approximation of NPV(r_0) to describe behaviour near r_0, and this implies we could be analysing near local minima. Interest rates jumping by a large amount can leave NPV(r) function to behaviour randomly.

Lets go through an example:

We borrow 300000 today, and pay back around 1583 monthly for 25 years, at r = 4%.
Lets check if we are zero order immune:
first: let beta = (1+r/12)^-1
NPV(0.04) = 300000 - 1583*sum(b^k) = 300000 - 1583(beta)(1 - beta^300)/(1 - beta) is roughly zero.

Differentiate NPV(r) to check for first order immunisation, 

d/dr( beta = 1/(1+ r/12)^-k = -k/12(1+r/12)^-k-1

therefore NPV'(r) = 1583/12 *sum(k=1 to 300)k(1/1+r/12)^-k-1, 

which is greater than zero when r = 0.04 our market rate.

Continuous vs Discrete Rates.
Using continuous compounding vs lets say annual compounding will have raw delta/gamma values differing numerically, however coniditions for immnunisation are completely independent with regards to compounding.

Let team A use continuous compounding: r_a, Team B using annual compounding r_b.

assuming an arbitrage free market, 

1 year discount factors match: e^-r_a = 1/(1+r_b), implies r_a = ln(1+r_b).
Differentiating, leads us with: dr(a)/dr(b) = 1/1+r_b)
As discount factors match, NPV(r_a) = NPV(r_b).


