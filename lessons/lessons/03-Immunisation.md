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

We borrow 120000 today, and pay back around 2785 monthly for 4 years, at r = 5.4%, 0.045 monthly.
Lets check if we are zero order immune:
first: let beta = (1+r/4)^-1
NPV(0.054) = 120000 - 2785*sum[k=1 to 48](b^k) = 120000 - 2785(beta)(1 - beta^48)/(1 - beta) is roughly zero.

Differentiate NPV(r) to check for first order immunisation, 

d/dr( beta = 1/(1+ r/4)^-k = -k/4(1+r/4)^-k-1

therefore NPV'(r) = 2785/4 *sum(k=1 to 48)k(1/1+r/4)^-k-1, 

which is greater than zero when r = 0.04 our market rate.

Continuous vs Discrete Rates.
Using continuous compounding vs lets say annual compounding will have raw delta/gamma values differing numerically, however coniditions for immnunisation are completely independent with regards to compounding.

Let team A use continuous compounding: r_a, Team B using annual compounding r_b.

assuming an arbitrage free market, 

1 year discount factors match: e^-r_a = 1/(1+r_b), implies r_a = ln(1+r_b).
Differentiating, leads us with: dr(a)/dr(b) = 1/1+r_b)
As discount factors match, NPV(r_a) = NPV(r_b), for any sequence of cashflows c1....cn

Lets show in regards to first order immnusation.
Through differentiation:

NPV'(r_b) = NPV'(r_a)/(1+r_b).

We can see that they are going to report different delta, however there is a point where they both agree, that when delta_a is zero, delta_b is zero.

We can differentiate again to look at Gamma, or NPV''(r):

NPV''(r_b) = NPV''(r_a)/(1+r_b)^2.
As both NPV functions are positive, NPV''(r_a)>= 0 implies NPV''(r_b) >= 0

Putting this into practice through an example:

Looking portfolio: -1000 at t = 0, 2200 at t = 1, and -1210 at t = 2.
A uses continuous rate ra = ln(1+rb)
B uses annual rate rb.
In this example r_b is 5%, so r_a = 4.8%.

calculating B's Delta, we can see that:
NPV'(r_b=0.05) = -1(2200)/1.05^2 + 2(1210)/1.05^3 = 95.05
NPV'(r_a=ln(1+0.05) = -1(2200)e^r_a + 2(1210)e^2*r_a  = 99.8

We can see their delta's do not agree, about being delta neutral

However at equilibrium, r_b = 0.10,
We can see that:
NPV(r_b = 0.1) = -1000 + 2200/1.1 - 1210/1.1^2 = 0
whilst 
NPV(r_a = ln(1.10)) = -1000 + 2200e^r_a -1210e^r_a) = 0 also.
At r_b = 0.1, we can see that both desks can agree about the portfolio being delta neutral.

[Note: Both desks also show gamma / NPV''(r) < 0, so they are not reddington immune]

Separating Assets and Liabilities:

We can split NPV(r) into NPV+(r) - NPV-(r)
through differentiation (twice) we get:
NPV'(r) = NPV'+(r) - NPV'-(r)
and
NPV''(r) = NPV''+(r) - NPV''-(r)

Reddington immunity implies the 3:

NPV+(r) = NPV-(r) 
NPV'+(r) = NPV'-(r)
NPV''+(r) = NPV''-(r)

Duration:

Looking at NPV+(r) = the sum of positive cashflows:

sum(i = 1 to n )Ci * e^rti

We can compute the derivative:

NPV'+(r) = -sum(i= 1 to n) of t* Ci * e^rt

This will come in handy shortly,

We can now look at duration, tao as the weighted average of all payment times, also weighted by the PV of each cashflow,

so sum(i=1 to m) ticiD(ti)/ci*D(ti) = sum(i=1 to m) ticiD(ti)/NPV.

We can actually see that the numerator is -NPV'+(r)

So tao+ = -NPV+'(r)/NPV+(r)

We can further push this to effective duration, where lets say nominal interest rate r is compounded n times per year,

tao_eff = tao/1+r/n.

??? Info about weights:

Convexity: For any cash flow with its present value > 0, the convexity is the 2nd derivative of present value, with respect to interest rate:

c = V''(r)/V(r)

expressing this as sums: C = (sum(i=1 to m)(t^2iCie^-rti)/(sum(i=1to m, CiE^rti))

We can combine our ideas of immunisation (Redington) & Convexity:

Using a taylor expansion around r_o, we see that:

V(r_o + episolon) =roughly 1/2 Va(r_o)(ca-cl)epsilon^2

This gives us the last property of Redington Immnunisation, where asset convexity is at least liability convexity.

Ca>= CL implies NPV''+(ro) >= NPV''-(ro)

Now, lets look at 2 examples









