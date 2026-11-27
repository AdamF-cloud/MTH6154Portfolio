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






