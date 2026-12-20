[Back to contents](../README.md)

Week 3: Immunisation

We looked at in week 2, how to evaluate cash flows, with a fixed interest rate. In reality, interest rates can fluctuate, causing the NPV of a portfolio to rise, or fall. 
This exposure is called market risk, which we can try to protect against, through structuring assets and liabilities.

Definitions:
Immunisation: Protecting a portfolio against interest rate shifts.
Hedging: Equivalent term, used in banking & trading
Delta: $\text{NPV}'(r)$, measuring sensitivity to small rate changes. $\text{NPV}'(r) = 0$ implies delta neutral.
Gamma: $\text{NPV}''(r)$, measuring curvature. $\text{NPV}''(r) > 0$ implies portfolio gains value when rates move in either direction.

Zero Order- Immunisation, meaning at todays rate the assets have equal present value,

$$\text{NPV}(r_0) = 0$$

first order immunisation, where there is no sensitivity so small market rate shifts

$$\text{NPV}'(r_0) = 0 \quad \text{and} \quad \text{NPV}(r_0) = 0$$

Redington Immunisation, where alongside first order immunisation, shifts in either direction generate returns $> 0$.

$$\text{NPV}''(r_0) \ge 0, \quad \text{NPV}'(r_0) = 0 \quad \text{and} \quad \text{NPV}(r_0) = 0$$

Note: We use a taylor approximation of $\text{NPV}(r_0)$ to describe behaviour near $r_0$, and this implies we could be analysing near local minima. Interest rates jumping by a large amount can leave $\text{NPV}(r)$ function to behave unpredictably.

Lets go through an example:

We borrow 120000 today, and pay back around 2785 monthly for 4 years, at $r = 5.4\%$, $0.0045$ monthly.
Lets check if we are zero order immune:
first: let $\beta = \left(1 + \frac{r}{12}\right)^{-1}$

$$\text{NPV}(0.054) = 120000 - 2785 \sum_{k=1}^{48} \beta^k = 120000 - 2785 \cdot \frac{\beta(1 - \beta^{48})}{1 - \beta} \approx 0$$

Differentiate $\text{NPV}(r)$ to check for first order immunisation, 

$$\frac{d}{dr}\left(\beta^k\right) = \frac{d}{dr}\left(1 + \frac{r}{12}\right)^{-k} = -\frac{k}{12}\left(1 + \frac{r}{12}\right)^{-k-1}$$

therefore 

$$\text{NPV}'(r) = \frac{2785}{12} \sum_{k=1}^{48} k\left(1 + \frac{r}{12}\right)^{-k-1}$$

which is greater than zero when $r = 0.054$ our market rate.

Continuous vs Discrete Rates.
Using continuous compounding vs lets say annual compounding will have raw delta/gamma values differing numerically, however conditions for immunisation are completely independent with regards to compounding.

Let team A use continuous compounding: $r_a$, Team B using annual compounding $r_b$.

assuming an arbitrage free market, 

1 year discount factors match: $e^{-r_a} = \frac{1}{1+r_b}$, implies $r_a = \ln(1+r_b)$.
Differentiating, leads us with: $\frac{dr_a}{dr_b} = \frac{1}{1+r_b}$
As discount factors match, $\text{NPV}(r_a) = \text{NPV}(r_b)$, for any sequence of cashflows $c_1, \dots, c_n$

Lets show in regards to first order immunisation.
Through differentiation:

$$\text{NPV}'(r_b) = \frac{\text{NPV}'(r_a)}{1+r_b}$$

We can see that they are going to report different delta, however there is a point where they both agree, that when $\Delta_a$ is zero, $\Delta_b$ is zero.

We can differentiate again to look at Gamma, or $\text{NPV}''(r)$:

$$\text{NPV}''(r_b) = \frac{\text{NPV}''(r_a)}{(1+r_b)^2}$$

As both NPV functions are positive, $\text{NPV}''(r_a) \ge 0$ implies $\text{NPV}''(r_b) \ge 0$

Putting this into practice through an example:

Looking portfolio: $-1000$ at $t = 0$, $2200$ at $t = 1$, and $-1210$ at $t = 2$.
A uses continuous rate $r_a = \ln(1+r_b)$
B uses annual rate $r_b$.
In this example $r_b$ is $5\%$, so $r_a = 4.8\%$.

calculating B's Delta, we can see that:

$$\text{NPV}'(r_b = 0.05) = -\frac{1(2200)}{1.05^2} + \frac{2(1210)}{1.05^3} = 95.05$$

$$\text{NPV}'(r_a = \ln(1+0.05)) = -1(2200)e^{-r_a} + 2(1210)e^{-2r_a} = 99.8$$

We can see their delta's do not agree, about being delta neutral

However at equilibrium, $r_b = 0.10$,
We can see that:

$$\text{NPV}(r_b = 0.1) = -1000 + \frac{2200}{1.1} - \frac{1210}{1.1^2} = 0$$

whilst 

$$\text{NPV}(r_a = \ln(1.10)) = -1000 + 2200e^{-r_a} - 1210e^{-2r_a} = 0$$

also.
At $r_b = 0.1$, we can see that both desks can agree about the portfolio being delta neutral.

[Note: Both desks also show gamma / $\text{NPV}''(r) < 0$, so they are not Redington immune]

Separating Assets and Liabilities:

We can split $\text{NPV}(r)$ into $\text{NPV}_+(r) - \text{NPV}_-(r)$
through differentiation (twice) we get:

$$\text{NPV}'(r) = \text{NPV}_+'(r) - \text{NPV}_-'(r)$$

and

$$\text{NPV}''(r) = \text{NPV}_+''(r) - \text{NPV}_-''(r)$$

Redington immunity implies the 3:

$$\text{NPV}_+(r) = \text{NPV}_-(r)$$

$$\text{NPV}_+'(r) = \text{NPV}_-'(r)$$

$$\text{NPV}_+''(r) = \text{NPV}_-''(r)$$

Duration:

Looking at $\text{NPV}_+(r) =$ the sum of positive cashflows:

$$\sum_{i=1}^n C_i e^{-rt_i}$$

We can compute the derivative:

$$\text{NPV}_+'(r) = -\sum_{i=1}^n t_i C_i e^{-rt_i}$$

This will come in handy shortly,

We can now look at duration, $\tau$ as the weighted average of all payment times, also weighted by the PV of each cashflow,

$$\text{so } \frac{\sum_{i=1}^m t_i C_i D(t_i)}{\sum_{i=1}^m C_i D(t_i)} = \frac{\sum_{i=1}^m t_i C_i D(t_i)}{\text{NPV}}$$

We can actually see that the numerator is $-\text{NPV}_+'(r)$

$$\text{So } \tau_+ = \frac{-\text{NPV}_+'(r)}{\text{NPV}_+(r)}$$

We can further push this to effective duration, where lets say nominal interest rate $r$ is compounded $n$ times per year,

$$\tau_{\text{eff}} = \frac{\tau}{1 + \frac{r}{n}}$$

Convexity: For any cash flow with its present value $> 0$, the convexity is the 2nd derivative of present value, with respect to interest rate:

$$C = \frac{V''(r)}{V(r)}$$

expressing this as sums: 

$$C = \frac{\sum_{i=1}^m t_i^2 C_i e^{-rt_i}}{\sum_{i=1}^m C_i e^{-rt_i}}$$

We can combine our ideas of immunisation (Redington) & Convexity:

Using a taylor expansion around $r_0$, we see that:

$$V(r_0 + \varepsilon) \approx \frac{1}{2} V_A(r_0)(C_A - C_L)\varepsilon^2$$

This gives us the last property of Redington Immunisation, where asset convexity is at least liability convexity.

$$C_A \ge C_L \implies \text{NPV}_+''(r_0) \ge \text{NPV}_-''(r_0)$$

Now, lets look at 2 solved exercise examples:

Question 3: 
$r_0 = 0.07$, $D(t) = \frac{1}{e^{r_0 t}} = e^{-0.07t}$
$`\text{NPV}_{-}`$: $20\text{m}$, $t=10$. $40\text{m}$, $t=15$.
$`\text{NPV}_{+}`$: $Q\text{m}$, $t=0$. $P\text{m}$, $t=25$.

A: Finding $P, Q$ for first order immunisation:
duration $\tau = \frac{-\text{NPV}'(r)}{\text{NPV}(r)}$
$`\tau_{+} = \tau_{-}`$, $`\text{NPV}_{+}(0.07) = \text{NPV}_{-}(0.07)`$

$$\text{NPV}_-(0.07) = 20e^{-0.07(10)} + 40e^{-0.07(15)} = 20e^{-0.7} + 40e^{-1.05}$$

Plug in calculator to get: $23.929$
Find: $-\text{NPV}_-'(0.07) = \sum t_i C_i e^{-rt_i}$

$$10(20)e^{-0.7} + 15(40)e^{-1.05} = 200e^{-0.7} + 600e^{-1.05}$$

$309.3$, $\tau_- = \frac{309.3}{23.929} \approx 12.92$ years.

For $`\text{NPV}_{+}`$, $`\tau_{+}`$,
time $t=0$, present value $Qe^{-0.07(0)} = Q$

$$\text{NPV}_+(0.07) = Q + Pe^{-0.07(25)} \quad \text{EQ(1)}$$

Differentiate: $-\text{NPV}_+'(0.07) = 0(Qe^0) + 25Pe^{-1.75}$.

$$\tau_+ = \frac{25Pe^{-1.75}}{Q + Pe^{-1.75}} \quad \text{EQ(2)}$$

$$\text{EQ(1)}: Q + Pe^{-1.75} = 23.929$$

$$\text{EQ(2)}: \frac{25Pe^{-1.75}}{Q + Pe^{-1.75}} = 12.92$$

Solve simultaneously: $P = 71.19$ (million), $Q = 11.56$ (million)

B: Calculate convexity:
$C = \frac{V''(r)}{V(r)}$:
$C_A \ge C_L$ implies: $`\text{NPV}_{+}''(r_0) \ge \text{NPV}_{-}''(r_0)`$
Find $`V_{-}''(r)`$:

$$V_-''(0.07) = 10^2(20)e^{-0.7} + 15^2(40)e^{-1.05} = 4142.61$$

$$C_L = \frac{4142}{23.92} \approx 173 \text{ years}^2$$

$V_+''(r_0)$:

$$V_+''(0.07) = 0 + 25^2 P(e^{-1.75}) = 625 \times 12.37 = 7731.99$$

$$C_A = \frac{7731.99}{23.92} = 323.12$$

$C_A > C_L$, these values of $P$ achieve Redington Immunisation.

C: If the fund owned 5 year ZCB, instead of 25, the duration+ = 

$$\frac{5Pe^{-0.07(5)}}{Q + Pe^{-5r_0}}$$

It would not match the liability duration of $\tau_-$, $12.92$ years. as $\tau_+ \le 5 < (12.92 = \tau_-)$
Cannot achieve first order immunisation.

Question 6: 
<img width="1651" height="376" alt="image" src="https://github.com/user-attachments/assets/2e35574c-9fad-4fdd-997c-fb08d5f3db3a" />

$r_0 = 0.1$, so $D(t) = (1.1)^{-t}$
$\text{NPV}_-$ : $20000$ at $t = 3.5$, $18000$ at $t = 6$

$\text{NPV}_+$ : $P_4$ ZCB, PV $V_4 = P_4(1.1)^{-4}$, $P_7$ ZCB $V_7 = P_7(1.1)^{-7}$

Now: PV of $`\text{NPV}_{-}(0.1) = 20000(1.1)^{-3.5} + 18000(1.1)^{-6} = 24487.54`$
$`\text{NPV}_{-}'(0.1) = -3.5(20000)(1.1)^{-4.5} - 6(18000)(1.1)^{-7} = -101007.02`$

$$\text{NPV}_+ = V_4 + V_7 = 24487.54 \quad \text{EQ(1)}$$

$$-\text{NPV}_+' = \frac{1}{1.1}(4V_4 + 7V_7) = 101007.02 \quad \text{EQ(2)}$$

Solve simultaneously for $V_4, V_7$: 
$V_4 = 20101.69$
$V_7 = 4385.85$

$$\text{NPV}_-''(r) = \sum_{i=1}^t t_i\left(t_i + \frac{1}{m}\right) C_i \left(1 + \frac{r}{m}\right)^{-mt_i - 2}$$

$$\text{NPV}_-''(0.1) = \left(\frac{1}{1.1}\right)^2 \big(3.5(4.5)(14327.08) + 6(7)(10160.53)\big) = 539167$$

$$\text{NPV}_+''(0.1) = \left(\frac{1}{1.1}\right)^2 \big((4)(5)(20101.69) + 7(8)(4385.85)\big) = 535240$$

$C_A < C_L$, strictly lower convexity meaning Redington immunisation is not achieved.

In our Excel Model, which you can find on the main page analysis duration, convexity, to find out whether cash flows are Redington Immune. Also built an asset portfolio that matches present value & future liabilities.








