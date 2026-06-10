# Quiz 3 - Uniqueness/Existence (2.4), Exact Equations (2.6)

$$\textbf{General Method for Uniqueness/Existence}$$

For first-order linear initial value problems, we want the equation in
the form

$$y' + p(t)y = g(t).$$

Once the equation is in this form, the solution is guaranteed to exist
on the largest open interval containing the initial value $t_0$ where
both $p(t)$ and $g(t)$ are continuous.

$$\textbf{Steps:}$$

## Steps {#steps .unnumbered}

1.  Rewrite the equation in standard form: $$y' + p(t)y = g(t).$$

2.  Find where $p(t)$ and $g(t)$ are discontinuous.

3.  Mark those bad points on the number line.

4.  Choose the largest interval containing the initial value $t_0$.

$$\textbf{Problem 1}$$

$$(t-3)y' + (\ln t)y = 2t, \qquad y(1)=2$$

First, divide by $t-3$ to put the equation in standard form:

$$y' + \frac{\ln t}{t-3}y = \frac{2t}{t-3}$$

So,

$$p(t)=\frac{\ln t}{t-3}$$

and

$$g(t)=\frac{2t}{t-3}.$$

Now find where these functions are not continuous.

Since $\ln t$ is only defined when

$$t>0,$$

we must avoid

$$t \leq 0.$$

Also, the denominator $t-3$ cannot be zero, so

$$t \neq 3.$$

The initial value is at

$$t_0=1.$$

The largest interval containing $1$ that avoids the bad points $0$ and
$3$ is

$$\boxed{(0,3)}.$$

$$\textbf{Problem 2}$$

$$y' + (\tan t)y = \sin t, \qquad y(\pi)=0$$

This equation is already in standard form:

$$y' + p(t)y = g(t).$$

So,

$$p(t)=\tan t$$

and

$$g(t)=\sin t.$$

The function $\sin t$ is continuous for all real numbers.

However, $\tan t$ is not continuous when

$$\cos t = 0.$$

This happens when

$$t=\frac{\pi}{2}+k\pi, \qquad k \in \mathbb{Z}.$$

The initial value is at

$$t_0=\pi.$$

The closest discontinuities around $\pi$ are

$$\frac{\pi}{2}$$

and

$$\frac{3\pi}{2}.$$

Therefore, the largest interval containing $\pi$ is

$$\boxed{\left(\frac{\pi}{2},\frac{3\pi}{2}\right)}.$$

$$\textbf{Problem 3}$$

$$(4-t^2)y' + 2ty = 3t^2, \qquad y(-3)=1$$

First, divide by $4-t^2$ to put the equation in standard form:

$$y' + \frac{2t}{4-t^2}y = \frac{3t^2}{4-t^2}.$$

So,

$$p(t)=\frac{2t}{4-t^2}$$

and

$$g(t)=\frac{3t^2}{4-t^2}.$$

Both functions have denominator

$$4-t^2.$$

So we find where the denominator is zero:

$$4-t^2=0.$$

Solve:

$$t^2=4$$

$$t=\pm 2.$$

So the bad points are

$$t=-2$$

and

$$t=2.$$

These split the number line into three intervals:

$$(-\infty,-2), \qquad (-2,2), \qquad (2,\infty).$$

The initial value is at

$$t_0=-3.$$

Since

$$-3 \in (-\infty,-2),$$

the largest interval containing $-3$ where the solution is guaranteed to
exist is

$$\boxed{(-\infty,-2)}.$$

$$\textbf{Final Answers}$$

$$\boxed{1.\ (0,3)}$$

$$\boxed{2.\ \left(\frac{\pi}{2},\frac{3\pi}{2}\right)}$$

$$\boxed{3.\ (-\infty,-2)}$$

## Extra Notes for the $\tan t$ Problem {#extra-notes-for-the-tan-t-problem .unnumbered}

For the equation

$$y' + (\tan t)y = \sin t,$$

the only bad points come from $\tan t$, because

$$\tan t = \frac{\sin t}{\cos t}.$$

So $\tan t$ is undefined whenever

$$\cos t = 0.$$

The bad points split the number line into intervals:

$$\ldots,
\left(-\frac{3\pi}{2},-\frac{\pi}{2}\right),
\left(-\frac{\pi}{2},\frac{\pi}{2}\right),
\left(\frac{\pi}{2},\frac{3\pi}{2}\right),
\left(\frac{3\pi}{2},\frac{5\pi}{2}\right),
\ldots$$

To choose the correct interval, look at the initial value $t_0$. The
interval of existence is the largest interval between bad points that
contains $t_0$.

### Shortcut {#shortcut .unnumbered}

If the initial condition is

$$0$$

then $t_0=0$. Since

$$0 \in \left(-\frac{\pi}{2},\frac{\pi}{2}\right),$$

the interval is

$$\boxed{\left(-\frac{\pi}{2},\frac{\pi}{2}\right)}.$$

If the initial condition is

$$\pi$$

then $t_0=\pi$. Since

$$\pi \in \left(\frac{\pi}{2},\frac{3\pi}{2}\right),$$

the interval is

$$\boxed{\left(\frac{\pi}{2},\frac{3\pi}{2}\right)}.$$

If the initial condition is

$$2\pi$$

then $t_0=2\pi$. Since

$$2\pi \in \left(\frac{3\pi}{2},\frac{5\pi}{2}\right),$$

the interval is

$$\boxed{\left(\frac{3\pi}{2},\frac{5\pi}{2}\right)}.$$

If the initial condition is

$$-\pi$$

then $t_0=-\pi$. Since

$$-\pi \in \left(-\frac{3\pi}{2},-\frac{\pi}{2}\right),$$

the interval is

$$\boxed{\left(-\frac{3\pi}{2},-\frac{\pi}{2}\right)}.$$

$$\textbf{General Method for Exact Equations}$$

# Exact Equations Cheat Sheet {#exact-equations-cheat-sheet .unnumbered}

## General Form {#general-form .unnumbered}

An equation of the form

$$M(x,y)+N(x,y)y'=0$$

can also be written as

$$M(x,y)\,dx+N(x,y)\,dy=0.$$

It is called **exact** if there exists a function $\psi(x,y)$ such that

$$\psi_x=M$$

and

$$\psi_y=N.$$

## How to Check if an Equation is Exact {#how-to-check-if-an-equation-is-exact .unnumbered}

To check whether

$$M(x,y)+N(x,y)y'=0$$

is exact, compute

$$M_y=\frac{\partial M}{\partial y}$$

and

$$N_x=\frac{\partial N}{\partial x}.$$

If

$$M_y=N_x,$$

then the equation is exact.

If

$$M_y\neq N_x,$$

then the equation is not exact.

## Steps to Solve an Exact Equation {#steps-to-solve-an-exact-equation .unnumbered}

1.  Identify $M(x,y)$ and $N(x,y)$ from the equation
    $$M(x,y)+N(x,y)y'=0.$$

2.  Check exactness by computing $$M_y \quad \text{and} \quad N_x.$$

3.  If $M_y=N_x$, find a potential function $\psi(x,y)$.

4.  Start with $$\psi_x=M.$$

5.  Integrate $M$ with respect to $x$: $$\psi(x,y)=\int M(x,y)\,dx.$$

6.  When integrating with respect to $x$, add $h(y)$:
    $$\psi(x,y)=\int M(x,y)\,dx+h(y).$$

7.  Differentiate $\psi(x,y)$ with respect to $y$.

8.  Set the result equal to $N(x,y)$.

9.  Solve for $h'(y)$, then integrate to find $h(y)$.

10. The final solution is $$\psi(x,y)=C.$$

## Important Note About Partial Derivatives {#important-note-about-partial-derivatives .unnumbered}

When computing

$$M_y,$$

differentiate with respect to $y$, and treat $x$ as a constant.

When computing

$$N_x,$$

differentiate with respect to $x$, and treat $y$ as a constant.

For example,

$$\frac{\partial}{\partial y}(xy)=x$$

because $x$ is treated like a constant.

Also,

$$\frac{\partial}{\partial x}(xy)=y$$

because $y$ is treated like a constant.

# Worked Examples {#worked-examples .unnumbered}

## Example 1 {#example-1 .unnumbered}

$$(2x+3)+(2y-2)y'=0$$

Here,

$$M(x,y)=2x+3$$

and

$$N(x,y)=2y-2.$$

Check exactness:

$$M_y=\frac{\partial}{\partial y}(2x+3)=0$$

and

$$N_x=\frac{\partial}{\partial x}(2y-2)=0.$$

Since

$$M_y=N_x,$$

the equation is exact.

Now find $\psi(x,y)$. Start with

$$\psi_x=2x+3.$$

Integrate with respect to $x$:

$$\psi(x,y)=\int (2x+3)\,dx.$$

$$\psi(x,y)=x^2+3x+h(y).$$

Differentiate with respect to $y$:

