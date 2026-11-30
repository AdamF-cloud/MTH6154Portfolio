8: The Arbitrage Theorem

Context: To prove why derivates have unique fair prices, we must translate markets, to linear algebra. In an uncertain future, with mutually exclusive economic scenarios, financial contracts can be represented simply by the list of payouts generated through each scenario

Assumptions:
Each trade costs zero to enter,
A market offers m distict trades accross n scenarios, we make an m by n matrix.
Buying and or selling multiples of lamda exists Real of trades, we can construct a portfolio where the vector is:

Portfolio payoff = sum(i=1 to m)lamda_ia^(i)

A linger algebra interpretation of arbitrage: zero cost portfolio that guarantees zero risk of loss xj >= 0 in each scenario j, and has a positive gain in at least one scenario. Each payoffs also form a linear subspace whilst the set of arbitrage payoffs are positive orthant in r^n.
An arbitrage exists iff the subspace of attainable portfolio payoffs pokes into the positive orthant not at 0.

Example:

BOX: col 1: trades (1,2) scenario 1 +6,-1 scneario 2 0, +2, scenario 3 -2, +5

What is the general payoff vector for portfolio lamda 1 holding units of trade 1, lamda 2 holding units of trade 2:

payoff(lamda1,lamda2) = lamda1(6,0,-2)+lamda2(-1,25) = (6lamda1-lamda2, 2lamda2, -2lamda1 + 5lamda2)

Determine system needed for an arbitrage portfolio, and construct it:
1: lamda2 < 6lamda1
2: lamda 2 > 0
3: lamda 2 > 0.4 lamda1

choose lamda 1 and 2 = 1:
scenario 1 = 5, scenario 2 = 2, scenario 3 = 3.
-> show arbitrage:

A market with n scenarios is arbitrage free geometrically: If there is an attainable portfolio with payoffs from a hyperplane through the origion defined by a vector:
ie: H is a vector in rn such that there is a linear combination which is orthant ( = 0)

A discrete market with n scenarios has to be arbitrage free iff there is a positive probability distribution p1...pn which all >0, sum to 1 such that the expected payoff of every trade is zero.

E(payoff) = sum(j=1 to n) pjxj = 0

Lets do an example to put this into perspective: 

insert box:
col1: trades (1,2) 
col2: scenario 1 (+6,-1)
col2: scenario 2 (0,+2)
col3: scenario 3 (-2,-2)

Lets set a system up so each equation can define a risk neutral probability distribution, then solve:

6pa + 0p2 -2p3 = 0
-p1 + 2p2 -2p3=0
sum pi = 1

We get through re-arranging p = (2/15,7/15,6/15)
What is the expected value of our portfolio? our portfolio: 3 units trade 1, selling 4 units trade 2 lamdai = (3,-4)

scenario 1: = 3(6) -4(-1) = 22
2: 3(0) -4(2) = -8
3(-2) - 4(-2) = 2
2/15(22) + 7/15(-8) + 6/15(2) = 0

An arbitrage theorem heavily applies to sports and event betting. with n mutually exclusive outcomes, bookmakers set quotes with net odds o_i on outcome i, yielding net profits of (1+o_i_
and of course a net loss of 1 if i does not occur.

in mathematics terms:
betting odds o1....on accross mutually exclusive outcomes is arbitrage free iff: o_i ? 0,
sum(i=1 to n) 1/(1+oi) = 1
1/1+oi is the implied probability of an outcome based on its betting odds.

Lets do an example:
Prediction market, mutually exclusive contracts or an upcoming election, Candidate A, B or C wins quoting net odds per £1 staked.

A wins, oA = 1.5
B wins oB = 3
C wins oC - 4

lets see the 3 by 3 net payoff matrix for betting £1 on each:

strategy / candidate A wins / candidate B wins / candidate C wins
bet 1 on A / +1 / -1 / -1
bet 1 on B / -1 / +3 / -1 
bet 1 on C / -1 / -1 / + 4

Lets do an arbitrage tests:
pA = 1/1+1.5 = 0.4
pB = 1/1+3 = 0.25
pC = 1/1+4 = 0.2 
sum(pi) = 0.85 < 1, meaning that there is an arbitrge oppourtunity to exist.

In reality, share prices can take infinitely many continuous values, rather than just 3 states we have shown in our example>

We can extend the arbitrage theorem from finite vectors to payoff functions, in L^1 (Real):

trades with payoff functions a1(x) to a_m(x) a portfolio is a linear combination of lamda1a1(x)+.....+lamda_ma_m(x)
remember, lamda is the number of units in your portfolio.

arbitrage implies a(x) >= 0 for all x, and at least one case where a(x) > 0 

A continuous market is arbitrage free iff there is a posititive PDF p(x) > - such that every payoff function a(x) has an expected value of zero:

In mathematics:
E_p(a(X): integral(-inf to pos inf) p(x)a(x)dx = 0 

Lets do an example of a1x a2x to put into perspective what we have been learning.

A stocks future price can take any real valye, but a market offers 2 zero cost derivative trades with payoff functions:

a1(x) = 2x-6, a2(x) x^2 - 7

Why are neither of them an arbitrage oppourtunity: 
we need to show a scenario where payoff < 0, so at a1(0) = -6, a2(0) = -7.

Lets consider portfolio with lamda 1 = lamda, lamda 2 = 1 sp a(x) = lamda_a1(x) + a2(x)
Lets find the interval of weights such that it is an arbitrage oppourtunity.

expand a(x) = x^2 + 2lamdax - 7 - 6lamda
find discriminat for values < 0, as it must be strictly positive, so no real roots (as it is positive, the graph never touches the x axis)
lamda = +- -3+sqrt(2)

What happens at lamda = -3?
subsitute that for lamda, and a(x) = x^2 - 6x + 11 shows that (x+3)^2 + 2, which shows a(x) >=2 for all real values of x.

The fundamental theorem of asset pricing:

In an arbitrage free market, that includes a risk free bond paying e^RT at time T, there is a strictly positive risk neutral probability distribution for the fair price P today of every financial instrument is equal to its discounted payoffs under risk-neutral pressure.

What does this mean? This pricing equation tells us in an arbitrage free market, all assets earn the same expected return under the same risk-neutral pressure.

In Mathematics:

P = e^-rT * Expected_P(Payoff) = e^-rTsum(i=1 to n)piPi

pi risk neutral probabilities at prices Pi today.

[example]

Now, lets look at 2 exercises from the problem sheet to solve:


