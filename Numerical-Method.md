<details><summary>Numerical Method</summary>

```python
```

</details>

<!-- ---------------------------------------------------------------------------------------------------------------------------- -->
# [numerical computation]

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