$$\psi_y=h'(y).$$

Set equal to $N(x,y)$:

$$h'(y)=2y-2.$$

Integrate:

$$h(y)=y^2-2y.$$

Therefore,

$$\psi(x,y)=x^2+3x+y^2-2y.$$

So the solution is

$$\boxed{x^2+3x+y^2-2y=C}.$$

## Example 2 {#example-2 .unnumbered}

$$(2x+4y)+(2x-2y)y'=0$$

Here,

$$M(x,y)=2x+4y$$

and

$$N(x,y)=2x-2y.$$

Check exactness:

$$M_y=\frac{\partial}{\partial y}(2x+4y)=4$$

and

$$N_x=\frac{\partial}{\partial x}(2x-2y)=2.$$

Since

$$M_y\neq N_x,$$

the equation is not exact.

Therefore,

$$\boxed{\text{Not exact.}}$$

## Example 3 {#example-3 .unnumbered}

$$(3x^2-2xy+2)+(6y^2-x^2+3)y'=0$$

Here,

$$M(x,y)=3x^2-2xy+2$$

and

$$N(x,y)=6y^2-x^2+3.$$

Check exactness:

$$M_y=\frac{\partial}{\partial y}(3x^2-2xy+2).$$

Since $3x^2$ and $2$ do not contain $y$, they become $0$. Also,

$$\frac{\partial}{\partial y}(-2xy)=-2x.$$

So

$$M_y=-2x.$$

Now,

$$N_x=\frac{\partial}{\partial x}(6y^2-x^2+3).$$

Since $6y^2$ and $3$ do not contain $x$, they become $0$. Also,

$$\frac{\partial}{\partial x}(-x^2)=-2x.$$

So

$$N_x=-2x.$$

Since

$$M_y=N_x,$$

the equation is exact.

Now find $\psi(x,y)$. Start with

$$\psi_x=3x^2-2xy+2.$$

Integrate with respect to $x$:

$$\psi(x,y)=\int (3x^2-2xy+2)\,dx.$$

$$\psi(x,y)=x^3-x^2y+2x+h(y).$$

Differentiate with respect to $y$:

$$\psi_y=-x^2+h'(y).$$

Set equal to $N(x,y)$:

$$-x^2+h'(y)=6y^2-x^2+3.$$

Cancel $-x^2$:

$$h'(y)=6y^2+3.$$

Integrate:

$$h(y)=2y^3+3y.$$

Therefore,

$$\psi(x,y)=x^3-x^2y+2x+2y^3+3y.$$

So the solution is

$$\boxed{x^3-x^2y+2x+2y^3+3y=C}.$$

## Example 4 {#example-4 .unnumbered}

$$\frac{dy}{dx}=-\frac{ax+by}{bx+cy}$$

First rewrite in exact equation form.

$$y'=-\frac{ax+by}{bx+cy}$$

Multiply both sides by $bx+cy$:

$$(bx+cy)y'=-(ax+by).$$

Move everything to one side:

$$(ax+by)+(bx+cy)y'=0.$$

So,

$$M(x,y)=ax+by$$

and

$$N(x,y)=bx+cy.$$

Check exactness:

$$M_y=\frac{\partial}{\partial y}(ax+by)=b$$

and

$$N_x=\frac{\partial}{\partial x}(bx+cy)=b.$$

Since

$$M_y=N_x,$$

the equation is exact.

Now find $\psi(x,y)$. Start with

$$\psi_x=ax+by.$$

Integrate with respect to $x$:

$$\psi(x,y)=\int (ax+by)\,dx.$$

$$\psi(x,y)=\frac{a}{2}x^2+bxy+h(y).$$

Differentiate with respect to $y$:

$$\psi_y=bx+h'(y).$$

Set equal to $N(x,y)$:

$$bx+h'(y)=bx+cy.$$

Cancel $bx$:

$$h'(y)=cy.$$

Integrate:

$$h(y)=\frac{c}{2}y^2.$$

Therefore,

$$\psi(x,y)=\frac{a}{2}x^2+bxy+\frac{c}{2}y^2.$$

So the solution is

$$\boxed{\frac{a}{2}x^2+bxy+\frac{c}{2}y^2=C}.$$

Equivalently,

$$\boxed{ax^2+2bxy+cy^2=C}.$$

## Example 6 {#example-6 .unnumbered}

$$\left(ye^{xy}\cos(2x)-2e^{xy}\sin(2x)+2x\right)
+
\left(xe^{xy}\cos(2x)-3\right)y'=0$$

