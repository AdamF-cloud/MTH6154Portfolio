Bonds:

[Back to contents](../README.md)

Companies can raise money through issuing equity of their company, shares, or through debt, (bonds).

Bonds, unlike loans are tradable securities divided into thousands of contracts on secondary markets. There are different types of bonds issued by companies or governments.
Every standard bond contract has a few parameters, including:

(F) Face Value, principal amount used to calculate payments
(T) Maturity, final date of expiry of the bond when the last payment occurs
(c) coupon rate, annualised percentage of face value paid as interest
(m) frequency, coupons paid m times a year
(R) Redemption rate, fraction of face value returned at maturity (T), payment of R*F

Lets do an Example:

4 year bond, Face value of 500, semi-annual coupon rate of 4.4% annually. We also have a redemption rate of 10%.

Semi-annual payments mean m=2, with 8 coupon payments 

C = c/m * F:

So: 0.044/2 * 500 = £11 for each coupon payment:

After 4 years what is the payment:
RF F(1+R)= 1.04*500 = 520

What does our cashflow look like for the buyer?

t = 0 (-V, our purchase price)
at intervals, 0.5,1.5....,3.5 = +£11 each interval
at t=4, 11 + 520 = 531

Idea of Zero Coupon Bonds:

Imagine a bond where you get no coupons (immediate interest) and just recieve the face value at T.
C = 0.

Yield of a Bond: We can write it as its annualised return, as a %.

Yield = (1/T)(F-P)/P. In months: 12/m * (F-P)/P In Days: 365/d x (F-P)/P

Arbitrage principle: 
An arbitrage is a zero net cost portfolio that will always have zero chance of P(T) < 0 [always P(T)>=0], and in 1 future possible state P(T) > 0.

However, the law of one price suggests that no arbitrage in a frictionless market, 2 portfolios generating the same future cash flows, must be the same price today.

Putting this into maths:

A no-arbitrage price of a zero, paying F at time T, has a price:

V_t = D(T)*F
meaning, for a unit zero coupon bond (F = 1), its fair price is identitcal to its discoutn factor, so V_t = D(T)

Lets do an example:

A 9 month zero coupon treasury bill has F = 1000, and trades at P = 964

What is its annualised yield? 

using 12/m * (F-P)/p, 

12/9 * (1000 - 964)/964  = 4.98%.

We can look at a coupon paying bond as economically identical to a portfolio of zero coupon bonds, maturing at each date ti. + tn final maturity.

We can use this to write the fair price of a coupon bond to:

V = Sum(i=1 to n) D(Ti)Ci + D(Tn)(RF) = sum(i=1 to n) VtiCi(RF)
we can say Vti = D(ti) is the market price of a ZC bond expiring at time t.

Finding the yield for a 2 year bond, face value F =200, annual coupons of 5%, redemption at R = 1 quoted at p_o price £196.20. Market rate 5.5% 

The idea is we want to turn r into a quadratic through a substitution, to find the root and the bond price
lets make the subsitution beta = 1 + r, turning our general formulae from

po = C/1+r + (C+F)/(1+r)^2
into:
beta = 1/1+r so:
po = Cbeta + (C+F)b^2

196.2 = 10/1+r + (10+200)/(1+r)^2 -> 196.2 = 10beta + 210beta^2
taking the positive root of beta = 0.943, so r = 6.04%

6.04 > 5.5 implies good investment

Interest rates can depend on the maturity of the loan, due to supply and demand horizons. This structure is called the term structure of interest rates. To compare different rates and maturities, we can convert r_t (annualised simple nominal rates) into spot rates, s_t.

Formulae:

(1+s_t)^T = (1+rt)^T -> s_t = (1+r_tT)^1/T - 1

We can write a discount factor in terms of spot rates
D(T) = (1+r_tT)^-1 = 1/(1+S_t)

There are also instantaneous spot rates, s'_t

e^(s'_t) = 1+ r_tT implies s'_t = -1/T * LNn(V_t)
reminder: V_t is the discount factor at maturity T.

Forward rate agreements:

A FRA, from future n1 to n2, a binding contrat that at t= 0, the effective interest rate for a deposit or loan is fixed starting and ending at (n1,n2).
the fair forward rate does not guess the future interest rate, but locks it in. The fair forward rate is not a forecast either.

forward rate: F_n1,n2

(1+ f_n1,n2)^n2-n1 = (1+sn2)^n2/(1+sn_1)^n1 = Vn1/Vn2:
Re arrange to isolate f_n1,n2

For a sequence of dates, compounding across sub intervals, must be compounding across the entire span, for arbitrage not to arise.

i=1 to j PI (1 = f_ni,ni+1)^n1i+1 - ni = (1 + f_n1,nj)^nj-n1

It should not matter whether you invest your money into one long period or several shorter periods and re-invest, you should end up with the same final value.

Doing an Example:

A 1 year spot rate is 3.5%, 4 year spot rate, s4 is 4.4 and 2 years from 4 to 6 is f_4,6 is 5.1%.

Find the Fair 3 year spot rate from y1 to y4:

(1+f_1,4)^4-1 = (1+s4)^4/(1+s1)^1 = (1.044)^4/1.035 = 1.14

so f_1.4 = 1.14^1/3 - 1 = 0.047 = 4.7%.

Lets find the 6 year spot rate:

(1+s6)^6 = (1+s^4)^4(1+s^2)^2 = (1.044)^4 * ( 1.051)^2 =1.31 implies
s_6 = (1.31)^1/6 = 0.0463 

Now lets look at solving 2 questions from the excercise









