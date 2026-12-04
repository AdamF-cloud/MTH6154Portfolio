[Back to contents](../README.md)

This week we will be looking at inflation, and real interest rates, then looking into PV Analysis, Discount factors and Balancing cash flows.
Some of week 2 may be repeated from week 1, so please read back to remind yourself.

Reminder:
Compounded Growth: 

$$P(T) = P\left(1 + \frac{r}{n}\right)^{nT}$$

With effective annual rate: 

$$\left(1 + \frac{r}{n}\right)^n - 1$$

Letting growth compound continuously:

$$P(T) = Pe^{rT}$$

with effective annual rate: 

$$e^r - 1$$

2: variable interest rates and compounding.

From last week, we looked into: The differential equation of growth, and the yield curve:

$P'(t) = P(t)r(t)$ looking into $P(t) = P(0)e^{\int_0^t r(s)\,ds}$
and the yield curve being an averaged instantaneous rate over $(0,t)$:

$$\overline{r}(t) = \frac{1}{t} \int_0^t r(s)\,ds, \quad P(t) = P(0)e^{\overline{r}(t)t}$$

Here is an example of putting this into action:

An investor deposits 4000 today for 4 years into an account offering instantaneous rate $r(t) = 0.02 + 0.015t$.
What is the yield curve after 4 years. 
So: $P(0) = 4000$, $T = 4$.

$$\overline{r}(4) = \frac{1}{4} \int_0^4 (0.02 + 0.015s)\,ds = \frac{1}{4}\left[0.02s + 0.0075s^2\right]_0^4 = \frac{1}{4}(0.08 + 0.12) = 0.05 = 5\%$$

find effective annual rate now:

$$r_{\text{eff}}(4) = e^{0.05} - 1 = 5.13\%$$

Reminder of inflation: Whilst nominal interest rates cause monetary growth, inflation erodes the value of your purchasing power over time.
We can divide nominal wealth growth $(1 + r_{\text{eff}})$ by price inflation $(1 + r_{\text{inf}})$ to get our real interest rate, 

$$1 + r_{\text{real}} = \frac{1 + r_{\text{eff}}}{1 + r_{\text{inf}}}$$

Example: When an account paying a nominal rate of 6.4% compounded semi-annually, $n = 2$ while annual inflation is 2.5%, lets calculate $r_{\text{eff}}$ & $r_{\text{real}}$.

$$r_{\text{eff}} = \left(1 + \frac{0.064}{2}\right)^2 - 1 = 0.065024$$

$$r_{\text{real}} = \frac{0.065024 - 0.025}{1 + 0.025} = 0.0390$$

Due to money earning interest, £1 in the future is worth less than £1 today. We can trace the value of future cashflows, through discounting, to their value currently.

We are going to let our function, $D(T)$ be the value of 1 unit of currency payable, at time $T$.

$D(T)$ our discount factor, can be a variety, dependent on if we are using annual rate, effective rate, etc.

$D(T)$ can be: 
- $(1+r)^{-T}$
- $(1+r_{\text{eff}})^{-T}$
- $e^{-rT}$

The present value of a cash flow, with payments $a_1, \dots, a_n$, times $t_1, \dots, t_n$,
can be represented as each cash flow discounted,

$$\text{PV} = \sum_{i=1}^n a_i D(t_i)$$

A perpetuity is a stream of payments forever, paying $\alpha$ each year has present value:

$$\text{PV} = \sum_{i=1}^{\infty} \frac{\alpha}{(1+r)^i} = \frac{\alpha}{r}$$

We can write $\frac{1}{1+r}$ as equal to $\beta$, a one period discount factor.
When balancing assets and liabilities, we equate them. $\text{PV}(D) = \text{PV}(W)$ ($D$ deposits, $W$ withdrawals)

Example: We want to pay 4 annual tuition bills, $w = 9000$ at the end of years 10 to 13, $= t$, to find this we make 10 equal annual deposits of $\alpha$ at the end of years 1 to 10. annual interest rate is $r = 0.05$

First lets find our $\beta = \frac{1}{1+r} = \frac{1}{1+0.05} = \frac{1}{1.05}$
Find the present value of our deposits:

$$\text{PV}(D) = \alpha \sum_{k=1}^{10} \beta^k = \alpha \cdot \frac{\beta(1 - \beta^{10})}{1 - \beta} = 7.72\alpha$$

$$\text{PV}(W) = w \sum_{k=10}^{13} \beta^k = \frac{w\beta^{10}(1 - \beta^4)}{1 - \beta} = 20571.75$$

letting $\text{PV}(D) = \text{PV}(W)$:

$$7.72\alpha = 20571.75 \implies \alpha \approx 2664.14 \text{ per year}$$

Internal Rate of Return: IRR

A percentage can tell us the return on an investment, but does ignore the length of an investment.