Here,

$$M(x,y)=ye^{xy}\cos(2x)-2e^{xy}\sin(2x)+2x$$

and

$$N(x,y)=xe^{xy}\cos(2x)-3.$$

Check exactness.

First,

$$M_y=\frac{\partial}{\partial y}
\left(ye^{xy}\cos(2x)-2e^{xy}\sin(2x)+2x\right).$$

For the first term, use product rule:

$$\frac{\partial}{\partial y}\left(ye^{xy}\cos(2x)\right).$$

Let

$$f=y$$

and

$$g=e^{xy}\cos(2x).$$

Then

$$f'=1$$

and

$$g'=xe^{xy}\cos(2x).$$

So

$$\frac{\partial}{\partial y}\left(ye^{xy}\cos(2x)\right)
=
e^{xy}\cos(2x)+xye^{xy}\cos(2x).$$

For the second term,

$$\frac{\partial}{\partial y}\left(-2e^{xy}\sin(2x)\right)
=
-2xe^{xy}\sin(2x).$$

For the third term,

$$\frac{\partial}{\partial y}(2x)=0.$$

Therefore,

$$M_y=e^{xy}\cos(2x)+xye^{xy}\cos(2x)-2xe^{xy}\sin(2x).$$

Now find $N_x$:

$$N_x=\frac{\partial}{\partial x}
\left(xe^{xy}\cos(2x)-3\right).$$

Focus on

$$xe^{xy}\cos(2x).$$

Use product rule with

$$f=x$$

and

$$g=e^{xy}\cos(2x).$$

Then

$$f'=1.$$

Now compute $g'$:

$$g=e^{xy}\cos(2x).$$

Use product rule again:

$$\frac{\partial}{\partial x}\left(e^{xy}\cos(2x)\right)
=
ye^{xy}\cos(2x)-2e^{xy}\sin(2x).$$

So

$$N_x=e^{xy}\cos(2x)
+
x\left(ye^{xy}\cos(2x)-2e^{xy}\sin(2x)\right).$$

Distribute:

$$N_x=e^{xy}\cos(2x)+xye^{xy}\cos(2x)-2xe^{xy}\sin(2x).$$

Since

$$M_y=N_x,$$

the equation is exact.

Now solve. We need

$$\psi_x=M.$$

So

$$\psi_x=ye^{xy}\cos(2x)-2e^{xy}\sin(2x)+2x.$$

Integrate with respect to $x$:

$$\psi(x,y)=\int
\left(ye^{xy}\cos(2x)-2e^{xy}\sin(2x)+2x\right)\,dx.$$

Notice that

$$\frac{\partial}{\partial x}\left(e^{xy}\cos(2x)\right)
=
ye^{xy}\cos(2x)-2e^{xy}\sin(2x).$$

Therefore,

$$\int
\left(ye^{xy}\cos(2x)-2e^{xy}\sin(2x)\right)\,dx
=
e^{xy}\cos(2x).$$

Also,

$$\int 2x\,dx=x^2.$$

So

$$\psi(x,y)=e^{xy}\cos(2x)+x^2+h(y).$$

Differentiate with respect to $y$:

$$\psi_y=xe^{xy}\cos(2x)+h'(y).$$

Set equal to $N(x,y)$:

$$xe^{xy}\cos(2x)+h'(y)=xe^{xy}\cos(2x)-3.$$

Cancel the matching terms:

$$h'(y)=-3.$$

Integrate:

$$h(y)=-3y.$$

Therefore,

$$\psi(x,y)=e^{xy}\cos(2x)+x^2-3y.$$

So the solution is

$$\boxed{e^{xy}\cos(2x)+x^2-3y=C}.$$

## Example 7 {#example-7 .unnumbered}

$$\left(\frac{y}{x}+6x\right)+(\ln x-2)y'=0,
\qquad x>0$$

Here,

$$M(x,y)=\frac{y}{x}+6x$$

and

$$N(x,y)=\ln x-2.$$

Check exactness:

$$M_y=\frac{\partial}{\partial y}
\left(\frac{y}{x}+6x\right).$$

Since $x$ is treated as a constant,

$$\frac{\partial}{\partial y}\left(\frac{y}{x}\right)=\frac{1}{x}$$

and

$$\frac{\partial}{\partial y}(6x)=0.$$

So

$$M_y=\frac{1}{x}.$$

Now,

$$N_x=\frac{\partial}{\partial x}(\ln x-2).$$

$$N_x=\frac{1}{x}.$$

