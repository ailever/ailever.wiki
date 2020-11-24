<details><summary>Statistics</summary>

```python
```

</details>


<!-- ---------------------------------------------------------------------------------------------------------------------------- -->
# [correlation]


<br><br><br>

***

<!-- ---------------------------------------------------------------------------------------------------------------------------- -->
# [time series]

<br><br><br>

***

<!-- ---------------------------------------------------------------------------------------------------------------------------- -->
# [regression]

<br><br><br>

***

<!-- ---------------------------------------------------------------------------------------------------------------------------- -->
# [hypothesis test]

<details><summary>independent t-test</summary>

```python
import numpy as np
from scipy.stats import ttest_ind

# seed the random number generator
np.random.seed(1)

# generate two independent samples
data1 = 5 * np.random.randn(100) + 50
data2 = 5 * np.random.randn(100) + 51

# compare samples
stat, p = ttest_ind(data1, data2)
print('Statistics=%.3f, p=%.3f' % (stat, p))

# interpret
alpha = 0.05
if p > alpha:
    print('Same distributions (fail to reject H0)')
else:
    print('Different distributions (reject H0)')
```

</details>







<details><summary>paired t-test</summary>

```python
import numpy as np
from scipy.stats import ttest_rel

# seed the random number generator
np.random.seed(1)

# generate two dependent samples
data1 = 5 * np.random.randn(100) + 50
data2 = data1 + np.random.normal(0.01, 0.1, size=100)

# compare samples
stat, p = ttest_rel(data1, data2)
print('Statistics=%.3f, p=%.3f' % (stat, p))

# interpret
alpha = 0.05
if p > alpha:
    print('Same distributions (fail to reject H0)')
else:
    print('Different distributions (reject H0)')
```

</details>





<details><summary>Shapiro–Wilk test</summary>

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy import stats
import statsmodels.api as sm

data = 5 * np.random.normal(size=100) + 50

# normality test
stat, p = stats.shapiro(data)
print('Statistics=%.3f, p=%.3f' % (stat, p))

# interpret
alpha = 0.05
if p > alpha:
    print('Sample looks Gaussian (fail to reject H0)')
else:
    print('Sample does not look Gaussian (reject H0)')

_, axes = plt.subplots(2,1)
axes[0].hist(data, bins=30)
sm.graphics.qqplot(data, ax=axes[1])
axes[0].grid(True)
axes[1].grid(True)
plt.show()
```

</details>


<details><summary>ANOVA : one-way</summary>

```python
import numpy as np
from scipy.stats import f_oneway

#%%  the ANOVA test
# seed the random number generator
np.random.seed(1)

# generate three independent samples
data1 = 5 * np.random.randn(100) + 50
data2 = 5 * np.random.randn(100) + 50
data3 = 5 * np.random.randn(100) + 50

# compare samples
stat, p = f_oneway(data1, data2, data3)
print('Statistics=%.3f, p=%.3f' % (stat, p))

# interpret
alpha = 0.05
if p > alpha:
    print('Same distributions (fail to reject H0)')
else:
    print('Different distributions (reject H0)')
```

</details>

<br><br><br>

***

<!-- ---------------------------------------------------------------------------------------------------------------------------- -->
# [stochastic processes]


<br><br><br>

***
