<details><summary>Numerical Method</summary>

```python
```

</details>

<!-- ---------------------------------------------------------------------------------------------------------------------------- -->
# [linear algebra]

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

np.isclose(X,Y)
```

</details>



<br><br><br>

***



<!-- ---------------------------------------------------------------------------------------------------------------------------- -->
# [Numerical Methods for Ordinary Differential Equations]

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
# [Numerical Methods for Partial Differential Equations]

<br><br><br>

***
