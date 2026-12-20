# 5. Stochastic Rates

[Back to contents](../README.md)

We went over forward rates last week but here is a small reminder:

An FRA eliminates the uncertainty of a future change in rates by locking in a fixed rate, $f_{t_1, t_2}$ today for the future window, between time 1 and 2.

Spot rate: 

$$D(T) = \frac{1}{(1 + s_T)^T}$$

No arbitrage forward rate: 

$$(1 + f_{t_1, t_2})^{t_2 - t_1} = \frac{D(t_1)}{D(t_2)} = \frac{(1 + s_{t_2})^{t_2}}{(1 + s_{t_1})^{t_1}}$$

Not all contracts can be locked in via an FRA, instead we can model future rates as random variables. 

We have Random Variable $R(t, t + \Delta T) \sim N(\mu, \sigma^2)$
$E(R)$ represents the expected future interest rate, whilst $\sigma = \text{sd}(R)$ can measure volatility.

Contrary, $R$ existing below zero like on normal distribution, is plausible which other models such as gamma do not allow. 
Normal rates can also be decomposed into a deterministic mean and a random shock, $R(t, t + \Delta T) = \mu + \sigma Z$, $Z$ a standard normal random variable
This means that if we were to deposit $P$ at future time $t$ for lengh, $\Delta T$, we recieve:

$$P(t + \Delta T) = P e^{R(t, t+\Delta T)\Delta T} = P e^{(\mu + \sigma Z)\Delta T}$$

To find the probability terminal wealth exceeds a target, $K$:

```math
1 - \Phi(z^{\ast}), \quad z^{\ast} = \frac{\frac{1}{\Delta T}\ln(K/P) - \mu}{\sigma}
```

Lets do an example: Treasurer plans to place 250000 in 9 months into 3 month ($\Delta T = 0.25$) deposit.
3 month rate is: $R(0.75, 1.0) \sim N(0.044, 0.016^2)$
Lets first express our cash in terms of standard normal random varaible $Z$, at time $t = 1$

$$P(t=1) = 250000e^{0.25(0.044 + 0.016Z)} = 250000e^{0.011 + 0.004Z}$$

What is the chance of our portfolio exceeding 253.2k?

$$P(250000e^{0.25R} > 253200) = P(R > 0.0509)$$

standardise:

$$P(Z > 0.43) = 1 - \Phi(0.43) = 33.36\%$$

We use Log normal distribution when looking at $X = e^Y$, and $Y$ follows a normal distribution. They are strictly positive, and thus ideal for modelling growth.
For note: $E(e^Y) \neq e^{E(Y)}$
using Jensens inequality: $E(e^Y) > e^\mu$

Properties of Lognormal distribution: $X \sim \text{Lognormal}(\mu, \sigma^2)$,

$$E(X) = e^{\mu + 0.5\sigma^2}$$

$$E(X^n) = e^{n\mu + \frac{1}{2}n^2\sigma^2}$$

$$\text{Var}(X) = e^{2\mu + \sigma^2}(e^{\sigma^2} - 1)$$

Multiplying indepdent log normal distributions, are closed under multiplication, allowing easy multi-period compounding distributions:

$$\prod_{i=1}^n X_i = e^{\sum_{i=1}^n Y_i} \sim \text{Lognormal}\left(\sum_{i=1}^n \mu_i, \sum_{i=1}^n \sigma_i^2\right)$$

Putting this into practise:
From the other example: $P = £250,000$, $\Delta T = 0.25$, $R \sim N(0.044, 0.016^2)$:

we see $Y = 0.25R$, so $\mu_Y = E(Y) = 0.25(0.044) = 0.011$, $\sigma_Y = 0.25(0.016) = 0.004$
Growth factor $G = e^{\Delta T R} = e^{0.25R}$

Expected payout: 

$$E(250000 \cdot G) = 250000 e^{0.011 + 0.000016/2} = £252767.20$$

$$\text{Var}(G) = e^{2(0.011) + 0.000016}\left(e^{0.000016} - 1\right) \approx 0.000016$$

