
## independent t-test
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

## paired t-test
```python
import numpy as np
from scipy.stats import ttest_rel

# seed the random number generator
np.random.seed(1)

# generate two independent samples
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