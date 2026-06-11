**Modeling (2.6)**

# Mixing Tank Problems Cheat Sheet {#mixing-tank-problems-cheat-sheet .unnumbered}

## General Mixing Formula {#general-mixing-formula .unnumbered}

Let $$Q(t)=\text{amount of solute in the tank at time }t.$$

The main setup is:

$$\frac{dQ}{dt}=c_{in}R_{in}-c_{out}R_{out}$$

where

$$c_{out}=\frac{Q(t)}{V(t)}$$

and

$$V(t)=V_0+(R_{in}-R_{out})t.$$

So the full formula becomes:

$$\frac{dQ}{dt}
=
c_{in}R_{in}
-
\left(\frac{Q(t)}{V_0+(R_{in}-R_{out})t}\right)R_{out}.$$

## Important Things to Remember {#important-things-to-remember .unnumbered}

- If fresh water flows in, then $c_{in}=0$.

- If the tank starts with pure water, then $Q(0)=0$.

- Initial amount is: $$Q(0)=\text{volume}\cdot \text{concentration}.$$

- If $R_{in}=R_{out}$, then volume stays constant: $$V(t)=V_0.$$

# Problem 1: Rinsing Dye from a Tank {#problem-1-rinsing-dye-from-a-tank .unnumbered}

A tank contains $200$ L of dye solution with concentration
$1\text{ g/L}$. Fresh water flows in at $2\text{ L/min}$, and the
mixture flows out at the same rate. Find the time when the concentration
reaches $1\%$ of its original value.

## Step 1: Define $Q(t)$ {#step-1-define-qt .unnumbered}

Let

$$Q(t)=\text{amount of dye in the tank at time }t.$$

Since the initial concentration is $1\text{ g/L}$ and the volume is
$200$ L,

$$Q(0)=200(1)=200.$$

## Step 2: Find the Volume {#step-2-find-the-volume .unnumbered}

Since

$$R_{in}=2$$

and

$$R_{out}=2,$$

we have

$$V(t)=200+(2-2)t=200.$$

So the volume stays constant.

## Step 3: Set Up the Differential Equation {#step-3-set-up-the-differential-equation .unnumbered}

Using

$$\frac{dQ}{dt}=c_{in}R_{in}-c_{out}R_{out},$$

we have fresh water coming in, so

$$c_{in}=0.$$

The concentration going out is

$$c_{out}=\frac{Q(t)}{200}.$$

Therefore,

$$\frac{dQ}{dt}
=
0(2)-\left(\frac{Q}{200}\right)(2).$$

So

$$\frac{dQ}{dt}=-\frac{Q}{100}.$$

## Step 4: Solve {#step-4-solve .unnumbered}

Separate variables:

$$\frac{dQ}{Q}=-\frac{1}{100}dt.$$

Integrate:

$$\ln|Q|=-\frac{t}{100}+C.$$

Exponentiate:

$$Q(t)=Ce^{-t/100}.$$

Use $Q(0)=200$:

$$200=Ce^0,$$

so

$$C=200.$$

Thus,

$$Q(t)=200e^{-t/100}.$$

## Step 5: Find the Time {#step-5-find-the-time .unnumbered}

Original concentration:

$$1\text{ g/L}.$$

One percent of the original concentration:

$$0.01\text{ g/L}.$$

Since the tank volume is $200$ L, the amount of dye at that time is

$$Q=200(0.01)=2.$$

Set

$$2=200e^{-t/100}.$$

Divide by $200$:

$$0.01=e^{-t/100}.$$

Take natural log:

$$\ln(0.01)=-\frac{t}{100}.$$

So

$$t=-100\ln(0.01).$$

Since

$$0.01=\frac{1}{100},$$

we get

$$t=100\ln(100).$$

Therefore,

$$\boxed{t=100\ln(100)\approx 460.5\text{ minutes}}.$$

$$\boxed{t\approx 7.7\text{ hours}}.$$

# Problem 2: Salt Water Entering Pure Water {#problem-2-salt-water-entering-pure-water .unnumbered}

A tank initially contains $120$ L of pure water. A mixture with
concentration $\gamma\text{ g/L}$ of salt enters at $2\text{ L/min}$,
and the well-stirred mixture leaves at the same rate. Find $Q(t)$, the
amount of salt in the tank at time $t$, and the limiting amount as
$t\to\infty$.

