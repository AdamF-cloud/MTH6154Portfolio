[Back to contents](../README.md)

Companies can raise money through issuing equity of their company, shares, or through debt, (bonds).

Bonds, unlike loans are tradable securities divided into thousands of contracts on secondary markets. There are different types of bonds issued by companies or governments.
Every standard bond contract has a few parameters, including:

(F) Face Value, principal amount used to calculate payments
(T) Maturity, final date of expiry of the bond when the last payment occurs
(c) coupon rate, annualised percentage of face value paid as interest
(m) frequency, coupons paid $m$ times a year
(R) Redemption rate, fraction of face value returned at maturity ($T$), payment of $R \cdot F$

Lets do an Example:

4 year bond, Face value of 500, semi-annual coupon rate of 4.4% annually. We also have a redemption rate of 104%.

Semi-annual payments mean $m = 2$, with 8 coupon payments 

$$C = \frac{c}{m} \times F$$

So: 

$$\frac{0.044}{2} \times 500 = £11 \text{ for each coupon payment}$$

After 4 years what is the payment:
$RF = 1.04 \times 500 = 520$

What does our cashflow look like for the buyer?

$t = 0$ ($-V$, our purchase price)
at intervals, $0.5, 1.5, \dots, 3.5 = +£11$ each interval
at $t = 4$, $11 + 520 = 531$

Idea of Zero Coupon Bonds:

Imagine a bond where you get no coupons (immediate interest) and just receive the face value at $T$.
$C = 0$.

Yield of a Bond: We can write it as its annualised return, as a %.

$$\text{Yield} = \frac{1}{T} \cdot \frac{F - P}{P}$$

In months: $\frac{12}{m} \times \frac{F - P}{P}$ In Days: $\frac{365}{d} \times \frac{F - P}{P}$

Arbitrage principle: 
An arbitrage is a zero net cost portfolio that will always have zero chance of $P(T) < 0$ [always $P(T) \ge 0$], and in 1 future possible state $P(T) > 0$.

However, the law of one price suggests that no arbitrage in a frictionless market, 2 portfolios generating the same future cash flows, must be the same price today.

Putting this into maths:

A no-arbitrage price of a zero, paying $F$ at time $T$, has a price:

$$V_t = D(T)F$$

meaning, for a unit zero coupon bond ($F = 1$), its fair price is identical to its discount factor, so $V_t = D(T)$

Lets do an example:

A 9 month zero coupon treasury bill has $F = 1000$, and trades at $P = 964$

What is its annualised yield? 

using $\frac{12}{m} \times \frac{F - P}{P}$, 

$$\frac{12}{9} \times \frac{1000 - 964}{964} = 4.98\%$$

We can look at a coupon paying bond as economically identical to a portfolio of zero coupon bonds, maturing at each date $t_i$ + $t_n$ final maturity.

We can use this to write the fair price of a coupon bond to:

$$V = \sum_{i=1}^n D(t_i)C_i + D(t_n)(RF) = \sum_{i=1}^n V_{t_i}C_i + V_{t_n}(RF)$$

we can say $V_{t_i} = D(t_i)$ is the market price of a ZC bond expiring at time $t$.

Finding the yield for a 2 year bond, face value $F = 200$, annual coupons of 5%, redemption at $R = 1$ quoted at $P_0$ price £196.20. Market rate 5.5% 

The idea is we want to turn $r$ into a quadratic through a substitution, to find the root and the bond price
lets make the subsitution $\beta = \frac{1}{1+r}$, turning our general formulae from

$$P_0 = \frac{C}{1+r} + \frac{C+F}{(1+r)^2}$$

into:
$\beta = \frac{1}{1+r}$ so:

$$P_0 = C\beta + (C+F)\beta^2$$

$$196.2 = \frac{10}{1+r} + \frac{10+200}{(1+r)^2} \implies 196.2 = 10\beta + 210\beta^2$$

taking the positive root of $\beta = 0.943$, so $r = 6.04\%$

$6.04\% > 5.5\%$ implies good investment

Interest rates can depend on the maturity of the loan, due to supply and demand horizons. This structure is called the term structure of interest rates. To compare different rates and maturities, we can convert $r_T$ (annualised simple nominal rates) into spot rates, $s_T$.

Formulae:

$$(1 + s_T)^T = 1 + r_T T \implies s_T = (1 + r_T T)^{1/T} - 1$$

We can write a discount factor in terms of spot rates

$$D(T) = (1 + r_T T)^{-1} = \frac{1}{(1 + s_T)^T}$$

There are also instantaneous spot rates, $s'_T$

