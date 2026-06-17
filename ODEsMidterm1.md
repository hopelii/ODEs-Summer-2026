# Differential Equations Method Summary {#differential-equations-method-summary .unnumbered}

## 1. Order of a Differential Equation {#order-of-a-differential-equation .unnumbered}

The **order** of a differential equation is the highest derivative that
appears.

$$y' \Rightarrow \text{first order}$$

$$y'' \Rightarrow \text{second order}$$

$$y^{(n)} \Rightarrow \text{\(n\)-th order}$$

For partial differential equations, count the total number of derivative
subscripts:

$$u_{xx} \Rightarrow \text{second order}$$

$$u_{xxyy} \Rightarrow \text{fourth order}$$

## 2. Linear vs. Nonlinear {#linear-vs.-nonlinear .unnumbered}

A differential equation is **linear** if $y$, $y'$, $y''$, etc. appear
only to the first power, are not multiplied together, and are not inside
nonlinear functions.

A general linear equation looks like

$$a_n(t)y^{(n)}+a_{n-1}(t)y^{(n-1)}+\cdots+a_1(t)y'+a_0(t)y=g(t).$$

The coefficients may depend on the independent variable $t$, but not on
$y$.

Nonlinear behavior includes things like

$$y^2,\qquad (y')^2,\qquad yy'',\qquad \sin(y),\qquad e^y.$$

## 3. Verifying a Solution {#verifying-a-solution .unnumbered}

To verify that a function is a solution:

1.  Compute the necessary derivatives.

2.  Substitute $y$, $y'$, $y''$, etc. into the differential equation.

3.  If the equation becomes true, the function is a solution.

$$\boxed{\text{Plug it in and check.}}$$

## 4. Separable Equations {#separable-equations .unnumbered}

A first-order equation is **separable** if it can be written as

$$\frac{dy}{dx}=f(x)g(y).$$

Separate the variables:

$$\frac{1}{g(y)}\,dy=f(x)\,dx.$$

Then integrate both sides:

$$\int \frac{1}{g(y)}\,dy=\int f(x)\,dx.$$

$$\boxed{\text{Move all \(y\)'s with \(dy\), and all \(x\)'s with \(dx\).}}$$

## 5. Initial Value Problems {#initial-value-problems .unnumbered}

An initial value problem gives a differential equation plus a condition
such as

$$y(t_0)=y_0.$$

Steps:

1.  Find the general solution.

2.  Plug in the initial condition.

3.  Solve for the constant $C$.

4.  If needed, choose the correct branch, such as $+\sqrt{\cdots}$ or
    $-\sqrt{\cdots}$.

$$\boxed{\text{Use the initial condition after solving.}}$$

## 6. Interval of Definition {#interval-of-definition .unnumbered}

The interval of definition is the largest interval where the solution
makes sense and contains the initial point.

Watch out for:

$$\text{denominators equal to }0$$

$$\text{negative values inside square roots}$$

$$\ln(t) \text{ requiring } t>0$$

$$\tan(t) \text{ requiring } \cos(t)\neq 0$$

For linear equations, put the equation into standard form:

$$y'+P(t)y=Q(t).$$

A solution is guaranteed on the largest interval containing $t_0$ where
$P(t)$ and $Q(t)$ are continuous.

$$\boxed{\text{Do not solve; just find where } P(t),Q(t) \text{ are continuous.}}$$

## 7. First-Order Linear Equations {#first-order-linear-equations .unnumbered}

A first-order linear equation has standard form

$$y'+P(t)y=Q(t).$$

The integrating factor is

$$\boxed{\mu(t)=e^{\int P(t)\,dt}}.$$

Multiply the entire equation by $\mu(t)$:

$$\mu(t)y'+\mu(t)P(t)y=\mu(t)Q(t).$$

The left side becomes

$$\boxed{(\mu(t)y)'}.$$

Then integrate:

$$(\mu(t)y)'=\mu(t)Q(t)$$

$$\mu(t)y=\int \mu(t)Q(t)\,dt+C.$$

Finally,

$$\boxed{
y=\frac{1}{\mu(t)}
\left(
\int \mu(t)Q(t)\,dt+C
\right)
}$$

## 8. Long-Term Behavior {#long-term-behavior .unnumbered}

To describe behavior as $t\to\infty$, look at the dominant term in the
solution.

Useful facts:

$$e^{-kt}\to 0 \quad \text{if } k>0$$

$$e^{kt}\to\infty \quad \text{if } k>0$$

$$\frac{1}{t}\to 0$$

$$t,\ t^2,\ t^3 \to \infty$$

$$\sin(kt),\ \cos(kt) \text{ oscillate forever.}$$

If exponential decay terms disappear, the remaining part tells the
long-term behavior.

## 9. Exact Equations {#exact-equations .unnumbered}

An equation is exact if it can be written as

$$M(x,y)\,dx+N(x,y)\,dy=0$$

and

$$\boxed{M_y=N_x}.$$

If exact, find a potential function $\phi(x,y)$ such that

$$\phi_x=M$$

and

$$\phi_y=N.$$

The solution is

$$\boxed{\phi(x,y)=C}.$$

Common method:

1.  Identify $M(x,y)$ and $N(x,y)$.

2.  Check whether $M_y=N_x$.

3.  Integrate $M$ with respect to $x$:
    $$\phi(x,y)=\int M(x,y)\,dx+g(y).$$

4.  Differentiate $\phi$ with respect to $y$.

5.  Set $\phi_y=N$.

6.  Solve for $g'(y)$.

7.  Integrate to find $g(y)$.

8.  Write $\phi(x,y)=C$.

## 10. Homogeneous First-Order Equations {#homogeneous-first-order-equations .unnumbered}

A first-order equation is homogeneous if it can be written as

$$\frac{dy}{dx}=F\left(\frac{y}{x}\right).$$

A quick degree test:

$$\frac{dy}{dx}=
\frac{\text{top}}{\text{bottom}}$$

is homogeneous if the top and bottom are homogeneous expressions of the
same degree.

Use the substitution

$$\boxed{y=vx}$$

and

$$\boxed{y'=v+x\frac{dv}{dx}}.$$

Then substitute, simplify, and solve the resulting separable equation.

After solving for $v$, substitute back:

$$\boxed{v=\frac{y}{x}}.$$

## 11. Homogeneous vs. Linear Homogeneous {#homogeneous-vs.-linear-homogeneous .unnumbered}

Be careful: there are two different uses of the word homogeneous.

For first-order equations,

$$\frac{dy}{dx}=F\left(\frac{y}{x}\right)$$

is called homogeneous and uses

$$y=vx.$$

For linear equations,

$$y'+P(t)y=0$$

is called linear homogeneous because the right side is $0$.

$$\boxed{\text{Same word, different meanings.}}$$

## 12. Exponential Trial Solutions {#exponential-trial-solutions .unnumbered}

For constant-coefficient linear equations, if the problem asks for
solutions of the form

$$y=e^{rt},$$

then use

$$y'=re^{rt},$$

$$y''=r^2e^{rt},$$

$$y'''=r^3e^{rt},$$

and in general,

$$y^{(n)}=r^ne^{rt}.$$

Substitute into the equation and factor out $e^{rt}$.

Since

$$e^{rt}\neq 0,$$

solve the remaining polynomial in $r$.

This polynomial is called the **characteristic equation**.

$$\boxed{\text{Plug in } y=e^{rt} \text{ and solve for } r.}$$

## 13. Second-Order Equations with $y$ Missing {#second-order-equations-with-y-missing .unnumbered}

If $y$ itself is missing, but $t$, $y'$, and $y''$ appear, use

$$\boxed{v=y'}$$

and

$$\boxed{v'=y''}.$$

This usually turns the second-order equation into a first-order equation
in $v$.

Often it becomes linear:

$$v'+P(t)v=Q(t).$$

After solving for $v$, remember

$$v=y'=\frac{dy}{dt}.$$

Then integrate one more time:

$$y=\int v(t)\,dt.$$

$$\boxed{\text{Missing } y: \quad y'=v,\quad y''=v'.}$$

## 14. Second-Order Equations with $t$ Missing {#second-order-equations-with-t-missing .unnumbered}

If $t$ is missing, but $y$, $y'$, and $y''$ appear, use

$$\boxed{v=y'}.$$

Because $v$ is treated as a function of $y$, use the chain rule:

$$y''=\frac{dv}{dt}$$

and

$$\frac{dv}{dt}
=
\frac{dv}{dy}\frac{dy}{dt}.$$

Since

$$\frac{dy}{dt}=v,$$

we get

$$\boxed{y''=v\frac{dv}{dy}}.$$

This usually turns the equation into a separable equation in $v$ and
$y$.

After solving for $v$, use

$$v=y'=\frac{dy}{dt}.$$

Then solve the resulting separable equation.

$$\boxed{\text{Missing } t: \quad y'=v,\quad y''=v\frac{dv}{dy}.}$$

## 15. Direction Fields {#direction-fields .unnumbered}

A direction field shows the slope

$$\frac{dy}{dt}$$

at different points $(t,y)$.

For an equation

$$y'=f(t,y),$$

the slope at each point is

$$f(t,y).$$

Direction fields help predict:

$$\text{increasing/decreasing behavior}$$

$$\text{equilibrium solutions}$$

$$\text{long-term behavior}$$

$$\text{whether solutions approach, grow, decay, or oscillate.}$$

## 16. Equilibrium Solutions {#equilibrium-solutions .unnumbered}

For autonomous equations,

$$y'=f(y),$$

equilibrium solutions happen when

$$f(y)=0.$$

If

$$y'=0,$$

then $y$ stays constant.

So equilibrium solutions are constant solutions:

$$\boxed{y=C}.$$

## 17. Mixing / Tank Problems {#mixing-tank-problems .unnumbered}

A common tank model uses

$$\boxed{\frac{dS}{dt}=\text{rate in} - \text{rate out}}$$

where $S(t)$ is the amount of salt or substance in the tank.

Usually,

$$\text{rate in}=(\text{concentration in})(\text{flow rate in})$$

and

$$\text{rate out}=(\text{concentration in tank})(\text{flow rate out}).$$

The concentration in the tank is

$$\frac{S(t)}{V(t)}.$$

If volume is changing,

$$V(t)=V_0+(\text{rate in}-\text{rate out})t.$$

$$\boxed{S'=\text{in}-\text{out}}$$

## 18. Growth, Decay, and Interest Models {#growth-decay-and-interest-models .unnumbered}

Basic exponential growth/decay:

$$\frac{dS}{dt}=rS$$

has solution

$$\boxed{S(t)=S_0e^{rt}}.$$

If there is constant deposit or input $k$:

$$\frac{dS}{dt}=rS+k.$$

A useful formula is

$$\boxed{
S(t)=S_0e^{rt}+\frac{k}{r}\left(e^{rt}-1\right)
}$$

If there is constant withdrawal, use $k<0$.

Another equivalent form is

$$\boxed{
S(t)=-\frac{k}{r}+Ce^{rt}
}$$

## 19. Integrals to Remember {#integrals-to-remember .unnumbered}

$$\boxed{\int x^n\,dx=\frac{x^{n+1}}{n+1}+C,\qquad n\neq -1}$$

$$\boxed{\int \frac{1}{x}\,dx=\ln|x|+C}$$

$$\boxed{\int e^x\,dx=e^x+C}$$

$$\boxed{\int e^{-x}\,dx=-e^{-x}+C}$$

$$\boxed{\int \sin x\,dx=-\cos x+C}$$

$$\boxed{\int \cos x\,dx=\sin x+C}$$

$$\boxed{\int \sec^2 x\,dx=\tan x+C}$$

$$\boxed{\int \frac{1}{1+x^2}\,dx=\tan^{-1}x+C}$$

$$\boxed{\int \frac{1}{v^2}\,dv=-\frac{1}{v}+C}$$

$$\boxed{\int \ln|y|\,dy=y\ln|y|-y+C}$$

## 20. Partial Fractions {#partial-fractions .unnumbered}

Partial fractions are used when integrating rational expressions.

A common form is

$$\frac{A}{v-a}+\frac{B}{v-b}.$$

For example, if

$$\frac{P(v)}{(v-a)(v-b)}$$

appears, rewrite it as

$$\frac{P(v)}{(v-a)(v-b)}
=
\frac{A}{v-a}+\frac{B}{v-b}.$$

Then integrate using

$$\boxed{\int \frac{1}{v-a}\,dv=\ln|v-a|+C}.$$

Partial fractions often appear after using the homogeneous substitution

$$y=vx.$$

## 21. Integration by Parts / Tabular Method {#integration-by-parts-tabular-method .unnumbered}

Use integration by parts when integrating products such as

$$xe^x,\qquad x\sin x,\qquad t\cos(2t).$$

The formula is

$$\boxed{\int u\,dv=uv-\int v\,du}.$$

Tabular method is a shortcut version of integration by parts.

Common integral:

$$\boxed{\int xe^x\,dx=e^x(x-1)+C}.$$

Another common type:

$$\int t\cos(kt)\,dt$$

usually needs integration by parts.

# Big Ideas {#big-ideas .unnumbered}

$$\boxed{
\begin{array}{c}
\text{Can variables be separated?} \Rightarrow \text{Separable} \\[0.2cm]
\text{Can it be written } y'+P(t)y=Q(t)? \Rightarrow \text{Linear} \\[0.2cm]
\text{Can it be written } Mdx+Ndy=0 \text{ with } M_y=N_x? \Rightarrow \text{Exact} \\[0.2cm]
\text{Does } \frac{dy}{dx}=F(y/x)? \Rightarrow \text{Homogeneous, use } y=vx \\[0.2cm]
\text{Is } y \text{ missing from a second-order equation?} \Rightarrow y'=v,\ y''=v' \\[0.2cm]
\text{Is } t \text{ missing from a second-order equation?} \Rightarrow y'=v,\ y''=v\frac{dv}{dy}
\end{array}
}$$

# Most Important Formulas to Memorize {#most-important-formulas-to-memorize .unnumbered}

$$\boxed{y'+P(t)y=Q(t)}$$

$$\boxed{\mu(t)=e^{\int P(t)\,dt}}$$

$$\boxed{(\mu y)'=\mu Q(t)}$$

$$\boxed{M_y=N_x}$$

$$\boxed{y=vx,\qquad y'=v+xv'}$$

$$\boxed{y=e^{rt},\qquad y^{(n)}=r^ne^{rt}}$$

$$\boxed{\text{Missing } y:\quad y'=v,\quad y''=v'}$$

$$\boxed{\text{Missing } t:\quad y'=v,\quad y''=v\frac{dv}{dy}}$$

$$\boxed{\frac{dS}{dt}=\text{rate in}-\text{rate out}}$$

# Fast Decision Chart {#fast-decision-chart .unnumbered}

$$\boxed{
\begin{array}{c|c|c}
\textbf{Type} & \textbf{Form} & \textbf{Main Method} \\[0.15cm]
\hline
\text{Separable} 
& \frac{dy}{dx}=f(x)g(y)
& \text{Separate and integrate} \\[0.35cm]

\text{Linear}
& y'+P(x)y=Q(x)
& \mu(x)=e^{\int P(x)\,dx} \\[0.35cm]

\text{Exact}
& M(x,y)\,dx+N(x,y)\,dy=0
& M_y=N_x,\ \phi(x,y)=C \\[0.35cm]

\text{Homogeneous}
& \frac{dy}{dx}=F\left(\frac{y}{x}\right)
& y=vx,\ y'=v+xv'
\end{array}
}$$

# Exam Strategy {#exam-strategy .unnumbered}

Before solving, ask:

1.  Can I separate $x$ and $y$? If yes, use **separable**.

2.  Can I write it as $y'+P(x)y=Q(x)$? If yes, use **linear**.

3.  Can I write it as $Mdx+Ndy=0$ and check $M_y=N_x$? If yes, use
    **exact**.

4.  Does it look like a function of $y/x$, or do the top and bottom have
    the same degree? If yes, use **homogeneous**.

$$\boxed{
\text{Identify the type first, then use the matching method.}
}$$

# Wronskian, Abel's Theorem, and Superposition Principle {#wronskian-abels-theorem-and-superposition-principle .unnumbered}

## 1. Wronskian {#wronskian .unnumbered}

For two functions $y_1(t)$ and $y_2(t)$, the **Wronskian** is

$$\boxed{
W(y_1,y_2)(t)
=
\begin{vmatrix}
y_1 & y_2 \\
y_1' & y_2'
\end{vmatrix}
}$$

So

$$\boxed{
W(y_1,y_2)(t)=y_1y_2'-y_2y_1'
}$$

## 2. What the Wronskian Tells You {#what-the-wronskian-tells-you .unnumbered}

If

$$W(y_1,y_2)(t)\neq 0$$

on an interval, then $y_1$ and $y_2$ are **linearly independent** on
that interval.

If $y_1$ and $y_2$ are linearly independent solutions of a second-order
linear homogeneous differential equation, then they form a **fundamental
set of solutions**.

Then the general solution is

$$\boxed{
y=C_1y_1+C_2y_2
}$$

## 3. Linear Dependence vs. Linear Independence {#linear-dependence-vs.-linear-independence .unnumbered}

Two functions $y_1$ and $y_2$ are **linearly dependent** if one is a
constant multiple of the other.

$$y_2=cy_1$$

They are **linearly independent** if neither is just a constant multiple
of the other.

## 4. Abel's Theorem {#abels-theorem .unnumbered}

For a second-order linear homogeneous equation in standard form,

$$\boxed{
y''+p(t)y'+q(t)y=0
}$$

Abel's Theorem says the Wronskian satisfies

$$\boxed{
W(t)=Ce^{-\int p(t)\,dt}
}$$

where $C$ is a constant.

## 5. Important: Put the Equation in Standard Form First {#important-put-the-equation-in-standard-form-first .unnumbered}

Before using Abel's Theorem, the coefficient of $y''$ must be $1$.

So if the equation is

$$a(t)y''+b(t)y'+c(t)y=0,$$

divide by $a(t)$:

$$y''+\frac{b(t)}{a(t)}y'+\frac{c(t)}{a(t)}y=0.$$

Then

$$p(t)=\frac{b(t)}{a(t)}.$$

So Abel's formula becomes

$$\boxed{
W(t)=Ce^{-\int \frac{b(t)}{a(t)}\,dt}
}$$

## 6. Example Form {#example-form .unnumbered}

If

$$ty''-4y'+ty=0,
\qquad t>0,$$

first divide by $t$:

$$y''-\frac{4}{t}y'+y=0.$$

So

$$p(t)=-\frac{4}{t}.$$

Then

$$W(t)=Ce^{-\int -\frac{4}{t}\,dt}.$$

$$W(t)=Ce^{4\ln t}.$$

$$\boxed{
W(t)=Ct^4
}$$

## 7. Superposition Principle {#superposition-principle .unnumbered}

For a linear homogeneous differential equation,

$$L[y]=0,$$

if $y_1$ and $y_2$ are solutions, then any linear combination is also a
solution:

$$\boxed{
y=C_1y_1+C_2y_2
}$$

This is called the **Superposition Principle**.

## 8. For Nonhomogeneous Equations {#for-nonhomogeneous-equations .unnumbered}

For a nonhomogeneous equation,

$$L[y]=g(t),$$

the general solution has the form

$$\boxed{
y=y_h+y_p
}$$

where

$$y_h=\text{general solution to the homogeneous equation}$$

and

$$y_p=\text{one particular solution to the nonhomogeneous equation}.$$

# Complex Roots, Repeated Roots, and Reduction of Order {#complex-roots-repeated-roots-and-reduction-of-order .unnumbered}

## 1. Constant-Coefficient Second-Order Linear Equations {#constant-coefficient-second-order-linear-equations .unnumbered}

A common second-order linear homogeneous equation has the form

$$ay''+by'+cy=0.$$

To solve, use the characteristic equation:

$$\boxed{ar^2+br+c=0}$$

The type of roots determines the form of the solution.

$$\boxed{\text{Solve the characteristic equation first.}}$$

# 2. Distinct Real Roots {#distinct-real-roots .unnumbered}

If the characteristic equation has two different real roots,

$$r_1 \neq r_2,$$

then the general solution is

$$\boxed{y=C_1e^{r_1t}+C_2e^{r_2t}}.$$

## Form to Remember {#form-to-remember .unnumbered}

$$\boxed{
r_1,r_2 \in \mathbb{R},\ r_1\neq r_2
\quad \Rightarrow \quad
y=C_1e^{r_1t}+C_2e^{r_2t}
}$$

# 3. Repeated Roots {#repeated-roots .unnumbered}

If the characteristic equation has a repeated root,

$$r_1=r_2=r,$$

then one solution is

$$e^{rt}.$$

The second independent solution is

$$te^{rt}.$$

So the general solution is

$$\boxed{y=C_1e^{rt}+C_2te^{rt}}$$

or equivalently,

$$\boxed{y=(C_1+C_2t)e^{rt}}.$$

## Form to Remember {#form-to-remember-1 .unnumbered}

$$\boxed{
(r-a)^2=0
\quad \Rightarrow \quad
y=(C_1+C_2t)e^{at}
}$$

## Why the Extra $t$? {#why-the-extra-t .unnumbered}

If a root repeats, using

$$C_1e^{rt}+C_2e^{rt}$$

would not give two independent solutions, because both terms are the
same type.

So we multiply the second solution by $t$:

$$e^{rt}, \qquad te^{rt}.$$

These are linearly independent.

# 4. Complex Roots {#complex-roots .unnumbered}

If the characteristic equation has complex conjugate roots,

$$r=\alpha \pm \beta i,$$

then the general solution is

$$\boxed{
y=e^{\alpha t}
\left(
C_1\cos(\beta t)+C_2\sin(\beta t)
\right)
}$$

## Form to Remember {#form-to-remember-2 .unnumbered}

$$\boxed{
r=\alpha\pm \beta i
\quad \Rightarrow \quad
y=e^{\alpha t}
\left(
C_1\cos(\beta t)+C_2\sin(\beta t)
\right)
}$$

## How to Read the Root {#how-to-read-the-root .unnumbered}

If you get

$$r=-2\pm 3i,$$

then

$$\alpha=-2$$

and

$$\beta=3.$$

So the solution is

$$\boxed{
y=e^{-2t}
\left(
C_1\cos(3t)+C_2\sin(3t)
\right)
}$$

## Important Notes {#important-notes .unnumbered}

The real part $\alpha$ controls growth or decay:

$$e^{\alpha t}.$$

If

$$\alpha<0,$$

then the solution decays.

If

$$\alpha>0,$$

then the solution grows.

The imaginary part $\beta$ controls oscillation:

$$\cos(\beta t), \qquad \sin(\beta t).$$

# 5. Reduction of Order {#reduction-of-order .unnumbered}

Reduction of order is used when you already know one solution $y_1(t)$
of a second-order linear homogeneous equation and need to find a second
independent solution $y_2(t)$.

The equation should be in standard form:

$$\boxed{y''+P(t)y'+Q(t)y=0}.$$

If one solution $y_1(t)$ is known, then a second solution is

$$\boxed{
y_2
=
y_1
\int
\frac{e^{-\int P(t)\,dt}}{y_1^2}
\,dt
}$$

## Steps for Reduction of Order {#steps-for-reduction-of-order .unnumbered}

1.  Put the equation in standard form: $$y''+P(t)y'+Q(t)y=0.$$

2.  Identify the known solution: $$y_1(t).$$

3.  Use the formula: $$y_2
        =
        y_1
        \int
        \frac{e^{-\int P(t)\,dt}}{y_1^2}
        \,dt.$$

4.  Simplify the integral.

5.  Multiply by $y_1$.

6.  Ignore unnecessary constant multiples.

## Important Shortcut {#important-shortcut .unnumbered}

If the equation has no $y'$-term after putting it in standard form, then

$$P(t)=0.$$

So

$$e^{-\int P(t)\,dt}=e^0=1.$$

Then the formula becomes

$$\boxed{
y_2=y_1\int \frac{1}{y_1^2}\,dt
}$$

# 6. Fundamental Set of Solutions {#fundamental-set-of-solutions .unnumbered}

For a second-order linear homogeneous equation, we need two linearly
independent solutions.

If

$$y_1$$

and

$$y_2$$

are linearly independent solutions, then they form a fundamental set of
solutions.

The general solution is

$$\boxed{
y=C_1y_1+C_2y_2
}$$

# 7. Wronskian Connection {#wronskian-connection .unnumbered}

The Wronskian helps check whether two solutions are linearly
independent.

$$\boxed{
W(y_1,y_2)=
\begin{vmatrix}
y_1 & y_2\\
y_1' & y_2'
\end{vmatrix}
}$$

So

$$\boxed{
W(y_1,y_2)=y_1y_2'-y_2y_1'
}$$

If

$$W(y_1,y_2)\neq 0,$$

then

$$y_1,\ y_2$$

are linearly independent.

# 8. Quick Root-Type Chart {#quick-root-type-chart .unnumbered}

$$\boxed{
\begin{array}{c|c}
\textbf{Root Type} & \textbf{General Solution Form} \\[0.2cm]
\hline
r_1\neq r_2 \text{ real}
&
C_1e^{r_1t}+C_2e^{r_2t}
\\[0.35cm]

r \text{ repeated}
&
(C_1+C_2t)e^{rt}
\\[0.35cm]

\alpha\pm \beta i
&
e^{\alpha t}
\left(C_1\cos(\beta t)+C_2\sin(\beta t)\right)
\end{array}
}$$

# 9. Exam Tips {#exam-tips .unnumbered}

- Always start with the characteristic equation: $$ar^2+br+c=0.$$

- If the roots are different real numbers, use:
  $$C_1e^{r_1t}+C_2e^{r_2t}.$$

- If the root repeats, multiply the second solution by $t$:
  $$(C_1+C_2t)e^{rt}.$$

- If the roots are complex, write them as: $$\alpha\pm \beta i.$$

- Complex roots give: $$e^{\alpha t}
      \left(C_1\cos(\beta t)+C_2\sin(\beta t)\right).$$

- For reduction of order, first put the equation in standard form:
  $$y''+P(t)y'+Q(t)y=0.$$

- Reduction of order formula: $$y_2
      =
      y_1
      \int
      \frac{e^{-\int P(t)\,dt}}{y_1^2}
      \,dt.$$

- If there is no $y'$-term, then $P(t)=0$, so:
  $$y_2=y_1\int \frac{1}{y_1^2}\,dt.$$

# Math 391 Exam 1 Sample: Solutions {#math-391-exam-1-sample-solutions .unnumbered}

## Problem 1 {#problem-1 .unnumbered}

A tank initially contains $120$ gallons of solution with $10$ pounds of
salt. Fresh water enters at $4$ gal/min, and mixture leaves at $2$
gal/min.

Let

$$Q(t)=\text{amount of salt in the tank at time }t.$$

The volume is increasing because more water enters than leaves:

$$V(t)=120+(4-2)t=120+2t.$$

Fresh water contains no salt, so

$$\text{rate in}=0.$$

The concentration in the tank is

$$\frac{Q(t)}{120+2t}.$$

Since mixture leaves at $2$ gal/min,

$$\text{rate out}=2\frac{Q(t)}{120+2t}.$$

Therefore,

$$\frac{dQ}{dt}=0-2\frac{Q}{120+2t}.$$

Simplify:

$$\frac{dQ}{dt}=-\frac{Q}{60+t}.$$

Separate:

$$\frac{1}{Q}\,dQ=-\frac{1}{60+t}\,dt.$$

Integrate:

$$\ln|Q|=-\ln|60+t|+C.$$

So

$$Q=\frac{C}{60+t}.$$

Use $Q(0)=10$:

$$10=\frac{C}{60}.$$

$$C=600.$$

Thus,

$$\boxed{Q(t)=\frac{600}{60+t}}$$

The tank is full when

$$120+2t=300.$$

$$2t=180$$

$$t=90.$$

So the amount of salt when the tank is full is

$$Q(90)=\frac{600}{60+90}$$

$$Q(90)=\frac{600}{150}=4.$$

$$\boxed{4\text{ pounds of salt}}$$

## Problem 2 {#problem-2 .unnumbered}

### I. {#i. .unnumbered}

$$\frac{dy}{dx}=e^{x+y}$$

Rewrite:

$$\frac{dy}{dx}=e^x e^y.$$

Separate:

$$e^{-y}\,dy=e^x\,dx.$$

Integrate:

$$\int e^{-y}\,dy=\int e^x\,dx.$$

$$-e^{-y}=e^x+C.$$

Rewrite:

$$e^{-y}=C-e^x.$$

Therefore,

$$\boxed{y=-\ln(C-e^x)}$$

### II. {#ii. .unnumbered}

$$y'=1-y^2$$

Separate:

$$\frac{dy}{1-y^2}=dx.$$

Integrate:

$$\int \frac{dy}{1-y^2}=\int dx.$$

$$\frac{1}{2}\ln\left|\frac{1+y}{1-y}\right|=x+C.$$

Thus,

$$\boxed{\frac{1}{2}\ln\left|\frac{1+y}{1-y}\right|=x+C}$$

Equivalently,

$$\boxed{y=\tanh(x+C)}$$

Also, the constant equilibrium solutions are

$$\boxed{y=1}$$

and

$$\boxed{y=-1}.$$

### III. {#iii. .unnumbered}

$$\frac{dy}{dx}=\frac{x^2+xy}{x^2}, \qquad y(1)=2$$

Simplify:

$$\frac{dy}{dx}=1+\frac{y}{x}.$$

Rewrite in linear form:

$$y'-\frac{1}{x}y=1.$$

Here,

$$P(x)=-\frac{1}{x}.$$

The integrating factor is

$$\mu(x)=e^{\int -\frac{1}{x}\,dx}.$$

$$\mu(x)=e^{-\ln|x|}=\frac{1}{x}.$$

Multiply by $\frac{1}{x}$:

$$\frac{1}{x}y'-\frac{1}{x^2}y=\frac{1}{x}.$$

The left side becomes

$$\left(\frac{y}{x}\right)'.$$

So

$$\left(\frac{y}{x}\right)'=\frac{1}{x}.$$

Integrate:

$$\frac{y}{x}=\ln|x|+C.$$

Thus,

$$y=x(\ln|x|+C).$$

Since the initial condition is $y(1)=2$, and $x=1>0$, we use $\ln x$:

$$2=1(\ln 1+C).$$

$$2=C.$$

Therefore,

$$\boxed{y=x(\ln x+2)}$$

### IV. {#iv. .unnumbered}

$$(2xy+y^2)\,dx+(x^2+2xy)\,dy=0$$

Let

$$M(x,y)=2xy+y^2$$

and

$$N(x,y)=x^2+2xy.$$

Check exactness:

$$M_y=2x+2y$$

and

$$N_x=2x+2y.$$

Since

$$M_y=N_x,$$

the equation is exact.

Find $\phi(x,y)$ such that

$$\phi_x=M.$$

Integrate $M$ with respect to $x$:

$$\phi(x,y)=\int (2xy+y^2)\,dx.$$

$$\phi(x,y)=x^2y+xy^2+g(y).$$

Now differentiate with respect to $y$:

$$\phi_y=x^2+2xy+g'(y).$$

Set equal to $N$:

$$x^2+2xy+g'(y)=x^2+2xy.$$

So

$$g'(y)=0.$$

Thus,

$$g(y)=C.$$

The implicit solution is

$$\boxed{x^2y+xy^2=C}.$$

## Problem 3 {#problem-3 .unnumbered}

$$(t^2-9)y''+3ty'+\ln(t)y=\cos(t),
\qquad y(2)=4,\qquad y'(2)=1.$$

We do not need to solve. We only need the interval where the solution is
guaranteed to exist and be unique.

Put the equation in standard second-order linear form by dividing by
$t^2-9$:

$$y''+\frac{3t}{t^2-9}y'
+\frac{\ln(t)}{t^2-9}y
=
\frac{\cos(t)}{t^2-9}.$$

The coefficient functions are

$$\frac{3t}{t^2-9},
\qquad
\frac{\ln(t)}{t^2-9},
\qquad
\frac{\cos(t)}{t^2-9}.$$

We need these to be continuous.

First,

$$\ln(t)$$

requires

$$t>0.$$

Also,

$$t^2-9\neq 0.$$

So

$$t\neq \pm 3.$$

The initial point is

$$t=2.$$

The largest interval containing $2$ that avoids $t=0$ and $t=3$ is

$$\boxed{(0,3)}.$$

## Problem 4 {#problem-4 .unnumbered}

$$t^2y''-2y=0, \qquad t>0$$

One solution is given:

$$y_1=t^2.$$

We want a second independent solution using reduction of order.

First put the equation in standard form:

$$y''-\frac{2}{t^2}y=0.$$

This has the form

$$y''+P(t)y'+Q(t)y=0.$$

Here,

$$P(t)=0.$$

The reduction of order formula is

$$y_2=y_1\int \frac{e^{-\int P(t)\,dt}}{y_1^2}\,dt.$$

Since $P(t)=0$,

$$e^{-\int P(t)\,dt}=1.$$

So

$$y_2=t^2\int \frac{1}{(t^2)^2}\,dt.$$

$$y_2=t^2\int t^{-4}\,dt.$$

$$y_2=t^2\left(-\frac{1}{3t^3}\right).$$

$$y_2=-\frac{1}{3t}.$$

Multiplying by a nonzero constant does not change independence, so we
may take

$$\boxed{y_2=\frac{1}{t}}.$$

## Problem 5 {#problem-5 .unnumbered}

### a) {#a .unnumbered}

$$y''-5y'+6y=0,
\qquad
y(0)=3,
\qquad
y'(0)=0.$$

Use the characteristic equation:

$$r^2-5r+6=0.$$

Factor:

$$(r-2)(r-3)=0.$$

So

$$r=2,\qquad r=3.$$

The general solution is

$$y=C_1e^{2t}+C_2e^{3t}.$$

Differentiate:

$$y'=2C_1e^{2t}+3C_2e^{3t}.$$

Use $y(0)=3$:

$$C_1+C_2=3.$$

Use $y'(0)=0$:

$$2C_1+3C_2=0.$$

Solve the system:

$$C_1=9,
\qquad
C_2=-6.$$

Therefore,

$$\boxed{y=9e^{2t}-6e^{3t}}.$$

### b) {#b .unnumbered}

$$y''+4y'+5y=0$$

Use the characteristic equation:

$$r^2+4r+5=0.$$

Use the quadratic formula:

$$r=\frac{-4\pm\sqrt{16-20}}{2}.$$

$$r=\frac{-4\pm\sqrt{-4}}{2}.$$

$$r=-2\pm i.$$

For roots

$$r=\alpha\pm \beta i,$$

the solution is

$$y=e^{\alpha t}(C_1\cos(\beta t)+C_2\sin(\beta t)).$$

Here,

$$\alpha=-2,
\qquad
\beta=1.$$

Therefore,

$$\boxed{y=e^{-2t}(C_1\cos t+C_2\sin t)}.$$

## Problem 6 {#problem-6 .unnumbered}

$$ty''-4y'+ty=0,
\qquad t>0.$$

We want the form of the Wronskian.

First divide by $t$:

$$y''-\frac{4}{t}y'+y=0.$$

For a second-order linear equation

$$y''+p(t)y'+q(t)y=0,$$

Abel's formula says

$$W(t)=Ce^{-\int p(t)\,dt}.$$

Here,

$$p(t)=-\frac{4}{t}.$$

Therefore,

$$W(t)=Ce^{-\int -\frac{4}{t}\,dt}.$$

$$W(t)=Ce^{4\ln t}.$$

$$W(t)=Ct^4.$$

Thus,

$$\boxed{W(y_1,y_2)=Ct^4}.$$

The correct multiple-choice answer is

$$\boxed{\text{c)}}$$

## Problem 7 {#problem-7 .unnumbered}

$$y''-4y=0$$

The characteristic equation is

$$r^2-4=0.$$

$$(r-2)(r+2)=0.$$

So

$$r=2,\qquad r=-2.$$

A fundamental set must consist of two linearly independent solutions
that span

$$e^{2x},\qquad e^{-2x}.$$

The set

$$\{e^{2x},\cos(2x)\}$$

is not a fundamental set because

$$\cos(2x)$$

is not a solution of

$$y''-4y=0.$$

Therefore, the correct answer is

$$\boxed{\text{d)}}$$

## Problem 8 {#problem-8 .unnumbered}

$$(5\ln(t)-2)\frac{d^4y}{dt^4}
-\sin(t)\frac{d^2y}{dt^2}
=t^2+5$$

The highest derivative is

$$\frac{d^4y}{dt^4}.$$

So the equation is fourth order.

It is an ordinary differential equation because the derivatives are with
respect to one variable, $t$.

It is linear because $y$ and its derivatives are not squared, multiplied
together, or placed inside nonlinear functions.

Therefore, the equation is classified as

$$\boxed{\text{linear, fourth-order, ordinary differential equation}.}$$

The correct multiple-choice answer is

$$\boxed{\text{e)}}$$

## Problem 9 {#problem-9 .unnumbered}

$$y''-6y'+9y=0$$

Use the characteristic equation:

$$r^2-6r+9=0.$$

Factor:

$$(r-3)^2=0.$$

So there is a repeated root:

$$r=3.$$

For a repeated root $r$, the general solution is

$$y=(C_1+C_2x)e^{rx}.$$

Thus,

$$\boxed{y=(C_1+C_2x)e^{3x}}.$$

The correct multiple-choice answer is

$$\boxed{\text{c)}}$$

# Exam 1: Memorization Sheet {#exam-1-memorization-sheet .unnumbered}

# 1. Basic Classification {#basic-classification .unnumbered}

## Order {#order .unnumbered}

The **order** is the highest derivative that appears.

$$y' \Rightarrow \text{first order}$$

$$y'' \Rightarrow \text{second order}$$

$$y^{(n)} \Rightarrow \text{\(n\)-th order}$$

For PDEs, count the total number of derivative subscripts:

$$u_{xx} \Rightarrow \text{second order}$$

$$u_{xxyy} \Rightarrow \text{fourth order}$$

## Linear vs. Nonlinear {#linear-vs.-nonlinear-1 .unnumbered}

A differential equation is **linear** if $y, y', y'', \ldots$ appear
only to the first power, are not multiplied together, and are not inside
nonlinear functions.

General linear form:

$$a_n(t)y^{(n)}+a_{n-1}(t)y^{(n-1)}+\cdots+a_1(t)y'+a_0(t)y=g(t)$$

Coefficients may depend on $t$, but not on $y$.

Nonlinear examples:

$$y^2,\qquad (y')^2,\qquad yy'',\qquad \sin(y),\qquad e^y.$$

# 2. Four Main First-Order Methods {#four-main-first-order-methods .unnumbered}

## A. Separable Equations {#a.-separable-equations .unnumbered}

**Form:**

$$\frac{dy}{dx}=f(x)g(y)$$

Separate:

$$\frac{1}{g(y)}\,dy=f(x)\,dx$$

Integrate:

$$\int \frac{1}{g(y)}\,dy=\int f(x)\,dx$$

$$\boxed{\text{All \(y\)'s with \(dy\), all \(x\)'s with \(dx\).}}$$

## B. Linear Equations {#b.-linear-equations .unnumbered}

**Form:**

$$y'+P(x)y=Q(x)$$

or

$$y'+P(t)y=Q(t)$$

Integrating factor:

$$\boxed{\mu(x)=e^{\int P(x)\,dx}}$$

After multiplying by $\mu$:

$$\boxed{(\mu y)'=\mu Q(x)}$$

Then:

$$\mu y=\int \mu Q(x)\,dx+C$$

So:

$$\boxed{
y=\frac{1}{\mu}
\left(
\int \mu Q(x)\,dx+C
\right)
}$$

## C. Exact Equations {#c.-exact-equations .unnumbered}

**Form:**

$$M(x,y)\,dx+N(x,y)\,dy=0$$

Exactness test:

$$\boxed{M_y=N_x}$$

If exact, find $\phi(x,y)$ such that

$$\phi_x=M$$

and

$$\phi_y=N.$$

Solution:

$$\boxed{\phi(x,y)=C}$$

Method:

$$\phi(x,y)=\int M(x,y)\,dx+g(y)$$

Then differentiate:

$$\phi_y=N$$

Solve for $g'(y)$, integrate to get $g(y)$, then write:

$$\phi(x,y)=C.$$

## D. Homogeneous First-Order Equations {#d.-homogeneous-first-order-equations .unnumbered}

**Form:**

$$\frac{dy}{dx}=F\left(\frac{y}{x}\right)$$

Usually:

$$\frac{dy}{dx}=\frac{\text{top}}{\text{bottom}}$$

where the top and bottom have the same total degree.

Use:

$$\boxed{y=vx}$$

$$\boxed{y'=v+x\frac{dv}{dx}}$$

After solving for $v$, substitute back:

$$\boxed{v=\frac{y}{x}}$$

## Degree Test for Homogeneous {#degree-test-for-homogeneous .unnumbered}

Terms like

$$x^2,\ xy,\ y^2$$

all have degree $2$.

Terms like

$$x,\ y$$

have degree $1$.

If the numerator and denominator are both homogeneous of the same
degree, try

$$y=vx.$$

# 3. Important Warning: Two Meanings of Homogeneous {#important-warning-two-meanings-of-homogeneous .unnumbered}

## First-Order Homogeneous {#first-order-homogeneous .unnumbered}

$$\frac{dy}{dx}=F\left(\frac{y}{x}\right)$$

Use:

$$y=vx.$$

## Linear Homogeneous {#linear-homogeneous .unnumbered}

$$y'+P(t)y=0$$

or

$$ay''+by'+cy=0.$$

This means the right-hand side is zero.

$$\boxed{\text{Same word, different meanings.}}$$

# 4. Initial Value Problems {#initial-value-problems-1 .unnumbered}

An IVP gives a condition such as

$$y(t_0)=y_0.$$

Steps:

1.  Solve the differential equation.

2.  Plug in the initial condition.

3.  Solve for $C$.

4.  If you get $y^2=\cdots$, choose $+\sqrt{\cdots}$ or $-\sqrt{\cdots}$
    using the initial condition.

$$\boxed{\text{Use the initial condition at the end.}}$$

# 5. Interval of Definition / Existence Interval {#interval-of-definition-existence-interval .unnumbered}

For a first-order linear IVP:

$$y'+P(t)y=Q(t)$$

the solution is guaranteed on the largest interval containing $t_0$
where $P(t)$ and $Q(t)$ are continuous.

For a second-order linear IVP:

$$y''+p(t)y'+q(t)y=g(t)$$

the solution is guaranteed on the largest interval containing $t_0$
where $p(t),q(t),g(t)$ are continuous.

## Things to Watch For {#things-to-watch-for .unnumbered}

$$\ln(t) \Rightarrow t>0$$

$$\tan(t) \Rightarrow \cos(t)\neq 0$$

$$\text{denominators} \neq 0$$

$$\sqrt{\cdots} \Rightarrow \text{inside must be } \geq 0$$

$$\boxed{\text{Do not solve for existence interval problems.}}$$

# 6. Long-Term Behavior {#long-term-behavior-1 .unnumbered}

As $t\to\infty$:

$$e^{-kt}\to 0 \quad \text{if } k>0$$

$$e^{kt}\to \infty \quad \text{if } k>0$$

$$\frac{1}{t}\to 0$$

$$t,\ t^2,\ t^3\to\infty$$

$$\sin(kt),\ \cos(kt) \text{ oscillate forever.}$$

$$\boxed{\text{The dominant term controls long-term behavior.}}$$

# 7. Direction Fields {#direction-fields-1 .unnumbered}

For

$$y'=f(t,y),$$

the slope at each point $(t,y)$ is

$$f(t,y).$$

Direction fields show:

$$\text{increasing/decreasing behavior}$$

$$\text{equilibrium solutions}$$

$$\text{long-term behavior}$$

$$\text{whether solutions grow, decay, or approach a constant.}$$

# 8. Equilibrium Solutions {#equilibrium-solutions-1 .unnumbered}

For autonomous equations:

$$y'=f(y),$$

equilibrium solutions occur when

$$f(y)=0.$$

Then:

$$y'=0$$

so $y$ is constant.

$$\boxed{y=C}$$

# 9. Tank / Mixing Problems {#tank-mixing-problems .unnumbered}

Main formula:

$$\boxed{\frac{dQ}{dt}=\text{rate in}-\text{rate out}}$$

where $Q(t)$ is amount of salt/substance.

$$\text{rate in}=(\text{concentration in})(\text{flow rate in})$$

$$\text{rate out}=(\text{concentration in tank})(\text{flow rate out})$$

Tank concentration:

$$\frac{Q(t)}{V(t)}$$

If volume changes:

$$\boxed{V(t)=V_0+(\text{rate in}-\text{rate out})t}$$

Fresh water means:

$$\text{concentration in}=0.$$

Tank full time:

$$V(t)=\text{capacity}.$$

# 10. Growth, Decay, Deposits, and Withdrawals {#growth-decay-deposits-and-withdrawals .unnumbered}

Basic exponential growth/decay:

$$\frac{dS}{dt}=rS$$

Solution:

$$\boxed{S(t)=S_0e^{rt}}$$

With constant deposit/input $k$:

$$\frac{dS}{dt}=rS+k$$

Solution:

$$\boxed{
S(t)=S_0e^{rt}+\frac{k}{r}\left(e^{rt}-1\right)
}$$

Equivalent form:

$$\boxed{
S(t)=-\frac{k}{r}+Ce^{rt}
}$$

Withdrawal means $k<0$.

# 11. Second-Order Equations with $y$ Missing {#second-order-equations-with-y-missing-1 .unnumbered}

If $y$ is missing, but $t,y',y''$ appear, use:

$$\boxed{v=y'}$$

$$\boxed{v'=y''}$$

This usually becomes a first-order equation in $v$, often linear:

$$v'+P(t)v=Q(t).$$

After solving for $v$, use:

$$v=y'$$

Then integrate:

$$y=\int v(t)\,dt.$$

$$\boxed{\text{Missing \(y\): } y'=v,\quad y''=v'}$$

# 12. Second-Order Equations with $t$ Missing {#second-order-equations-with-t-missing-1 .unnumbered}

If $t$ is missing, but $y,y',y''$ appear, use:

$$\boxed{v=y'}$$

Because $v$ is a function of $y$,

$$y''=\frac{dv}{dt}$$

and by the chain rule:

$$\frac{dv}{dt}=\frac{dv}{dy}\frac{dy}{dt}.$$

Since

$$\frac{dy}{dt}=v,$$

we get:

$$\boxed{y''=v\frac{dv}{dy}}$$

This usually becomes separable in $v$ and $y$.

Then after solving for $v$, use:

$$v=y'=\frac{dy}{dt}.$$

$$\boxed{\text{Missing \(t\): } y'=v,\quad y''=v\frac{dv}{dy}}$$

# 13. Constant-Coefficient Second-Order Linear Equations {#constant-coefficient-second-order-linear-equations-1 .unnumbered}

General form:

$$ay''+by'+cy=0$$

Characteristic equation:

$$\boxed{ar^2+br+c=0}$$

The roots determine the form of the solution.

# 14. Distinct Real Roots {#distinct-real-roots-1 .unnumbered}

If

$$r_1\neq r_2$$

are real roots, then:

$$\boxed{y=C_1e^{r_1t}+C_2e^{r_2t}}$$

# 15. Repeated Roots {#repeated-roots-1 .unnumbered}

If the characteristic equation has a repeated root

$$r,$$

then:

$$\boxed{y=(C_1+C_2t)e^{rt}}$$

or:

$$\boxed{y=C_1e^{rt}+C_2te^{rt}}$$

$$\boxed{\text{Repeated root means multiply the second solution by }t.}$$

# 16. Complex Roots {#complex-roots-1 .unnumbered}

If the roots are:

$$r=\alpha\pm \beta i,$$

then:

$$\boxed{
y=e^{\alpha t}
\left(
C_1\cos(\beta t)+C_2\sin(\beta t)
\right)
}$$

$$\alpha=\text{real part}$$

$$\beta=\text{imaginary coefficient}$$

The real part controls growth/decay:

$$e^{\alpha t}$$

The imaginary part controls oscillation:

$$\cos(\beta t),\qquad \sin(\beta t).$$

# 17. Root-Type Chart {#root-type-chart .unnumbered}

$$\boxed{
\begin{array}{c|c}
\textbf{Root Type} & \textbf{Solution Form} \\[0.2cm]
\hline
r_1\neq r_2 \text{ real}
&
C_1e^{r_1t}+C_2e^{r_2t}
\\[0.35cm]

r \text{ repeated}
&
(C_1+C_2t)e^{rt}
\\[0.35cm]

\alpha\pm\beta i
&
e^{\alpha t}
\left(C_1\cos(\beta t)+C_2\sin(\beta t)\right)
\end{array}
}$$

# 18. Exponential Trial Solutions {#exponential-trial-solutions-1 .unnumbered}

If a problem asks for solutions of the form:

$$y=e^{rt},$$

then remember:

$$y'=re^{rt}$$

$$y''=r^2e^{rt}$$

$$y'''=r^3e^{rt}$$

$$y^{(n)}=r^ne^{rt}$$

Substitute into the differential equation, factor out $e^{rt}$, and
solve the polynomial in $r$.

$$\boxed{e^{rt}\neq 0}$$

# 19. Reduction of Order {#reduction-of-order-1 .unnumbered}

Use reduction of order when one solution $y_1(t)$ is given and you need
a second independent solution.

Put the equation in standard form first:

$$\boxed{y''+P(t)y'+Q(t)y=0}$$

Formula:

$$\boxed{
y_2
=
y_1
\int
\frac{e^{-\int P(t)\,dt}}{y_1^2}
\,dt
}$$

If there is no $y'$-term, then:

$$P(t)=0$$

so:

$$e^{-\int P(t)\,dt}=1$$

and the formula becomes:

$$\boxed{
y_2=y_1\int \frac{1}{y_1^2}\,dt
}$$

# 20. Wronskian {#wronskian-1 .unnumbered}

For two functions $y_1,y_2$, the Wronskian is:

$$\boxed{
W(y_1,y_2)=
\begin{vmatrix}
y_1 & y_2 \\
y_1' & y_2'
\end{vmatrix}
}$$

So:

$$\boxed{
W(y_1,y_2)=y_1y_2'-y_2y_1'
}$$

If

$$W(y_1,y_2)\neq 0,$$

then $y_1,y_2$ are linearly independent.

If $y_1,y_2$ are linearly independent solutions of a second-order linear
homogeneous equation, then they form a fundamental set of solutions.

General solution:

$$\boxed{
y=C_1y_1+C_2y_2
}$$

# 21. Abel's Theorem {#abels-theorem-1 .unnumbered}

For a second-order linear homogeneous equation in standard form:

$$\boxed{
y''+p(t)y'+q(t)y=0
}$$

Abel's Theorem says:

$$\boxed{
W(t)=Ce^{-\int p(t)\,dt}
}$$

Important: put the equation in standard form first.

If the equation is:

$$a(t)y''+b(t)y'+c(t)y=0,$$

divide by $a(t)$:

$$y''+\frac{b(t)}{a(t)}y'+\frac{c(t)}{a(t)}y=0.$$

Then:

$$p(t)=\frac{b(t)}{a(t)}.$$

So:

$$\boxed{
W(t)=Ce^{-\int \frac{b(t)}{a(t)}\,dt}
}$$

$$\boxed{\text{For Abel's Theorem, find the coefficient of } y'.}$$

# 22. Superposition Principle {#superposition-principle-1 .unnumbered}

For a linear homogeneous equation:

$$L[y]=0,$$

if $y_1$ and $y_2$ are solutions, then:

$$\boxed{
C_1y_1+C_2y_2
}$$

is also a solution.

For a nonhomogeneous equation:

$$L[y]=g(t),$$

the general solution is:

$$\boxed{
y=y_h+y_p
}$$

where:

$$y_h=\text{general homogeneous solution}$$

$$y_p=\text{one particular solution}$$

# 23. Fundamental Set of Solutions {#fundamental-set-of-solutions-1 .unnumbered}

For a second-order linear homogeneous equation, a fundamental set is two
linearly independent solutions:

$$\{y_1,y_2\}.$$

Then:

$$\boxed{
y=C_1y_1+C_2y_2
}$$

is the general solution.

To check independence:

$$W(y_1,y_2)\neq 0.$$

# 24. Common Integrals to Memorize {#common-integrals-to-memorize .unnumbered}

$$\boxed{\int x^n\,dx=\frac{x^{n+1}}{n+1}+C,\qquad n\neq -1}$$

$$\boxed{\int \frac{1}{x}\,dx=\ln|x|+C}$$

$$\boxed{\int e^x\,dx=e^x+C}$$

$$\boxed{\int e^{-x}\,dx=-e^{-x}+C}$$

$$\boxed{\int \sin x\,dx=-\cos x+C}$$

$$\boxed{\int \cos x\,dx=\sin x+C}$$

$$\boxed{\int \sec^2 x\,dx=\tan x+C}$$

$$\boxed{\int \frac{1}{1+x^2}\,dx=\tan^{-1}x+C}$$

$$\boxed{\int \frac{1}{v^2}\,dv=-\frac{1}{v}+C}$$

$$\boxed{\int \ln|y|\,dy=y\ln|y|-y+C}$$

# 25. Useful Log Rules {#useful-log-rules .unnumbered}

$$\ln a+\ln b=\ln(ab)$$

$$\ln a-\ln b=\ln\left(\frac{a}{b}\right)$$

$$a\ln b=\ln(b^a)$$

If:

$$\ln|v|=-\ln|y|+C,$$

then:

$$\ln|v|+\ln|y|=C$$

$$\ln|vy|=C$$

$$vy=C$$

so:

$$\boxed{v=\frac{C}{y}}$$

# 26. Partial Fractions {#partial-fractions-1 .unnumbered}

Use partial fractions for rational functions.

If you see:

$$\frac{P(v)}{(v-a)(v-b)},$$

write:

$$\frac{P(v)}{(v-a)(v-b)}
=
\frac{A}{v-a}+\frac{B}{v-b}.$$

Then integrate using:

$$\boxed{
\int \frac{1}{v-a}\,dv=\ln|v-a|+C
}$$

Partial fractions often appear after using:

$$y=vx.$$

# 27. Integration by Parts / Tabular Method {#integration-by-parts-tabular-method-1 .unnumbered}

Use integration by parts for products like:

$$xe^x,\qquad x\sin x,\qquad t\cos(2t).$$

Formula:

$$\boxed{\int u\,dv=uv-\int v\,du}$$

Common integral:

$$\boxed{
\int xe^x\,dx=e^x(x-1)+C
}$$

# 28. Most Important Exam Decision Tree {#most-important-exam-decision-tree .unnumbered}

$$\boxed{
\begin{array}{c}
\text{Can I separate variables?} \Rightarrow \text{Separable} \\[0.2cm]
\text{Can I write } y'+P(x)y=Q(x)? \Rightarrow \text{Linear} \\[0.2cm]
\text{Can I write } Mdx+Ndy=0 \text{ and } M_y=N_x? \Rightarrow \text{Exact} \\[0.2cm]
\text{Does it depend on } y/x? \Rightarrow \text{Homogeneous, use } y=vx \\[0.2cm]
\text{Is } y \text{ missing from a second-order equation?} \Rightarrow y'=v,\ y''=v' \\[0.2cm]
\text{Is } t \text{ missing from a second-order equation?} \Rightarrow y'=v,\ y''=v\frac{dv}{dy} \\[0.2cm]
\text{Constant coefficients?} \Rightarrow \text{Characteristic equation}
\end{array}
}$$

# 29. Absolute Must-Memorize Formula List {#absolute-must-memorize-formula-list .unnumbered}

$$\boxed{y'+P(t)y=Q(t)}$$

$$\boxed{\mu(t)=e^{\int P(t)\,dt}}$$

$$\boxed{(\mu y)'=\mu Q(t)}$$

$$\boxed{M_y=N_x}$$

$$\boxed{y=vx}$$

$$\boxed{y'=v+xv'}$$

$$\boxed{y=e^{rt}}$$

$$\boxed{y^{(n)}=r^ne^{rt}}$$

$$\boxed{ar^2+br+c=0}$$

$$\boxed{r_1\neq r_2:\ y=C_1e^{r_1t}+C_2e^{r_2t}}$$

$$\boxed{r \text{ repeated}:\ y=(C_1+C_2t)e^{rt}}$$

$$\boxed{r=\alpha\pm\beta i:\ y=e^{\alpha t}(C_1\cos \beta t+C_2\sin \beta t)}$$

$$\boxed{\text{Missing }y:\ y'=v,\ y''=v'}$$

$$\boxed{\text{Missing }t:\ y'=v,\ y''=v\frac{dv}{dy}}$$

$$\boxed{W=y_1y_2'-y_2y_1'}$$

$$\boxed{W(t)=Ce^{-\int p(t)\,dt}}$$

$$\boxed{y_2=y_1\int \frac{e^{-\int P(t)\,dt}}{y_1^2}\,dt}$$

$$\boxed{\frac{dQ}{dt}=\text{rate in}-\text{rate out}}$$