## Step 1: Define $Q(t)$ {#step-1-define-qt-1 .unnumbered}

Let

$$Q(t)=\text{amount of salt in the tank at time }t.$$

The tank starts with pure water, so there is no salt initially:

$$Q(0)=0.$$

## Step 2: Find the Volume {#step-2-find-the-volume-1 .unnumbered}

The tank starts with $120$ L.

Since

$$R_{in}=2$$

and

$$R_{out}=2,$$

we have

$$V(t)=120+(2-2)t=120.$$

So the volume stays constant.

## Step 3: Rate In {#step-3-rate-in .unnumbered}

The incoming concentration is

$$c_{in}=\gamma.$$

The incoming rate is

$$R_{in}=2.$$

Thus,

$$c_{in}R_{in}=\gamma(2)=2\gamma.$$

## Step 4: Rate Out {#step-4-rate-out .unnumbered}

The concentration inside the tank is

$$c_{out}=\frac{Q(t)}{120}.$$

The outgoing rate is

$$R_{out}=2.$$

Thus,

$$c_{out}R_{out}
=
\left(\frac{Q}{120}\right)(2)
=
\frac{Q}{60}.$$

## Step 5: Set Up the Differential Equation {#step-5-set-up-the-differential-equation .unnumbered}

Using

$$\frac{dQ}{dt}=c_{in}R_{in}-c_{out}R_{out},$$

we get

$$\frac{dQ}{dt}=2\gamma-\frac{Q}{60}.$$

Rewrite as a linear differential equation:

$$\frac{dQ}{dt}+\frac{1}{60}Q=2\gamma.$$

## Step 6: Solve Using Integrating Factor {#step-6-solve-using-integrating-factor .unnumbered}

The integrating factor is

$$\mu(t)=e^{\int \frac{1}{60}dt}.$$

So

$$\mu(t)=e^{t/60}.$$

Multiply both sides by $e^{t/60}$:

$$e^{t/60}\frac{dQ}{dt}
+
\frac{1}{60}e^{t/60}Q
=
2\gamma e^{t/60}.$$

The left side becomes

$$\frac{d}{dt}\left(e^{t/60}Q\right)
=
2\gamma e^{t/60}.$$

Integrate both sides:

$$e^{t/60}Q
=
\int 2\gamma e^{t/60}\,dt.$$

Since

$$\int e^{t/60}\,dt=60e^{t/60},$$

we get

$$e^{t/60}Q
=
2\gamma(60)e^{t/60}+C.$$

So

$$e^{t/60}Q
=
120\gamma e^{t/60}+C.$$

Divide by $e^{t/60}$:

$$Q(t)=120\gamma+Ce^{-t/60}.$$

## Step 7: Use the Initial Condition {#step-7-use-the-initial-condition .unnumbered}

Use

$$Q(0)=0.$$

Then

$$0=120\gamma+Ce^0.$$

So

$$0=120\gamma+C.$$

Therefore,

$$C=-120\gamma.$$

So

$$Q(t)=120\gamma-120\gamma e^{-t/60}.$$

Factor:

$$\boxed{Q(t)=120\gamma\left(1-e^{-t/60}\right)}.$$

## Step 8: Limiting Amount {#step-8-limiting-amount .unnumbered}

Now find

$$\lim_{t\to\infty}Q(t).$$

Since

$$e^{-t/60}\to 0$$

as

$$t\to\infty,$$

we get

$$\lim_{t\to\infty}Q(t)
=
120\gamma(1-0).$$

Therefore,

$$\boxed{\lim_{t\to\infty}Q(t)=120\gamma}.$$

## Intuition {#intuition .unnumbered}

The limiting amount makes sense because eventually the concentration in
the tank approaches the incoming concentration $\gamma$. Since the tank
holds $120$ L, the limiting amount is

$$120\cdot \gamma=120\gamma.$$

# Compound Interest and Continuous Payments Cheat Sheet {#compound-interest-and-continuous-payments-cheat-sheet .unnumbered}

## Main Idea {#main-idea .unnumbered}

Let $$S(t)=\text{amount of money at time }t.$$

The variable $r$ is the annual interest rate written as a decimal.

For example: $$7\%=0.07,
\qquad
7.5\%=0.075,
\qquad
10\%=0.10.$$

## Case 1: No Deposits or Withdrawals {#case-1-no-deposits-or-withdrawals .unnumbered}

If money is only growing by continuous compound interest, then

$$\frac{dS}{dt}=rS.$$

The solution is

$$\boxed{S(t)=S_0e^{rt}}.$$

Use this when the problem says a starting amount $S_0$ is invested and
there are no additional payments.

## Case 2: Continuous Deposits {#case-2-continuous-deposits .unnumbered}

If money is being deposited continuously at a rate of $k$ dollars per
year, then

$$\frac{dS}{dt}=rS+k.$$

The solution is

$$\boxed{S(t)=S_0e^{rt}+\frac{k}{r}\left(e^{rt}-1\right)}.$$

If there is no initial capital, then $S_0=0$, so

$$\boxed{S(t)=\frac{k}{r}\left(e^{rt}-1\right)}.$$

## Case 3: Continuous Withdrawals or Loan Payments {#case-3-continuous-withdrawals-or-loan-payments .unnumbered}

If money is being withdrawn or paid off continuously at a rate of $k$
dollars per year, then

$$\frac{dS}{dt}=rS-k.$$

The solution is

$$\boxed{S(t)=S_0e^{rt}-\frac{k}{r}\left(e^{rt}-1\right)}.$$

Use this for loan problems because interest makes the balance go up,
while payments make the balance go down.

## How to Remember the Sign of $k$ {#how-to-remember-the-sign-of-k .unnumbered}

$$\boxed{+k \text{ means money is being added}}$$

$$\boxed{-k \text{ means money is being taken out or paid off}}$$

# Problem 5: Doubling an Investment {#problem-5-doubling-an-investment .unnumbered}

Suppose that a sum $S_0$ is invested at an annual rate of return $r$,
compounded continuously.

1.  Find the time $T$ required for the original sum to double in value
    as a function of $r$.

2.  Determine $T$ if $r=7\%$.

3.  Find the return rate that must be achieved if the initial investment
    is to double in $8$ years.

## Solution {#solution .unnumbered}

Since there are no deposits or withdrawals, use

$$S(t)=S_0e^{rt}.$$

### Part (a) {#part-a .unnumbered}

To double, we want

$$S(T)=2S_0.$$

So

$$S_0e^{rT}=2S_0.$$

Divide by $S_0$:

$$e^{rT}=2.$$

Take natural log:

$$rT=\ln(2).$$

Therefore,

$$\boxed{T=\frac{\ln(2)}{r}}.$$

### Part (b) {#part-b .unnumbered}

If

$$r=7\%=0.07,$$

then

$$T=\frac{\ln(2)}{0.07}.$$

So

$$\boxed{T\approx 9.90\text{ years}}.$$

### Part (c) {#part-c .unnumbered}

If the investment doubles in $8$ years, then

$$T=8.$$

Using

$$T=\frac{\ln(2)}{r},$$

we get

$$8=\frac{\ln(2)}{r}.$$

Solve for $r$:

$$8r=\ln(2).$$

$$r=\frac{\ln(2)}{8}.$$

So

$$\boxed{r=\frac{\ln(2)}{8}\approx 0.0866}.$$

As a percent,

$$\boxed{r\approx 8.66\%}.$$

# Problem 6: Saving for Retirement with Continuous Deposits {#problem-6-saving-for-retirement-with-continuous-deposits .unnumbered}

A young person with no initial capital invests $k$ dollars per year at
an annual rate of return $r$. Assume that investments are made
continuously and that the return is compounded continuously.

1.  Determine the sum $S(t)$ accumulated at any time $t$.

2.  If $r=7.5\%$, determine $k$ so that \$1 million will be available
    for retirement in $40$ years.

3.  If $k=\$2000/\text{year}$, determine the return rate $r$ that must
    be obtained to have \$1 million available in $40$ years.

## Solution {#solution-1 .unnumbered}

This is a continuous deposit problem, so use

$$\frac{dS}{dt}=rS+k.$$

Since there is no initial capital,

$$S(0)=0.$$

### Part (a) {#part-a-1 .unnumbered}

The continuous deposit formula is

$$S(t)=S_0e^{rt}+\frac{k}{r}\left(e^{rt}-1\right).$$

Since $S_0=0$,

$$S(t)=0e^{rt}+\frac{k}{r}\left(e^{rt}-1\right).$$

Therefore,

$$\boxed{S(t)=\frac{k}{r}\left(e^{rt}-1\right)}.$$

### Part (b) {#part-b-1 .unnumbered}

We want

$$S(40)=1{,}000{,}000.$$

Given

$$r=7.5\%=0.075,$$

use

$$S(t)=\frac{k}{r}\left(e^{rt}-1\right).$$

Plug in:

$$1{,}000{,}000
=
\frac{k}{0.075}\left(e^{0.075(40)}-1\right).$$

Since

$$0.075(40)=3,$$

we get

$$1{,}000{,}000
=
\frac{k}{0.075}\left(e^3-1\right).$$

Multiply both sides by $0.075$:

$$75{,}000=k(e^3-1).$$

Solve for $k$:

$$k=\frac{75{,}000}{e^3-1}.$$

Therefore,

$$\boxed{k\approx 3929.68}.$$

So the person must invest about

$$\boxed{\$3929.68\text{ per year}}.$$

### Part (c) {#part-c-1 .unnumbered}

Now

$$k=2000,
\qquad
S(40)=1{,}000{,}000.$$

Use

$$S(t)=\frac{k}{r}\left(e^{rt}-1\right).$$

Plug in:

$$1{,}000{,}000
=
\frac{2000}{r}\left(e^{40r}-1\right).$$

Divide both sides by $2000$:

$$500=\frac{1}{r}\left(e^{40r}-1\right).$$

Multiply by $r$:

$$500r=e^{40r}-1.$$

So

$$e^{40r}-1=500r.$$

This equation cannot be solved nicely by hand because $r$ appears both
inside and outside the exponential.

Using a calculator or numerical solver,

$$\boxed{r\approx 0.0977}.$$

As a percent,

$$\boxed{r\approx 9.77\%}.$$

# Problem 7: Paying Off a Loan Continuously {#problem-7-paying-off-a-loan-continuously .unnumbered}

A certain college graduate borrows \$8000 to buy a car. The lender
charges interest at an annual rate of $10\%$. Assuming that interest is
compounded continuously and that the borrower makes payments
continuously at a constant annual rate $k$, determine the payment rate
$k$ that is required to pay off the loan in $3$ years. Also determine
how much interest is paid during the $3$-year period.

## Solution {#solution-2 .unnumbered}

This is a loan payment problem.

Let

$$S(t)=\text{amount still owed at time }t.$$

The loan grows from interest but decreases from payments, so

$$\frac{dS}{dt}=rS-k.$$

Here,

$$S_0=8000,
\qquad
r=10\%=0.10.$$

The borrower wants to pay off the loan in $3$ years, so

$$S(3)=0.$$

Use the withdrawal/payment formula:

$$S(t)=S_0e^{rt}-\frac{k}{r}\left(e^{rt}-1\right).$$

Plug in $S_0=8000$ and $r=0.10$:

$$S(t)=8000e^{0.10t}-\frac{k}{0.10}\left(e^{0.10t}-1\right).$$

Now use $S(3)=0$:

$$0=8000e^{0.10(3)}-\frac{k}{0.10}\left(e^{0.10(3)}-1\right).$$

So

$$0=8000e^{0.3}-\frac{k}{0.10}\left(e^{0.3}-1\right).$$

Move the payment term to the other side:

$$\frac{k}{0.10}\left(e^{0.3}-1\right)=8000e^{0.3}.$$

Multiply both sides by $0.10$:

$$k\left(e^{0.3}-1\right)=800e^{0.3}.$$

Solve for $k$:

$$k=\frac{800e^{0.3}}{e^{0.3}-1}.$$

Therefore,

$$\boxed{k\approx 3086.65}.$$

So the borrower must pay continuously at a rate of about

$$\boxed{\$3086.65\text{ per year}}.$$

## Total Amount Paid {#total-amount-paid .unnumbered}

The borrower pays at a rate of $k$ dollars per year for $3$ years.

So

$$\text{total paid}=3k.$$

$$\text{total paid}=3(3086.65).$$

$$\text{total paid}\approx 9259.95.$$

Thus,

$$\boxed{\text{total paid}\approx \$9259.95}.$$

## Interest Paid {#interest-paid .unnumbered}

Interest paid is

$$\text{interest paid}
=
\text{total paid}
-
\text{original loan}.$$

So

$$\text{interest paid}=9259.95-8000.$$

Therefore,

$$\boxed{\text{interest paid}\approx \$1259.95}.$$