$$e^{s'_T T} = 1 + r_T T \implies s'_T = -\frac{1}{T} \ln(V_T)$$

reminder: $V_T$ is the discount factor at maturity $T$.

Forward rate agreements:

A FRA, from future $n_1$ to $n_2$, a binding contract that at $t = 0$, the effective interest rate for a deposit or loan is fixed starting and ending at $(n_1, n_2)$.
the fair forward rate does not guess the future interest rate, but locks it in. The fair forward rate is not a forecast either.

forward rate: $f_{n_1, n_2}$

$$(1 + f_{n_1, n_2})^{n_2 - n_1} = \frac{(1 + s_{n_2})^{n_2}}{(1 + s_{n_1})^{n_1}} = \frac{V_{n_1}}{V_{n_2}}$$

Re arrange to isolate $f_{n_1, n_2}$

For a sequence of dates, compounding across sub intervals, must be compounding across the entire span, for arbitrage not to arise.

$$\prod_{i=1}^{j-1} (1 + f_{n_i, n_{i+1}})^{n_{i+1} - n_i} = (1 + f_{n_1, n_j})^{n_j - n_1}$$

It should not matter whether you invest your money into one long period or several shorter periods and re-invest, you should end up with the same final value.

Doing an Example:

A 1 year spot rate is 3.5%, 4 year spot rate, $s_4$ is 4.4 and 2 years from 4 to 6 is $f_{4,6}$ is 5.1%.

Find the fair 3 year forward rate from y1 to y4:

$$(1 + f_{1,4})^{4-1} = \frac{(1 + s_4)^4}{(1 + s_1)^1} = \frac{(1.044)^4}{1.035} = 1.14$$

so $f_{1,4} = 1.14^{1/3} - 1 = 0.047 = 4.7\%$.

Lets find the 6 year spot rate:

$$(1 + s_6)^6 = (1 + s_4)^4(1 + f_{4,6})^2 = (1.044)^4 \times (1.051)^2 = 1.31 \implies s_6 = (1.31)^{1/6} - 1 = 0.0463$$

Now lets look at solving 2 questions from the excercise

Question 5:
<img width="1688" height="551" alt="image" src="https://github.com/user-attachments/assets/16966a15-9933-4976-bb91-3bdd5acef62b" />

$L_1, L_2, L_3$ are: 3.5%, 4%, 4.7%, 

$$s_t = (1 + t \cdot L_t)^{1/t} - 1$$

$$(1 + s_{t_2})^{t_2} = (1 + s_{t_1})^{t_1}(1 + f_{t_1, t_2})^{t_2 - t_1}$$

A: Find spot rates: 
$t = 1$: $L_1 = 0.035$: $s_1 = (1 + 0.035)^1 - 1 = 3.5\%$
$t = 2$: $L_2 = 0.04$: $s_2 = (1.08)^{1/2} - 1 = 3.9\%$
$t = 3$: $L_3 = 0.047$: $s_3 = (1.141)^{1/3} - 1 = 4.50\%$

Find forward rate $f_{3,4}$. Use a trick after re-arranging forward price formula:

$$(1 + f_{3,5})^2 = (1 + f_{3,4})(1 + f_{4,5})$$

re- arrange: 

$$1 + f_{3,4} = \frac{(1 + f_{3,5})^2}{1 + f_{4,5}}$$

$$\frac{(1.05)^2}{1.049} - 1 = 1.051 - 1 = 5.1\%$$

to get $s_4$: $(1 + s_3)^3 = 1.141$, $1 + f_{3,4} = 1.051$, 

$$(1 + s_4)^4 = (1 + s_3)^3 \times (1 + f_{3,4}) = 1.141 \times 1.051 = 1.199$$

$$(1.199)^{1/4} - 1 = 4.65\%$$

C: PV:

$$\frac{100}{(1 + s_3)^3} + \frac{100}{(1 + s_4)^4}$$

$$\text{PV} = \frac{100}{1.141} + \frac{100}{1.199} = 171.03$$

Question 9:
<img width="1516" height="507" alt="image" src="https://github.com/user-attachments/assets/a43ef489-9d4e-4bf5-98be-49e130e91558" />

An Arbitrage opportunity is a trading strategy which is guaranteed to generate a positive profit with no risk.
in mathematical terms, this means: zero cost today, $V(0) = 0$,
in all states, $V(T) \ge 0$, 
And state: $V(T) > 0$

The law of one price:

Any 2 assets or portfolios with identical cash flows in each state of the world must trade at the exact same price today.

$$X_A(t) = X_B(t) \text{ for all } t > 0 \implies V_A(0) = V_B(0)$$

What are the conditions required for the no-arbitrage assumption to hold:
relies on the idea that if there is an occurrence of mispricing, someone will immediately buy the under priced asset, and sell the over-priced asset, until supply and demand push back into alignment. Some other assumptions can include: No transaction costs, Unrestricted short selling, and equal borrowing and lending rates. These 3 assumptions often dont hold in real time financial markets.

In Excel I priced Zero Coupon Bonds, using spot yield curves; features of a bond & using discounting. Also used Goal Seek to solve Yield to Maturity.








