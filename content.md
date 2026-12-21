In the code cell below use the `scipy.integrate.quad()` function to calculate the definite integrals given below. In each case, an approximate numerical value is given so you can check you're producing the right answer.

$$
\int_0^1 x^2 \, dx &\approx 0.333 \\
\int_{\pi}^{2\pi} \sin(x) \, dx &\approx -2 \\
\int_1^3 (x^2 + x - 3) \, dx &\approx 1.718 \\
$$

```py-cell
# Write your code here

```

# Hints

Click below for hints:

> [!HIDDEN]
> * You may find it helpful to use `math.sin`{.python} and `math.pi`{.python}.
> * You can define your own function if an appropriate one doesn't already exist in the `math`{.python} module.
> * Remember that `scipy.integrate.quad()`{.python} returns a tuple, where the first element is the integral value and the second element is an estimate of the absolute error.

# Sample Solution

Click below to reveal the sample solution

> [!HIDDEN]
>
> ```py-cell
> import math
> from scipy.integrate import quad
>
> # Integral of x^2 from 0 to 1
> def f(x):
>     return x**2
> result1, error1 = quad(f, 0, 1)
> print(result1)
>
> # Integral of sin(x) from pi to 2*pi
> result2, error2 = quad(math.sin, math.pi, 2*math.pi)
> print(result2)
>
> # Integral of x^2 + x - 3 from 1 to 3
> def g(x):
>     return x**2 + x - 3
> result3, error3 = quad(g, 1, 3)
> print(result3)
> ```
>
> Note that it is perfectly acceptable to pass a function you define yourself or a built-in function such as `math.sin`{.python} to `scipy.integrate.quad()`{.python}.