Since

$$M_y=N_x,$$

the equation is exact.

Now solve. Start with

$$\psi_x=\frac{y}{x}+6x.$$

Integrate with respect to $x$:

$$\psi(x,y)=\int \left(\frac{y}{x}+6x\right)\,dx.$$

Since $y$ is treated as a constant,

$$\int \frac{y}{x}\,dx=y\ln x.$$

Also,

$$\int 6x\,dx=3x^2.$$

So

$$\psi(x,y)=y\ln x+3x^2+h(y).$$

Differentiate with respect to $y$:

$$\psi_y=\ln x+h'(y).$$

Set equal to $N(x,y)$:

$$\ln x+h'(y)=\ln x-2.$$

Cancel $\ln x$:

$$h'(y)=-2.$$

Integrate:

$$h(y)=-2y.$$

Therefore,

$$\psi(x,y)=y\ln x+3x^2-2y.$$

So the solution is

$$\boxed{y\ln x+3x^2-2y=C}.$$

Equivalently,

$$\boxed{y(\ln x-2)+3x^2=C}.$$

# Separable Equations Are Exact {#separable-equations-are-exact .unnumbered}

A separable equation can be written as

$$M(x)+N(y)y'=0.$$

This is a special case of the exact equation form

$$M(x,y)+N(x,y)y'=0.$$

To avoid confusing notation, define

$$\widetilde{M}(x,y)=M(x)$$

and

$$\widetilde{N}(x,y)=N(y).$$

Now check exactness:

$$\frac{\partial \widetilde{M}}{\partial y}
=
\frac{\partial}{\partial y}M(x).$$

Since $M(x)$ does not depend on $y$,

$$\frac{\partial \widetilde{M}}{\partial y}=0.$$

Also,

$$\frac{\partial \widetilde{N}}{\partial x}
=
\frac{\partial}{\partial x}N(y).$$

Since $N(y)$ does not depend on $x$,

$$\frac{\partial \widetilde{N}}{\partial x}=0.$$

Therefore,

$$\frac{\partial \widetilde{M}}{\partial y}
=
\frac{\partial \widetilde{N}}{\partial x}.$$

So

$$\boxed{\text{Any separable equation } M(x)+N(y)y'=0 \text{ is exact.}}$$

## Why This Makes Sense {#why-this-makes-sense .unnumbered}

In a separable equation,

$$M(x)+N(y)y'=0,$$

the first part depends only on $x$, and the second part depends only on
$y$.

So the "cross partial derivatives" are both zero:

$$M_y=0$$

and

$$N_x=0.$$

Since

$$0=0,$$

the equation is exact.

# Quick Quiz-Day Reminders {#quick-quiz-day-reminders .unnumbered}

- Exact equation form: $$M(x,y)+N(x,y)y'=0.$$

- Check: $$M_y=N_x.$$

- If exact, solve by finding $\psi(x,y)$.

- Usually start with: $$\psi_x=M.$$

- Integrate $M$ with respect to $x$, then add $h(y)$.

- Differentiate your $\psi$ with respect to $y$.

- Set that equal to $N$.

- Solve for $h'(y)$, then $h(y)$.

- Final answer: $$\psi(x,y)=C.$$

- When taking $M_y$, treat $x$ as constant.

- When taking $N_x$, treat $y$ as constant.

- If the equation is not exact, just say: $$\boxed{\text{Not exact}}$$
  unless the problem gives an integrating factor.

  # Exact Equations, In My Own Words {#exact-equations-in-my-own-words .unnumbered}

  For an equation in the form

  $$M(x,y)+N(x,y)y'=0,$$

  use the following steps:

  1.  Check whether the equation is exact by seeing if $$M_y=N_x.$$

  2.  If it is exact, find the integral of $M$ with respect to $x$:
      $$\int M(x,y)\,dx.$$

  3.  Instead of adding $+C$, add $+g(y)$. This gives the potential
      function $\phi(x,y)$: $$\phi(x,y)=\int M(x,y)\,dx+g(y).$$

  4.  Find the partial derivative of $\phi$ with respect to $y$:
      $$\phi_y.$$

  5.  Set this partial derivative equal to $N(x,y)$ from the original
      problem: $$\phi_y=N(x,y).$$

  6.  Usually, some terms cancel. Then solve for $g'(y)$.

  7.  Take the integral of both sides to find $g(y)$.

  8.  Put $g(y)$ back into the $\phi(x,y)$ equation.

  9.  The final answer is $$\phi(x,y)=C.$$