IF an investor deposits $£P$ at $t = 0$, and rolls the balance annually, for $n$ years. The first year rate $R_{[0,1]}$ is quoted today (deterministic), but $R_2, \dots, R_n$ are i.i.d. $\sim N(\mu, \sigma^2)$.
2 features isolate this to form closed form solutions, autocorrelation (rates across multiple years are positively correlated, and term increasing uncertainty: $\text{Var}(R_n)$ should increase as maturity time grows.

Cash at time $n$:

$$P_n = P e^{r_1} e^{R_2 + \dots + R_n}$$

where $e^{R_2 + \dots + R_n} \sim \text{Lognormal}((n-1)\mu, (n-1)\sigma^2)$

$$E(P_n) = P e^{r_1 + (n-1)\mu + \frac{1}{2}(n-1)\sigma^2}$$

Lets do an example for some context on this:

A deposit, $P = 100000$ at $t = 0$ for $n = 4$ years. $R_1$ continuously compounded rate $= 3.8\%$, with future rates as i.i.d., $N(0.042, 0.015^2)$

Lets first figure out our distribution for our growth factor

$S = R_2 + R_3 + R_4$:
The new mean is $3\mu$ so $3(0.042) = 0.126$. New variance is $3\sigma^2 = 3(0.015)^2 = 0.000675$.

$$e^S \sim \text{Lognormal}(0.126, 0.000675)$$

What is expected value of endownment's balance at the end of year 4: $E(P_4)$

We first calculate pure expectation not including variance: $100000e^{0.038 + 0.126} = 117821.43$, remember $0.038$ is $r_1$, $0.126$ is expected $R_2 + R_3 + R_4$.

The convexity adjustment term, $C = \frac{1}{2}(n-1)\sigma^2 = \frac{1}{2}(4-1)(0.015^2) = 0.0003375$

$$E(P_4) = P e^{r_1 + E(S) + C} = 100000e^{0.164 + 0.0003375} \text{ is roughly } £117861$$

What is the chance of our endowment exceeding 118500 after 4 years?

$$P(100000e^{0.038 + S} > 118500) \implies \text{isolate } S \text{ on LHS of inequality, } P(S > 0.132)$$

standardise: $P(Z > 0.22) = 1 - \Phi(0.22) = 41.3\%$

Discrete Time Stochastic Models:

Deposits $P$, growing over $n$ years:

$$P S_n = P \prod_{i=1}^n (1 + R_i)$$

$R$ is i.i.d. with mean $\mu$, variance $\sigma^2$

$$E(P S_n) = P(1 + \mu)^n$$

$$\text{Var}(P S_n) = P^2\left[\big((1 + \mu)^2 + \sigma^2\big)^n - (1 + \mu)^{2n}\right]$$

Then is when rates are not continuous to overcome flaws of i.i.d. assumptions.

Commercial Context:
Because real interest rates often show traits of mean reversion, & stochastic volatility, advanced continuous time models may be used, including Vasicek & HW Model, OR the HJM Framework.

Now lets look at 2 exercises from the problem set:

Question 2:
<img width="1341" height="642" alt="image" src="https://github.com/user-attachments/assets/9db0b7c8-0147-452c-9d56-474ee40029d6" />

$r_1 = 3\%$, $p_1 = 0.3$
$r_2 = 3.5\%$, $p_2 = 0.7$
$g(R) = e^R$

$$E(R) = \sum_i p_i r_i = p_1 r_1 + p_2 r_2$$

$$(0.3)(0.03) + 0.7(0.035) = 3.35\%$$

B: using $g(r) = e^r$

$$e^{E(R)} = e^{0.0335} = 1.034$$

C: finding $E(e^R)$

$$E(e^R) = \sum_i p_i e^{r_i} = p_1 e^{r_1} + p_2 e^{r_2}$$

$$0.3e^{0.03} + 0.7e^{0.035} = 1.034$$

D:

$$E(e^R) \ge e^{E(R)}$$

they are not always the same:
Also proven using Jensen's Inequality.

Question 4:
<img width="1423" height="821" alt="image" src="https://github.com/user-attachments/assets/02293c70-2a6f-4513-8cea-5d2982ed810b" />

$P = 1000$, $X \sim \text{Lognormal}(\mu, \sigma^2)$, $X = e^Y$ where $Y \sim N(\mu, \sigma^2)$
$1 + R \sim \text{Lognormal}(0.03, 0.01^2)$

A:
i: $V_1 = (1+R)P = 1000(1+R)$

$$V_1 \sim \text{Lognormal}(\ln(1000) + 0.03, 0.01^2)$$

ii: $E(V_1) = E((1+R)P) = P \cdot E(1+R) = P e^{\mu + \frac{1}{2}\sigma^2}$

$$1000\left(e^{0.03 + \frac{1}{2}(0.01)^2}\right) = 1000e^{0.03005} \implies E(V_1) = 1030.51$$

B:
Letting $R$ be a continuously compounded rate:
$R \sim N(0.03, 0.01^2)$

$$V_1 \sim \text{Lognormal}(\ln(1000) + 0.03, 0.01^2)$$

In the Excel Model, I ran a 500 trial Monte Carlo Simulation of annual compounding under normally-distributed interest. I Summarised the wealth dispersion, and plotted a percentile frequency histogram. Find it through the main page.
$$E(V_1) = 1000 e^{0.03 + \frac{1}{2}(0.01)^2}$$

$$E(V_1) = 1000e^{0.03005} = 1030.51$$



