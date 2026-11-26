[Back to contents](../README.md)

This week we will be looking at inflation, and real interest rates, then looking into PV Analysis, Discount factors and Balancing cash flows.
Some of week 2 may be repeated from week 1, so please read back to remind yourself.

Reminder:
Compounded Growth: 

P(T) = P(!+r/n)^nT
With effective annual rate: (!+r/n)^n - 1

Letting growth compound continuously:

P(T) = Pe^rT
with effective annual rate: e^r - 1

2: variable interest rates and compounding.

From last week, we looked into: The differential equation of growth, and the yield curve:

P't) = P(t)r(t) looking into P(t) = P(0)e^intfrom0tot(r(s)ds)
and the yield curve being an averaged instantaneous rate over (0,t)
rbar(t) = 1/t * int(0 to t) r(s)ds = P(t) = P(0)e^rbar(t)*t

Here is an example of putting this into action:

An investor deposits 2000 today for 3 years into an account offering instantaneous rate r(t) = 0.03 + 0.02t.
What is the yield curve after 3 years. 
So: p(0) = 2000, T = 3.

Rbar(3) = 1/3 int (0 to 3) (0.03 + 0.02s)ds = 1/3(0.03s + 0.01s^2 ) betewen 3 and 0, 1/3(0.09+ 0.09) = 0.06 = 6%
find effective annual rate now:
r_eff(3) = e^0.06 -1 = 6.18%

Reminder of inflation: Whilst nominal interest rates cause monetary growth, inflation erodes the value of your purchasing power over time.
We can divide nominal wealth growth (1+r_eff) by price inflation (1+r_inf) to get our real interest rate, 

1 + r_real = (1+ r_eff) / (1 + r_inf).

Example: When an account paying a nominal rate of 5% compounded monthly, n = 12 while annual inflation is 3%, lets calculate r_eff & r_real.

r_eff = (1+0.05/12)^12 -1 = 0.05116.

r_real = (0.05116 - 0.03)/(1+0.03) = 0.0205.

Due to money earning interest, £1 in the future is worth less than £1 today. We can trace the value of future cashflows, through discounting, to their value currently.

We are going to let our function, D(T) be the value of 1 unit of currency payable, at time T.

D(T) our discount factor, can be a variety, dependent on if we are using annual rate, effective rate, ect..

D(T) can be: (!+r)^-T
(!+r_eff)^-T
e^rT

The present value of a cash flow, with payments a1......an, times t1 ....... tn,
can be represented as each cash flow discounted,

PV = sum(i=1 to n), ai * D(ti)

A perpituity is a stream of payments forever, paying alpha each year has present value:

PV = sum(i=1 to inf) (a/(1+r)i ) = a/r

We can write (1/(1+r) as equal to beta, a one period discount factor.
When balancing assets and liabities, we equate them. PV(D) = PV(W) D deposits, W withdrawals

Example: We withdraw 1000 a month for 30 years, but starting in 20 years we deposit an amount, alpha every month at 6% interest, compounded monthly:
How much is alpha?

First lets find our beta = (1/1+r/n) = 1/1+0.06/12 = 1/1.005
Find the  present value of our 240 deposits:

PV(D) = alpha*sum from k = 0 (Today) to 239, b^k = alpha * (1 - beta^240) / 1 - beta

PV(W) = w*(sum k = 240 to 599 b^k = wbeta^240 * (1 - beta^360) / 1 - beta.

letting PV(D) = PV(W):

alpha = w*beta^240 *(1 - beta^360) / (1 - beta^240) = 1000(1.005)^-240 * (1 - 1.005^-360)/(1 - (1.005^-240) = 361 per month.

Internal Rate of Return: IRR

A percentage can tell us the return on an investment, but does ignore the length of an invesment.

We can calculate IRR, a hypothetical rate that makes the present value of inflows equal to the inital outlay.

First we calculate Total Rate of Return, TRR. R = p_final - p(0) / p(0)

Next, we calculate the effective internal rate (r), 
r = (p_final/p)^1/t - 1

f(r) = -p(0) + sum(i = 1 to n)ai(1+r)^-ti = 0

Lets put this into an example, where an investor buys shares for P = £1000 at t = 0, reciving gross dividents at £10, at t = 1, recieves dividents at 20 when t = 2, but then sells his shares at t = 2 for £1050, all dividends taxed at 10%, capital gains profit of the shares taxeda t 18%. (market rate = 3.5%).
Is this a worthy investment?

First lets calculate net cash flows: 
T = 1:
a1 = 10, a1(1-0.1) = 9 (1-0.1 as taxed at 10%).

T = 2: Net dividente 20(1-0.1) = 18. Taxed on (1050-1000)*0.18 = 9, meaning net sale leads us with 1041

a2 = 18 + 1041 = 1059.

Lets put this into an IRR equation: 1000 = 9/1+r + 1059(1+r)^2
solve for r, finding the positive root of r to get IRR = 3.35%.

3.35% < 3.5%, the market rate so this is worse than a standard bank deposit.

Now we will look at 2 questions from the problem set:



