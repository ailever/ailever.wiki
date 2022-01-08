<details><summary>Numerical Method</summary>

```python
```

</details>


<!-- ---------------------------------------------------------------------------------------------------------------------------- -->
# [fitting]

<details><summary>Taylor Series Fitting</summary>

```python
import numpy as np
import matplotlib.pyplot as plt

def taylor_series(x, coef):
    degree = len(coef) - 1
    value = 0
    for i in range(degree+1):
        value += coef[i]*x**(degree-i)
    return value

xdata = np.linspace(-3, 3, 100)
ydata = xdata**3

degree = 3
coef = np.polyfit(xdata, ydata, degree); print(f'Coefficients: {coef}')

# Plot the result
plt.plot(xdata, ydata)
plt.plot(xdata, taylor_series(xdata, coef), ':')
plt.xlabel('x')
plt.ylabel('y')
plt.show()
```

</details>

<details><summary>Fourier Series Fitting</summary>

```python
from symfit import parameters, variables, sin, cos, Fit
import numpy as np
import matplotlib.pyplot as plt

def fourier_series(x, f, n=0):
    # Make the parameter objects for all the terms
    a0, *A = parameters(','.join([f'a{i}' for i in range(0, n + 1)]))
    B = parameters(','.join([f'b{i}' for i in range(1, n + 1)]))
    # Construct the series
    series = a0 + sum(ai*cos(i*f*x) + bi*sin(i*f*x)
                     for i, (ai, bi) in enumerate(zip(A, B), start=1))
    return series

x, y = variables('x, y')
w, = parameters('w')
model_dict = {y: fourier_series(x, f=w, n=3)}
print(model_dict)

# Make step function data
xdata = np.linspace(-np.pi, np.pi)
ydata = np.zeros_like(xdata)
ydata[xdata > 0] = 1

# Define a Fit object for this model and data
fit = Fit(model_dict, x=xdata, y=ydata)
fit_result = fit.execute()
print(fit_result)

# Plot the result
plt.plot(xdata, ydata)
plt.plot(xdata, fit.model(x=xdata, **fit_result.params).y, ls=':')
plt.xlabel('x')
plt.ylabel('y')
plt.show()
```

</details>


<details><summary>Curve Fitting</summary>

```python
import numpy as np
from scipy.optimize import curve_fit
import matplotlib.pyplot as plt

def func(x, a, b, c):
    return a * np.exp(-b * x) + c

xdata = np.linspace(0, 4, 50)
y = func(xdata, 2.5, 1.3, 0.5)

popt, pcov = curve_fit(func, xdata, y)
plt.plot(xdata, func(xdata, 2.5, 1.3, 0.5))
plt.plot(xdata, func(xdata, *popt), lw=0, marker='o')
```

</details>


<details><summary>Distribution Fitting</summary>

```python
from scipy.stats import norm
import matplotlib.pyplot as plt

param1 = 1.
param2 = 2.
data = norm.rvs(param1, param2, size=1000, random_state=123)
params = norm.fit(data)

axes = plt.subplots(2,1)[1]
stats.probplot(data, dist=stats.norm, fit=True, plot=axes[1])
axes[0].plot(norm.pdf(np.linspace(-1, 3, 1000), param1, param2))
axes[0].plot(norm.pdf(np.linspace(-1, 3, 1000), *params))
plt.tight_layout()
```

</details>



<br><br><br>

***


<!-- ---------------------------------------------------------------------------------------------------------------------------- -->
# [linear algebra]

<details><summary>Inverse Matrix</summary>

```python
import numpy as np
from numpy import linalg

x = np.array([[1,2],
              [2,3]]) 
inv_x = np.linalg.inv(x) 

x@inv_x
```

</details>



<details><summary>LU Decomposition</summary>

```python
import numpy as np
from scipy import linalg

A = np.array([[1, 2, 3],
              [4, 5, 6],
              [7, 8, 9]])

P, L, U = linalg.lu(A)
P@L@U
```

</details>

<details><summary>QR Decomposition</summary>

```python
import numpy as np
from numpy import linalg

A = np.array([[1, 2],
              [3, 4],
              [5, 6]])

Q, R = linalg.qr(A)
Q@R
```

</details>

<details><summary>Cholesky Decomposition</summary>

```python
import numpy as np
from numpy import linalg

A = np.array([[2, 1, 1],
              [1, 2, 1],
              [1, 1, 2]])

L = linalg.cholesky(A)
L@L.T
```

</details>


<details><summary>Eigen Decomposition</summary>

```python
import numpy as np
from numpy import linalg

A = np.array([[1, 2, 3],
              [4, 7, 6],
              [7, 8, 10]])

eigen_values, eigen_vectors = linalg.eig(A)

Q = eigen_vectors
L = np.diag(eigen_values)
R = linalg.inv(Q)

Q@L@R
```

</details>



<details><summary>Singular Value Decomposition</summary>

```python
import numpy as np
from scipy import linalg

A = np.array([[1, 2, 3],
              [4, 7, 6],
              [7, 8, 10]])

U, s, V = linalg.svd(A)
S = np.diag(s)
U@S@V
```

</details>



<details><summary>Eigen-Value Problems</summary>

```python
import numpy as np
from numpy import linalg

A = np.array([[1, 2, 3],
              [4, 7, 6],
              [7, 8, 10]])

eigen_values, eigen_vectors = linalg.eig(A)
X = A@eigen_vectors
Y = eigen_values*eigen_vectors

print(np.isclose(X,Y))
"""
print('* First eigen-vector(column vector)')
print(A@eigen_vectors[:,0])                      # left-side
print(eigen_values[0]*eigen_vectors[:,0])    # right-side

print('* Seconde eigen-vector(column vector)')
print(A@eigen_vectors[:,1])                      # left-side
print(eigen_values[1]*eigen_vectors[:,1])    # right-side

print('* Third eigen-vector(column vector)')
print(A@eigen_vectors[:,2])                      # left-side
print(eigen_values[2]*eigen_vectors[:,2])    # right-side
"""
```

</details>



<br><br><br>

***



<!-- ---------------------------------------------------------------------------------------------------------------------------- -->
# [ordinary differential equation]

<details><summary>Euler Method</summary>

```python
import numpy as np
import matplotlib.pyplot as plt

g = 9.8; gamma=1.0; dt = 0.05; maxt = 10.0
v = 0.0

f_at_t = lambda v : g-gamma*v

t_arr = []
v_arr = []
for t in np.arange(0, maxt, dt):
   t_arr.append(t)
   v_arr.append(v)
   v += dt*f_at_t(v)
plt.plot(t_arr,v_arr)
plt.show()
```

</details>





<details><summary>Runge–Kutta</summary>

```python
import numpy as np
import matplotlib.pyplot as plt

g = 9.8; gamma=1.0; dt = 0.05; maxt = 10.0
v = 0.0

f_at_t1 = lambda v : g-gamma*v
f_at_t2 = lambda v, h : v + h*f_at_t1(v)

t_arr = []
v_arr = []
for t in np.arange(0, maxt, dt):
   t_arr.append(t)
   v_arr.append(v)
   v += dt*f_at_t1(f_at_t2(v, dt/2))
plt.plot(t_arr,v_arr)
plt.show()
```

</details>

<br><br><br>

***



<!-- ---------------------------------------------------------------------------------------------------------------------------- -->
# [partial differential equation]

<br><br><br>

***



<!-- ---------------------------------------------------------------------------------------------------------------------------- -->
# [symbolic computing]

<details><summary>Define Symbols</summary>

```python
import sympy
from sympy.abc import i,j,k
from sympy import MatrixSymbol

x = sympy.Symbol('x')
z = sympy.symbols('y, z')
c = sympy.symbols('c_0:5')
M = MatrixSymbol('M', i, j)
```

</details>


<details><summary>Mathematical Formula Expression</summary>

```python
from sympy.abc import n
from sympy import Matrix, MatrixSymbol

E = {}
def P(Expressions, order=None):
    """
    E = {}

    E[0] = ~
    E[1] = ~
    ...

    P(E)
    P(E, 6)
    P(E, (3,4))
    P(E, (3,))
    """
    if isinstance(order, tuple):
        if len(order) != 1:
            for i in order:
                print(f'- E[{i}] > {Expressions[i]}')
            print(f'\n * E[{len(Expressions)-1}] Expression > {Expressions[len(Expressions)-1]}')
            return Expressions[len(Expressions)-1]
        else:
            print(f'\n * E[{order[0]}] Expression > {Expressions[order[0]]}')
            return Expressions[order[0]]
    for i, expr in Expressions.items():
        if order:
            if i == order or i == order + 1:
                print('*', '---'*20, '*')
        if i == len(Expressions) - 1:
            print('---'*10)
        print(f'E[{i}] : {expr}')
        for j, arg in enumerate(expr.args):
            print(f' - args[{j}] :', arg)
            for k, arg in enumerate(arg.args):
                print(f'   - args[{k}] :', arg)

    if order:
        expr = Expressions[order]
        print(f'\n * E[{order}] Expression > {expr}')
        return expr
    else:
        print(f'\n * E[{i}] Expression > {expr}')
        return expr

X = MatrixSymbol('X',n,n)
b = MatrixSymbol('b',n,1)
y = MatrixSymbol('y',n,1)

e = y - X*b
E[0] = (e.T@e).diff(b)
E[1] = E[0].expand()
E[2] = -E[1].args[0] - E[1].args[1]

P(E)
```

</details>


<details><summary>Matrix</summary>

```python
from sympy.abc import n
from sympy import Matrix, MatrixSymbol, FunctionMatrix, Lambda

X = MatrixSymbol('X',n,n)
b = MatrixSymbol('b',n,1)
y = MatrixSymbol('y',n,1)

Matrix(X.subs(n, 5)).applyfunc(lambda x: x**2)


i,j,k,l = sympy.symbols('i,j,k,l')
f = sympy.Function('f')

M = FunctionMatrix(i,j, 'lambda k,l : k+l')
#M = FunctionMatrix(i,j, Lambda((k,l), k+l))
#M = FunctionMatrix(i,j, f).subs(f, Lambda((k,l), k+l))
M.subs(i, 3).subs(j, 2).as_explicit()
```

</details>




<br><br><br>

***

