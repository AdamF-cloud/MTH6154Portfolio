#5. Stochastic Rates

We went over forward rates last week but here is a small reminder:

A FWA eliminates the uncertainty of a future change in rates by locking in a fixed rate, f_t1,t2 today for the future window, between time1 and 2.

Spot rate: D(T) = 1/(1+s_t)^T

No arbitrage forward rate: (1+f_t1,t2)^t2-t1 = D(t1)/D(t2) = (1+s2)^t2/(1+s1)^t1

Not all contracts can be locked in via FWA, instead we can model future rates as random variables. 

We have Random Variable R(t, t + deltaT) ~ N(mu,sigma^2)
E(R) represents the expected future interest rate, whilst sigma = sd(R) can measure volatility.

Contrary, R existing below zero like on normal distribution, is plausible which other models such as gamma do not allow. 
Normal rates can also be decomposed into deterministic shocks, R(t, t + deltaT) = mu + sigmaZ, Z a standard normal random variable
This means that if we were to deposit P at future time t for lengh, deltaT, we recieve:

P(t+deltaT) = Pe^(R(t,deltaT)deltaT) = P( e^((mu + sigmaZ)deltaT), 

To find the probability terminal wealth exceeds a target,k =

1- phi(z*), z* = 1/deltaTln(K/P - mu/ sigma)

Lets do an example: Treasurer plans to place 250000 in 9 months into 3 month (deltaT= 0.25) deposit.
3 month rate is: R(0.75,0.1)~N(0.044,0.016^2)
Lets first express our cash in terms of standard normal random varaible z, at time t = 1
P(t=1) = 250000e^0.25(0.044+0.016Z)) = 250000e^0.011+0.004Z

What is the chance of our portfolio exceeding 253.2k?
P(250000e^0.25R > 253200 ) = P(R > 0.0509)
standardise:
P(Z > 0.43) = 1 - phi(0.43) = 33.36%

We use Log normal distribution when looking at X = e^Y, and Y follows a normal distribution. They are strictly positive, and thus ideal for modelling growth.
For note: E(e^y) =! e^E(y)
using Jensens inequality: e^E(y) > e^mu

Properties of Lognormal distribution: X~lognormal(mu,sigma^2),
E(X) = e^(mu + 0.5sigma^2)
E(X^n) = e^(nmu + 1/2 n^2 sigma ^2)
Var(X) = e^sigma^2 - 1

Multiplying indepdent log normal distributions, are closed under multiplication, allowing easy multi-period compounding distributions:

product(i=1 to n) Xi = e^sum(i=1 to n)Yi ~ lognormal(sum mu, sum sigma^2))

Putting this into practise:
From the other example: $P = £250,000$, $\Delta T = 0.25$, $R \sim \mathcal{N}(0.044, 0.016^2)$):

we see Y = 0.25R, so Mu_y = E(Y) = 0.25(0.44) = 0.11, sigma(y) = 0.25(0.116) =  0.004
Growth factor G = e^deltaTR = e^(0.25R)

Expected payout: E(250000*G) = 250000 e^(0.011+0.000016/2) = £252767.20
Var(G) = e^2(0.011)+0.000016 * (e^0.000016 - 1) = 0.000016

IF an investor deposits £P at t = 0, and rolls the balance annually, for n years. The first year rate R[0,1] is quoted today (deterministic), but R2....Rn are iid~N(mu,sigma^2).
2 features isolate this to form closed form solutions, autocorrelation (rates across multiple years are positively correlated, and term increasing uncertainty: Var(Rn) should increase as maturity time grows.

Cash at time n:

P_n = Pe^r1*e^r2+.......+Rn

where e^r2+,,,,+rn ~lognormal((n-1)mu, (n-1)sigma^2)
E(p_n) = Pe^r1 e^((n-1)mu) + 1/2 (n-1)sigma^2

Lets do an example for some context on this:

A deposit, P = 100000 at t = 0 for n=4 years. R1 continuously compounded rate = 3.8%, with future rates as iid, N(0.042,0.015^2)

Lets first figure out our distribution for our growth factor

S = r2+r3+r4:
The new mean is 3(mu) so 3(0.042) = 0.126. New variance is 3(sigma^2) = 3(0.015)^2 = 0.000675.

e^S ~ Lognormal(0.126, 0.000675)

What is expected value of endownment's balance at the end of year 4: E(P_4)

We first calculate pure expectation not including variance: 100000e^(0.038+0.126) = 117821.43, remember 0.038 is r1, 0.126 is expected r2+r3+r4.

The convexity adjustment term, C = 1/2 * n(sigma^2) = 1/2 (4-1)(0.015^2) = 0.0003
E(p_4) = Pe^(r1+r2+r3+r4+C) = 100000e^(0.0164+0.00003) is roughly £117861

What is the chance of our endowment exceeding 118500 after 4 years?

P(100000e^0.038+S > 118500) -> isolate S on LHS of inequality, P(S > 0.132)
standardise: P(Z > 0.22) = 1 - phi(0.22) = 41.3%

Discrete Time Stochastic Models:

Deposits P, growing over n years, P*Sn = P (PI(i=1 to n-1)(1+Ri)
R is iid with mean mu, variance sigma^2

E(Psn) = P(1+mu)^n
Var(Psn) = P^2[((1+mu)^2+sigma^2)^n-(1+mu)^2n]

Then is when rates are not continuous to overcome flaws of iid assumptions.

Commercial Context:
Because real interest rates often show traits of mean reversion, & stochastic volatility, advanced continuous time models may be used, including  Vasicek & HW Model, OR the HJM Framework.

Now lets look at 2 exercises from the problem set:




