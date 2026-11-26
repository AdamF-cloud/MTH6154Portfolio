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

An investor deposits 4000 today for 4 years into an account offering instantaneous rate r(t) = 0.02 + 0.015t.
What is the yield curve after 3 years. 
So: p(0) = 4000, T = t.

Rbar(4) = 1/4 int (0 to 4) (0.02 + 0.015s)ds = 1/3(0.02s + 0.0075s^2 ) betewen 4 and 0, 1/4(0.08+ 0.12) = 0.05 = 5%

find effective annual rate now:
r_eff(4) = e^0.05 -1 = 5.13%

Reminder of inflation: Whilst nominal interest rates cause monetary growth, inflation erodes the value of your purchasing power over time.
We can divide nominal wealth growth (1+r_eff) by price inflation (1+r_inf) to get our real interest rate, 

1 + r_real = (1+ r_eff) / (1 + r_inf).

Example: When an account paying a nominal rate of 6.4% compounded semi-annually, n = 2 while annual inflation is 2.5%, lets calculate r_eff & r_real.

r_eff = (1+0.064/2)^2 -1 = 0.065024.

r_real = (0.0065024 - 0.025)/(1+0.025) = 0.0309.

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

Example: We want to pay 4 annual tuition bills, w = 9000 at the end of years 10 to 13, = t, to find this we make 10 equal annual deposits of a at the end of years 1 to 10. annual interest rate is r = 0.05

First lets find our beta = (1/1+r/n) = 1/1+0.05 = 1/1.05
Find the  present value of our deposits:

PV(D) = alpha*sum from k = 0 (Today) to 10, b^k = alpha * (1 - beta^-10) / 1 - beta = 7.72 * alpha

PV(W) = w=9000*(sum k = 10 to 13 b^k = wbeta^9 * (1 - beta^-4) / 1 - beta. = 20571.76

letting PV(D) = PV(W):

7.72 * alpha =  20571.76 implies alpha = 2.6614 around per year

Internal Rate of Return: IRR

A percentage can tell us the return on an investment, but does ignore the length of an invesment.

We can calculate IRR, a hypothetical rate that makes the present value of inflows equal to the inital outlay.

First we calculate Total Rate of Return, TRR. R = p_final - p(0) / p(0)

Next, we calculate the effective internal rate (r), 
r = (p_final/p)^1/t - 1

f(r) = -p(0) + sum(i = 1 to n)ai(1+r)^-ti = 0

Lets put this into an example, where an investor buys shares for P = £2500 at t = 0, recieving rental income of 200 at t =1, 300 at t=2, but then sold at t = 2 for 2750. rental income taxed at 15%, capital gains taxed at 20%. Rate we need to overcome is 7.5%

First lets calculate net cash flows: 
T = 1:
a1 = 200, a1(1-0.15) = 170 (1-0.15 as taxed at 15%).

T = 2: Net dividends: 300*(1-0.85) = 255
Capital gains tax: Taxed on 250*0.2 = 50, meaning net resale at 2750- 50 = 2700.

a2 = 255  + 2700 = 2955

Lets put this into an IRR equation: 2500 = 170/1+r + 2955(1+r)^2
solve for r, finding the positive root of r to get IRR = 12.17%.

12.17 % >7.5%, the market rate so this is better than a standard bank deposit.

Now we will look at 2 questions from the problem set:



