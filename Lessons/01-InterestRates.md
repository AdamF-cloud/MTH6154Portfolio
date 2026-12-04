# 1. Interest rates

[Back to contents](../README.md)

## Summary
Context: 

Central Banks (Federal Reserve, ECB, BoE) set official base rates for borrowing. The base rate is primarily an overnight deposit rate. Select financial institutions are able to deposit overnight at this rate receiving set interest on funds in the bank overnight. 

We use SONIA, the Sterling Overnight Index Average, as the UK's risk-free overnight interbank benchmark rate. Before this we used to use LIBOR. 

Other institutions are able to borrow, and lend through these banks, creating a spread, measured in BP Basis Points.

Basis points are defined as $1\text{ bp} = 0.01\% = 0.0001$

1: 
We have an annual nominal rate, $r$. The amount of times an interest compounds, $n$. And our initial payment $P$

 We will gain After 1 year: 

$$P\left(1 + \frac{r}{n}\right)^n$$

 After now $T$, years we will gain: 

$$P\left(1 + \frac{r}{n}\right)^n \times \dots \times \left(1 + \frac{r}{n}\right)^n = P\left(1 + \frac{r}{n}\right)^{nT}$$

Example 1
As of 04/11/26, the Base Rate set by the BoE is 3.75.
Bank A, paying £10 million for a 1 day deposit will earn tomorrow:

$$10\text{m}\left(1 + \frac{3.75\%}{365}\right)^{1} = £10,001,027.40$$

At $3.75\% = r$, in 2 years time he will earn, with interest compounding every 6 months:

$$10\text{m}\left(1 + \frac{3.75\%}{2}\right)^{2 \times 2} = £10,771,358.66$$

If a client deposits £10m at Bank A at 3.72%, which Bank A places at the BoE at 3.75%, A earns a risk-free spread of 

$$\text{Spread} = 3.75\% - 3.72\% = 0.03\% = 3\text{ bp}$$

If we are to let $n$ compound every minute, what about every second, millisecond, what happens? Increasing $n$ to infinity gives us the limit. 

$$\lim_{n \to \infty} P\left(1 + \frac{r}{n}\right)^{nT} = P e^{rT}$$

We should be questioning the point of nominal rates with different frequencies, and standardise them to the net percentage increase over 1 year, we show this through effective annual rate given by:

$$r_{\text{eff}} = \left(1 + \frac{r}{n}\right)^n - 1$$

For a continuously compounding rate: 

$$r_{\text{eff}} = e^r - 1$$

2: Variable rates & Yield Curve

Rates may continuously vary over time, and will follow a differential equation

$$\frac{P'(t)}{P(t)} = r(t) \implies P(t) = P(0) e^{\int_0^t r(s)\,ds}$$

we can take this average of $r(t)$ as $\overline{r}(t) = \frac{1}{t}\int_0^t r(s)\,ds$, with $P(t) = P(0)e^{\overline{r}(t)t}$
and also apply this to an effective rate horizon 

$$r_{\text{eff}}(T) = e^{\overline{r}(T)} - 1$$

Example to use everything we have done.

An investor deposits £2000 ($P(0) = 2000$) for $t = 3$ years, into a bond paying: $r(t) = 0.03 + 0.02t$
We want to find our average yield curve, and how much we will earn at $P(3)$

$$\overline{r}(3) = \frac{1}{3} \int_0^3 (0.03 + 0.02u) \, du = \frac{1}{3} \left[ 0.03u + 0.01u^2 \right]_0^3 = \frac{1}{3} \big( 0.03(3) + 0.01(9) \big) = \frac{0.18}{3} = 0.06 \quad (6.0\%)$$

$$P(3) = P(0)e^{\overline{r}(3) \times 3} = 2{,}000 e^{0.06 \times 3} = 2{,}000 e^{0.18} = £2,394.43$$

We could also find our effective annual rate: 

$$r_{\text{eff}} = e^{\overline{r}(3)} - 1 = e^{0.06} - 1 \approx 1.061837 - 1 = \mathbf{6.18\%}$$

We can analyse inflation, through CPI or RPI to see how much the value of our money decreases over time. Whilst our investment may grow at 

$1 + r_{\text{eff}}$, we also lose value through inflation at $1 + r_{\text{inf}}$. Dividing that gives us our effective growth formula $1 + r_{\text{real}} = \frac{1 + r_{\text{eff}}}{1 + r_{\text{inf}}}$, from which we can subtract $1$ to show $r_{\text{real}} = \frac{r_{\text{eff}} - r_{\text{inf}}}{1 + r_{\text{inf}}}$
See the accompanying spreadsheet for a worked inflation example.

Here are some solved exercises from problem sheet 1:

Q4: <img width="1048" height="707" alt="image" src="https://github.com/user-attachments/assets/9ef1c5d0-cea0-4285-b399-c9d2c78d0214" />

$$r(t) = r_{\infty} + (r_0 - r_{\infty})e^{-\lambda t}$$

A: finding $r(0)$: we let $t = 0$, $r_{\infty} + (r_0 - r_{\infty})e^{0} = r_{\infty} + (r_0 - r_{\infty})(1) = r_0$

$\lim_{t \to \infty} r(t)$: $e^{-\lambda t}$ goes to $0$ as $t$ goes to $\infty$, so $r_{\infty} + (r_0 - r_{\infty})(0) = r_{\infty}$

As $e^{-\lambda t}$ decays, we start at $r_0$ then moves towards $r = r_{\infty}$.
A graph would look like an exponential graph, at $t = 0$ is $r_0$, then either increases to $r_{\infty}$ if $r_0 < r_{\infty}$, or decreases if $r_0 > r_{\infty}$.

B: $\overline{r}(t) = \frac{1}{t}\int_0^t r(s)\,ds$, $\overline{r}(t) = \frac{1}{t}\int_0^t \left(r_{\infty} + (r_0 - r_{\infty})e^{-\lambda s}\right)ds$

$$\overline{r}(t) = \frac{1}{t} \left[ r_{\infty}s - \frac{r_0 - r_{\infty}}{\lambda} e^{-\lambda s} \right]_0^t$$

$$\overline{r}(t) = \frac{1}{t}\left(r_{\infty}t - \frac{(r_0 - r_{\infty})e^{-\lambda t}}{\lambda} + \frac{r_0 - r_{\infty}}{\lambda}\right)$$

$$\overline{r}(t) = r_{\infty} + \frac{r_0 - r_{\infty}}{\lambda t}\left(1 - e^{-\lambda t}\right)$$

C: $\lim_{t \to 0} \overline{r}(t) = r_{\infty} + (r_0 - r_{\infty})\lim_{t \to 0}\frac{1 - e^{-\lambda t}}{\lambda t}$

as reaches $0/0$, use L'Hôpital's: differentiate numerator: $\lambda e^{-\lambda t}$, differentiate denominator: $\lambda$.

$$\lim_{t \to 0} \frac{\lambda e^{-\lambda t}}{\lambda} = 1$$

$$\lim_{t \to 0} \overline{r}(t) = r_{\infty} + (r_0 - r_{\infty})(1) = r_0$$

$\lim_{t \to \infty} \overline{r}(t) = r_{\infty} + (r_0 - r_{\infty})(0)$ as $e^{-\lambda t}$ goes to zero as $t \to \infty$, so $= r_{\infty}$

differentiate to get $\overline{r}'(t)$, quotient rule: $u = 1 - e^{-\lambda t}$, $u' = \lambda e^{-\lambda t}$, $v = t$, $v' = 1$.

quotient rule: $\frac{u'v - v'u}{v^2}$: plug in to get:

$$\overline{r}'(t) = \frac{r_0 - r_{\infty}}{\lambda} \cdot \frac{\lambda e^{-\lambda t}(t) - (1 - e^{-\lambda t})(1)}{t^2} = \frac{r_0 - r_{\infty}}{\lambda t^2}\left((1 + \lambda t)e^{-\lambda t} - 1\right)$$

Right side $< 0$, so if $r_0 < r_{\infty}$, $r_0 - r_{\infty} < 0$, $\overline{r}(t)$ is strictly increasing.
If $r_0 > r_{\infty}$, then $\overline{r}(t)$ is strictly decreasing.
The shape mirrors $r(t)$, however $\overline{r}(t)$ reaches $r_{\infty}$ more gradually as it averages all rates.

D: Somewhat yes: mostly upwards or downwards sloping dependent on rates comparative to long term expectations, $\overline{r}(t)$ is also mostly accurate. 
However as $\overline{r}(t)$ can only move in 1 direction, any humps or dips which can occur due to disparity in yields for maturities are not shown.

E: To find Maximum: $\overline{r}'(t) = 0$

$$\frac{r_0 - r_{\infty}}{\lambda t^2}\left((1 + \lambda t)e^{-\lambda t} - 1\right) = 0$$

left side can never be equal to zero as numerator is never equal to zero ($r_0 \neq r_{\infty}$), denominator $t$, and $\lambda > 0$.
on the right, can never really be zero either as $t$ cannot be zero. You can also look at the Taylor expansion of $e^{\lambda t}$, strictly positive.

F: find $r'(t) = -\lambda(r_0 - r_{\infty})e^{-\lambda t}$

we can see $r(t) - r_{\infty} = (r_0 - r_{\infty})e^{-\lambda t}$, so:

$$r'(t) = \lambda(r_{\infty} - r(t))$$

Differential equation above can show mean reversion.

Question 6: <img width="1027" height="213" alt="image" src="https://github.com/user-attachments/assets/c0a78918-a187-468f-bf97-e29e9c0d7719" />

using $r_{\text{eff}} = \left(1 + \frac{r}{n}\right)^n - 1$

A: $r = 0.234$, $n = 365$

$$r_{\text{eff}, A} = \left(1 + \frac{0.234}{365}\right)^{365} - 1 = 1.2635 - 1 = 0.2635 = 26.35\%$$

B: $r = 0.235$, $n = 12$

$$r_{\text{eff}, B} = \left(1 + \frac{0.235}{12}\right)^{12} - 1 = 1.2620 - 1 = 0.2620 = 26.20\%$$

C: $r = 0.242$, $n = 1$

$$r_{\text{eff}, C} = (1 + 0.242)^1 - 1 = 24.2\%$$

Effective, $C < B < A$ for borrowing, as $C$ is the lowest.

Through the main page you can view my Excel file, with we went over modelling:
Interest rates & compound simple interest, discrete compounding. We then branched into continuous compounding, converting between normal to effective annual rates.

[01-InterestRates.xlsx](/01-InterestRates.xlsx): what it
does, which cells to change and what to look at.