We can calculate IRR, a hypothetical rate that makes the present value of inflows equal to the initial outlay.

First we calculate Total Rate of Return, TRR: 

$$R = \frac{P_{\text{final}} - P(0)}{P(0)}$$

Next, we calculate the effective internal rate ($r$), 

$$r = \left(\frac{P_{\text{final}}}{P}\right)^{\frac{1}{t}} - 1$$

$$f(r) = -P(0) + \sum_{i=1}^n a_i(1+r)^{-t_i} = 0$$

Lets put this into an example, where an investor buys shares for $P = £2500$ at $t = 0$, receiving dividends of 200 at $t = 1$, 300 at $t = 2$, but then sold at $t = 2$ for 2750. Dividends taxed at 15%, capital gains taxed at 20%. Rate we need to overcome is 7.5%

First lets calculate net cash flows: 
$T = 1$:
$a_1 = 200$, $a_1(1 - 0.15) = 170$ ($1 - 0.15$ as taxed at 15%).

$T = 2$: Net dividends: $300(1 - 0.15) = 255$
Capital gains tax: Taxed on $250 \times 0.2 = 50$, meaning net resale at $2750 - 50 = 2700$.

$$a_2 = 255 + 2700 = 2955$$

Lets put this into an IRR equation: 

$$2500 = \frac{170}{1+r} + \frac{2955}{(1+r)^2}$$

solve for $r$, finding the positive root of $r$ to get $\text{IRR} = 12.17\%$.

$12.17\% > 7.5\%$, the market rate so this is better than a standard bank deposit.

Now we will look at 2 questions from the problem set:

Question 4:
<img width="973" height="310" alt="image" src="https://github.com/user-attachments/assets/591cd498-339b-436e-9bba-8a0d5d6e3df0" />

$\alpha = 2500$,
$r_{\text{eff}} = 0.04 = 4\%$
$D(T) = (1+r_{\text{eff}})^{-T} = \beta^T$, 
General PV: $\sum_{i=1}^{\infty} \frac{\alpha}{(1+r_{\text{eff}})^i}$

a: payment at $t = 1$, $\text{PV} = \frac{\alpha}{r_{\text{eff}}}$
so, $\frac{2500}{0.04} = £62500 = \text{PV}$

b: cash flows start at $i = 0$. (payment is today)
. Lets move the $i=0$ out of the sum, start summation at $i = 1$.

$$\alpha D(0) + \sum_{i=1}^{\infty} \frac{\alpha}{(1+r_{\text{eff}})^i} = \alpha + \frac{\alpha}{r_{\text{eff}}}$$

$D(0) = (1+r_{\text{eff}})^0 = 1$

$$2500(1) + 62500 = 65000$$

C: payment at $t = 10$.

$$\text{PV} = \sum_{i=10}^{\infty} \alpha \beta^i$$

you also must discount for the 9 years, $D(9) = (1+r_{\text{eff}})^{-9}$ implies:

$$(1+r_{\text{eff}})^{-9} \cdot \frac{\alpha}{r_{\text{eff}}} = \frac{62500}{(1.04)^9} = 43911.67$$

Question 5
<img width="1307" height="197" alt="image" src="https://github.com/user-attachments/assets/35c81906-c931-4ac4-9fb4-d7fa91d66eaf" />

Value of a perpetuity when rates are non-positive:

non-positive rates showing a perpetuity with a positive amount shows that the present value is infinite.
Lets show this using maths:

$$\text{PV} = \sum_{i=0}^{\infty} \frac{\alpha}{(1+r)^i} = \alpha \sum_{i=0}^{\infty} \beta^i$$

In the general case, $\beta \in (0,1)$ in which the series converges to $\frac{\alpha}{r}$ (or $\frac{\alpha}{1-\beta}$) summing all of the infinite geometric series.
However, lets let $r = 0$:

$$\beta = \frac{1}{1+0} = 1$$

and summing $\alpha$ ($1^i = 1$) infinitely many times diverges to infinity, 

Letting rates, $0 < 1+r < 1$ now:

$$\beta = \frac{1}{1+r} \implies \beta > 1$$

Ie let $r = -0.1$, $\beta = \frac{1}{0.9} > 1$
summing any number infinitely many times diverges to infinity.

if $r \le -1$, then $\beta$ is undefined at $r = -1$, as $\frac{1}{1-1} = \frac{1}{0}$ undefined.
when $-2 \le r < -1$:

$\beta$ will be a negative value, and when summing negative values, they will oscillate between positive and negative increasing, so no limit exists.
Very Very extreme cases though.

In our Excel model for week 2, we looked at evaluating multi-period cash flows whilst also factoring in discounting, to find NPV, calculating next IRR and finding out financial instrument valuations varying across differing yield environments.







