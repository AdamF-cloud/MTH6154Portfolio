10: A single period binomial forces a stock into 2 possible outcomes, which is not realistic. For better accuracy we can build a model dividing the total time to expiry into n sub intervals of deltaT = t/n.
We start with N =2.

at N = 2:
at t=0, the price of the stock is s0, root node w0
at Δ⁢t, the stock can have moved up, wu or moved down wd.
at time 2Δ⁢T: 4 positibilities: up up, wuu, up then down, wud, down then up, wdu, down down wdd.

Each terminal mode will have its own factors at each node: (u,d) at w0, (u_u,d_u) at wu, (u_d,d_d) at wd.
They are 4 distinct terminal stock prices, at t = 2Δ⁢T, Sud does not equal Sdu , Sud = du*us0

There will also exist a scenario independent risk free bond. Bt, growing deterministically across all branches:

b0=1, b1 = 1/D(Δ⁢T), B2 = 1/D(2Δ⁢T)

On the second step, the bond actually grows by 1/D(Δ⁢T,2Δ⁢T) where the denominator is a ratio: D(2Δ⁢T)/D(Δ⁢T)
in practise using continuously compounding rates, D(t) = e^-rt, so the bond multiplies by e^rΔ⁢T at every step!

Example:

A company trades today at 80, modelling its price over the next 6 months, using a 2 step binomial tree, Δ⁢T = 3 months. Multipliers (u,d) are (1.2,0.85) at t =0.
at node wu =(1.15,0.9) at wd = (1.1,0.8) risk free rate continuously compounding r = 0.08

calculate the stock price at all future nodes;
Su = 1.2*60=72, Sd = 0.85(60) = 51
suu = 1.15(72) = 82.80, Sud = 0.9(72)=64.80
sdu=1.1(51)=56.1, sdd = 0.8(51)=40.80

Sdu =! Sud as an up followed by a down yields differently to down followed by up.

Find B1, B2 risk free bond values & discount:
at Δ⁢T = 0.25, R = 0.8,

rΔ⁢T = 0.08*0.25 = 0.02
b1 = 1(e^0.02) = 1.2, B2 = 1(e^0.04) = 1.04

D(0.25,0.5) = D(0.5)/D(0.25) = e^-0.04 / e^0.02 = e^0.02 = 0.98

A 2 step binomial tree is 3 single period binomial models glued together, at w0, wu, wd. the entire 2 step market is arbitrage free iff every sub period satisfies the arbitrage condiiton.

D < 1/D(T) < u, du < 1/D(Δ⁢T,2Δ⁢T) < uu , dd < 1/D(Δ⁢T,2Δ⁢T) < ud

From last week we looked at our risk neutral probabilities, lets apply them to each node:

at w0: pu = is the same with t -> Δ⁢T, = (1/DΔ⁢T - d)/(u = d) pd = 1- pu
at wu: puu = (1/D(Δ⁢T,2Δ⁢T), - du )/(uu - du) pud = 1- puu
at wd: pdu = (1/D(Δ⁢T,2Δ⁢T) - dd)/(ud - dd), pdd = 1- pdu

Using conditional probabilities we can say that 
~P(wuu) = pu(puu) ~P(wd) = pu(pud) ~P(wdu) = pd(pdu) ~P(wdd) = pd(pdd)
U can also expand this to get V(0) by multiplying all nodes by its probabilities.

Looking at american Options now:

Due to their feature of early exercise, a single-shot terminal formulae ignores immediate excerise decisions. They must be priced using backwards recursion algorithm.

We have terminal payoffs tor t = 2Δ⁢T, we have 4 leaf notes Vuu, Vud, Vdu, Vdd

at each node, we will compute the european continuation value, V^EU (w) = D(Δ⁢T,2Δ⁢T)(Pu(w)Vwu + Pd(w)Vwd)
Of course for European Options, V(w) = V^EU(w)

For an American Version, we will compare the immediate exercise value and compare it with (K - S(w))+ so:
VAM(w) = max(E(w),VEU(w))
so, if E(w) > VEU(w), we exercise our option early.

Worth mentioning about the immediate root node: Vam(w0) = max(E(w0),VEU(w0))

Lets look at an example analysing European Vs American Puts.
For:
so = 60, su = 72, sd = 51, suu = 82.8, sud = 64.8, Sdu = 56.1, sdd = 40.80, per step bond growth was 1.2 (this is same conditions as our previous example)
K = 62, T = 2Δ⁢T.

Find the fair european put option price, peu_0: using backwards recursion
Puu = (62-82.8)+ = 0, Pud = (62-64.8)+ = 0
Pdu = (62-56.1)+ = 5.9, Pdd = (62-40.8)+ = 21.2

P^EU_u = 1/1.02 (0.48(0) + 0.52(0) = 0 
as: 1/D(T) (puu + pud)

P^EU_d = 1/1.02 ( 17/35(0) + 18/35(9.78)) = 4.93

What is the optimal exerise strategy for An American put option K = 62
at node: wu = su = 72
(62-72+ = 0
so P^EU_u = 0
so: at wu: PAM_u = max(0,0)= 0 -> we do not exercise option.

At node wd = sd = 51,
(62-51)+ = 11
Peu_d = 9.78 (european continuation value):

since 11 > 9.78, we always exercise early at wd, so PAM_d = 11.

At root node w0, s0 = 60
(62-60)+ = 2
Pcontinue_0 = 1.02(17/35(0) + 18/35(11)) = 5.54
5.54 > 2 -> we do not exercise immediately.
Summary of mathematics in this example: Fair price of American put is 5.55, early exercise premium of 0.62, our strategy is to exercise early at t = DeltaT iff stock moves to wd.

Dynamic delta hedging: 

Buying static amounts of shares cannot hedge a sold option's sensitivity to stock prices. 

Banks use dynamic delta hedging with separate delta: Δ0,Δu,Δd. for every non terminal node to rebalance stock & cash holding, t= Δt.
Value of option, after lets say going up down = Vud, S is stock price after movement.
Δ0 = (Vu - Vd)/(Su - Sd)
Δu = (Vuu- Vud)/(Suu - Sud)
Δd = (Vdu - Vdd)/(Sdu- Sdd)
Remember Sdu =! Sud

Using the example from last time, lets look at utilising call-put parity theorem, looking at option values then calculating some dynamic hedging.
so = 60, su = 72, sd = 51, suu = 82.8, sud = 64.8, Sdu = 56.1, sdd = 40.80, per step bond growth was 1.2 K = 62, T = 2ΔT.
pu = 17/35 , pd = 18/35, puu = 0.48, pud = 0.52, pdu = 11/15, pdd = 4/15.

First: Lets calculate C0, Cu and Cd. It is given that P^EU_0 = 4.93
Cuu = (82.8-62)+ = 20.8
Cud = (64.8-62)+ = 2.8
Cdu = (56.1-62)+ = 0
Cdd = (40.8-62)+ = 0
Using Cu = D(Δ,2ΔT)(puuCuu+pudCud)
implies = 1/1.02 ( 0.48 *20.8) + 0.52(2.8) = 11.22

Cd = D(Δ,2ΔT)(pducdu + pddCdd)
implies = 1/1.02(0+0) = 0

c0 : = D(ΔT)(pucu+pdcd) = 1.02(17/35*11.22 + 0) = 5.34

Lets calculate our node deltas:
Δ0 at t = 0:
Δ0 = (cu-cd)/(su-sd) = 11.21 - 0 / 72-51 = 0.534

Δu = (Cuu - Cud)/(suu - sud) = 1
Δd = (Cdu - Cdd)/(sdu - sdd) = 0

at t = 0 we hedge by: buying 0.534 shares of s0 at 60, -32
have cash balance phi of: c0 - Δ0s0 = -26, loan grows at 2%.
at T = ΔT:
if shares are up to 72: buy .0465 shares at 72 to reach Δu = 1. 
loan of -60.7

If down, to 51, sell all shares  and pay off the loan.

5: Recombining trees for a multi-period binomial model:
with n steps, terminal nodes increase to 2^n.
We impose constant multipliers, so up and down nodes move the same, so ud = du. to create a re-combining tree for simplicity.

A stock will depend on only the number of up steps k after n steps, so n - k down steps, so 2^n goes to:
S(n) = s0u^kd^n-1 k = 0....n

K follows a binomial(n,~pu distribution)
this means that:
$$\tilde{\mathbb{P}}\big(S(n) = S_0 u^k d^{n-k}\big) = \binom{n}{k}\tilde{p}_u^k (1 - \tilde{p}_u)^{n-k}, \qquad k = 0, 1, \dots, n$$

This also leads us to pricing of derivatives for European options: 
V(0) = D(n)sum(k=0 to N)g(s0u^kd^n-k)(nCk)~p^k_u(1=~p_u)^n-k





