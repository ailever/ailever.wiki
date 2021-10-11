[statsmodels-api](https://www.statsmodels.org/devel/api.html)|
[statsmodels-userguide](https://www.statsmodels.org/stable/user-guide.html)|
[statsmodels-example](https://www.statsmodels.org/stable/examples/index.html)|
[Financial Econometrics1](http://statmath.wu.ac.at/~hauser/LVs/FinEtricsQF/FEtrics_Chp1.pdf)|
[Financial Econometrics2](http://statmath.wu.ac.at/~hauser/LVs/FinEtricsQF/FEtrics_Chp2.pdf)|
[Financial Econometrics3](http://statmath.wu.ac.at/~hauser/LVs/FinEtricsQF/FEtrics_Chp3.pdf)|
[Financial Econometrics4](http://statmath.wu.ac.at/~hauser/LVs/FinEtricsQF/FEtrics_Chp4.pdf)|
[Financial Econometrics5](http://statmath.wu.ac.at/~hauser/LVs/FinEtricsQF/FEtrics_Chp5.pdf)|
[arima1](https://people.duke.edu/~rnau/411arim.htm)|
[arima2](http://matthieustigler.github.io/Lectures/Lect2ARMA.pdf)|
[otexts(kr)](https://otexts.com/fppkr/)|
[otexts(en)](https://otexts.com/fpp3/)|
[blog](http://blog.naver.com/PostList.nhn?blogId=yonxman&from=postList&categoryNo=1)|
[VAR](http://w.databaser.net/moniwiki/pds/TimeSeries/%EB%B2%A1%ED%84%B0%EC%9E%90%EA%B8%B0%ED%9A%8C%EA%B7%80_VAR_%EB%AA%A8%ED%98%95%EC%9D%98_%EC%9D%B4%ED%95%B4PDF.pdf)|
[VECM](https://gist.github.com/yogabonito/b532e20b64587c19198f1aacb5ddfca2)|
[VECM application](http://www.kahps.org/data/_research/201612/15052240386714.pdf)|

<details><summary>Statistics</summary>

```python
```

</details>


<!-- ---------------------------------------------------------------------------------------------------------------------------- -->
# [correlation]

<details><summary>Pearson’s Correlation</summary>

```python
import numpy as np

# prepare data
data1 = np.random.randn(1000)
data2 = 3*(data1+1) + 10*np.random.randn(1000)

# calculate covariance matrix
covariance = np.cov(data1, data2)
corr = covariance[0,1]/(np.sqrt(covariance[0,0])*np.sqrt(covariance[1,1]))

# summarize
print('data1: mean=%.3f stdv=%.3f' % (np.mean(data1), np.std(data1)))
print('data2: mean=%.3f stdv=%.3f' % (np.mean(data2), np.std(data2)))
print('Pearsons correlation: %.3f' % corr)
```
```python
import numpy as np
from scipy import stats

# prepare data
data1 = np.random.randn(1000)
data2 = 3*(data1+1) + 10*np.random.randn(1000)

corr, p = stats.pearsonr(data1, data2)
print('Pearsons correlation: %.3f' % corr)

# interpret the significance
alpha = 0.05

# Null hypothesis : Pearsons correlation=0
if p > alpha:
    print('No correlation (fail to reject H0)')
else:
    print('Some correlation (reject H0)')

"""
> -1.0: Perfect negative relationship.
> -0.7: Strong negative relationship
> -0.5: Moderate negative relationship
> -0.3: Weak negative relationship
> 0.0: No relationship.
> 0.3: Weak positive relationship
> 0.5: Moderate positive relationship
> 0.7: Strong positive relationship
> 1.0: Perfect positive relationship
"""
```

</details>

<details><summary>Spearman’s Rank Correlation</summary>

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy import stats

# prepare data
x = np.linspace(0,10,100)
f = lambda x : 2*x + np.random.normal(0,5, size=100)

# calculate kendalltau's correlation
coef, p = stats.spearmanr(x, f(x))
print('Spearmans correlation coefficient: %.3f' % coef)

# interpret the significance
alpha = 0.05
if p > alpha:
    print('Samples are uncorrelated (fail to reject H0) p=%.3f' % p)
else:
    print('Samples are correlated (reject H0) p=%.3f' % p)

plt.scatter(x,f(x))
plt.grid(True)
plt.show()
```

</details>


<details><summary>Kendall’s Rank Correlation</summary>

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy import stats

# prepare data
x = np.linspace(0,10,100)
f = lambda x : 2*x + np.random.normal(0,5, size=100)

# calculate spearman's correlation
coef, p = stats.kendalltau(x, f(x))
print('Kendall’s correlation coefficient: %.3f' % coef)

# interpret the significance
alpha = 0.05
if p > alpha:
    print('Samples are uncorrelated (fail to reject H0) p=%.3f' % p)
else:
    print('Samples are correlated (reject H0) p=%.3f' % p)

plt.scatter(x,f(x))
plt.grid(True)
plt.show()
```

</details>

<details><summary>Auto-Correlation Function</summary>

```python
import numpy as np
import matplotlib.pyplot as plt
import statsmodels.tsa.api as smt

_, axes = plt.subplots(5,1, figsize=(12, 15))
ar_params = np.array([0.5, 0.25])
ma_params = np.array([-1, 0.6])
ar, ma = np.r_[1, -ar_params], np.r_[1, ma_params]
y = smt.ArmaProcess(ar, ma).generate_sample(300, burnin=50)

axes[0].plot(y, 'o-')
axes[0].grid(True)

axes[1].stem(smt.ArmaProcess(ar, ma).acf(lags=40))
axes[1].set_xlim(-1, 41)
axes[1].set_ylim(-1.1, 1.1)
axes[1].set_title("Theoretical autocorrelation function of an ARMA process")
axes[1].grid(True)

axes[2].stem(smt.ArmaProcess(ar, ma).pacf(lags=40))
axes[2].set_xlim(-1, 41)
axes[2].set_ylim(-1.1, 1.1)
axes[2].set_title("Theoretical partial autocorrelation function of an ARMA process")
axes[2].grid(True)

smt.graphics.plot_acf(y, lags=40, ax=axes[3])
axes[3].set_xlim(-1, 41)
axes[3].set_ylim(-1.1, 1.1)
axes[3].set_title("Experimental autocorrelation function of an ARMA process")
axes[3].grid(True)

smt.graphics.plot_pacf(y, lags=40, ax=axes[4])
axes[4].set_xlim(-1, 41)
axes[4].set_ylim(-1.1, 1.1)
axes[4].set_title("Experimental partial autocorrelation function of an ARMA process")
axes[4].grid(True)

plt.tight_layout()
plt.show()
```

</details>


<br><br><br>

***

<!-- ---------------------------------------------------------------------------------------------------------------------------- -->
# [time series]

<details><summary>RP-WN : Gaussian White Noise</summary>

```python
from scipy import stats
import matplotlib.pyplot as plt

sample = stats.norm.rvs(size=300)
plt.plot(sample)
plt.grid(True)
```

</details>

<details><summary>RP-WN : Bernoulli White Noise</summary>

```python
from scipy import stats
import matplotlib.pyplot as plt

sample = stats.bernoulli.rvs(0.5, size=300)*2 -1
plt.plot(sample)
plt.grid(True)
```

</details>

<details><summary>RP-GN : MA(Moving Average) - (5)</summary>

```python
import numpy as np
import matplotlib.pyplot as plt
import statsmodels.api as sm

_, axes = plt.subplots(5,1, figsize=(12, 15))
ar_params = np.array([])
ma_params = np.array([-1, 1.6, 0.9, -1.5, 0.7])
ar, ma = np.r_[1, -ar_params], np.r_[1, ma_params]
y = sm.tsa.ArmaProcess(ar, ma).generate_sample(500, burnin=50)

"""
white_noise = np.random.normal(size=500)
time_series = np.zeros_like(white_noise)
for t, noise in enumerate(white_noise):
    time_series[t] = noise - 1*white_noise[t-1] + 1.6*white_noise[t-2] + 0.9*white_noise[t-3] - 1.5*white_noise[t-4] + 0.7*white_noise[t-5]

y = time_series
"""

axes[0].plot(y, 'o-')
axes[0].grid(True)

axes[1].stem(sm.tsa.ArmaProcess(ar, ma).acf(lags=10))
axes[1].set_xlim(-1, 11)
axes[1].set_ylim(-1.1, 1.1)
axes[1].set_title("Theoretical autocorrelation function of an MA process")
axes[1].grid(True)

axes[2].stem(sm.tsa.ArmaProcess(ar, ma).pacf(lags=10))
axes[2].set_xlim(-1, 11)
axes[2].set_ylim(-1.1, 1.1)
axes[2].set_title("Theoretical partial autocorrelation function of an MA process")
axes[2].grid(True)

sm.graphics.tsa.plot_acf(y, lags=10, ax=axes[3])
axes[3].set_xlim(-1, 11)
axes[3].set_ylim(-1.1, 1.1)
axes[3].set_title("Experimental autocorrelation function of an MA process")
axes[3].grid(True)

sm.graphics.tsa.plot_pacf(y, lags=10, ax=axes[4])
axes[4].set_xlim(-1, 11)
axes[4].set_ylim(-1.1, 1.1)
axes[4].set_title("Experimental partial autocorrelation function of an MA process")
axes[4].grid(True)

plt.tight_layout()
plt.show()
```

</details>

<details><summary>RP-GN : AR(AutoRegressive) - (5)</summary>

```python
import numpy as np
import matplotlib.pyplot as plt
import statsmodels.api as sm

_, axes = plt.subplots(5,1, figsize=(12, 15))
ar_params = np.array([0.5, 0.25, -0.3, 0.1, -0.1])
ma_params = np.array([])
ar, ma = np.r_[1, -ar_params], np.r_[1, ma_params]
y = sm.tsa.ArmaProcess(ar, ma).generate_sample(500, burnin=50)

"""
white_noise = np.random.normal(size=500)
time_series = np.zeros_like(white_noise)
for t, noise in enumerate(white_noise):
    time_series[t] = 0.5*time_series[t-1] + 0.25*time_series[t-2] - 0.3*time_series[t-3] + 0.1*time_series[t-4] - 0.1*time_series[t-5] + noise

y = time_series
"""

axes[0].plot(y, 'o-')
axes[0].grid(True)

axes[1].stem(sm.tsa.ArmaProcess(ar, ma).acf(lags=10))
axes[1].set_xlim(-1, 11)
axes[1].set_ylim(-1.1, 1.1)
axes[1].set_title("Theoretical autocorrelation function of an AR process")
axes[1].grid(True)

axes[2].stem(sm.tsa.ArmaProcess(ar, ma).pacf(lags=10))
axes[2].set_xlim(-1, 11)
axes[2].set_ylim(-1.1, 1.1)
axes[2].set_title("Theoretical partial autocorrelation function of an AR process")
axes[2].grid(True)

sm.graphics.tsa.plot_acf(y, lags=10, ax=axes[3])
axes[3].set_xlim(-1, 11)
axes[3].set_ylim(-1.1, 1.1)
axes[3].set_title("Experimental autocorrelation function of an AR process")
axes[3].grid(True)

sm.graphics.tsa.plot_pacf(y, lags=10, ax=axes[4])
axes[4].set_xlim(-1, 11)
axes[4].set_ylim(-1.1, 1.1)
axes[4].set_title("Experimental partial autocorrelation function of an AR process")
axes[4].grid(True)

plt.tight_layout()
plt.show()
```

</details>


<details><summary>RP-GN : ARMA(AutoRegressive Moving Average) - (2,2)</summary>

```python
import numpy as np
import matplotlib.pyplot as plt
import statsmodels.api as sm

_, axes = plt.subplots(5,1, figsize=(12, 15))
ar_params = np.array([0.5, 0.25])
ma_params = np.array([-1, 0.6])
ar, ma = np.r_[1, -ar_params], np.r_[1, ma_params]
y = sm.tsa.ArmaProcess(ar, ma).generate_sample(500, burnin=50)

"""
white_noise = np.random.normal(size=500)
time_series = np.zeros_like(white_noise)
for t, noise in enumerate(white_noise):
    time_series[t] = 0.5*time_series[t-1] + 0.25*time_series[t-2] + noise - 1*white_noise[t-1] + 0.6*white_noise[t-2]

y = time_series
"""

axes[0].plot(y, 'o-')
axes[0].grid(True)

axes[1].stem(sm.tsa.ArmaProcess(ar, ma).acf(lags=10))
axes[1].set_xlim(-1, 11)
axes[1].set_ylim(-1.1, 1.1)
axes[1].set_title("Theoretical autocorrelation function of an ARMA process")
axes[1].grid(True)

axes[2].stem(sm.tsa.ArmaProcess(ar, ma).pacf(lags=10))
axes[2].set_xlim(-1, 11)
axes[2].set_ylim(-1.1, 1.1)
axes[2].set_title("Theoretical partial autocorrelation function of an ARMA process")
axes[2].grid(True)

sm.graphics.tsa.plot_acf(y, lags=10, ax=axes[3])
axes[3].set_xlim(-1, 11)
axes[3].set_ylim(-1.1, 1.1)
axes[3].set_title("Experimental autocorrelation function of an ARMA process")
axes[3].grid(True)

sm.graphics.tsa.plot_pacf(y, lags=10, ax=axes[4])
axes[4].set_xlim(-1, 11)
axes[4].set_ylim(-1.1, 1.1)
axes[4].set_title("Experimental partial autocorrelation function of an ARMA process")
axes[4].grid(True)

plt.tight_layout()
plt.show()
```

</details>


<details><summary>RP-GN : SARIMA(Seasonal ARIMA) - (0,0,0)(0,0,1,12)</summary>

```python
import numpy as np
import matplotlib.pyplot as plt
import statsmodels.api as sm

_, axes = plt.subplots(5,1, figsize=(12, 15))
ar_params = np.array([])
ma_params = np.array([0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0.95])
ar, ma = np.r_[1, -ar_params], np.r_[1, ma_params]
y = sm.tsa.ArmaProcess(ar, ma).generate_sample(500, burnin=50)

"""
white_noise = np.random.normal(size=500)
time_series = np.zeros_like(white_noise)
for t, noise in enumerate(white_noise):
    time_series[t] = noise + 0.95*white_noise[t-12]

y = time_series
"""

axes[0].plot(y, 'o-')
axes[0].grid(True)
axes[1].stem(sm.tsa.ArmaProcess(ar, ma).acf(lags=50))
axes[1].set_xlim(-1, 51)
axes[1].set_ylim(-1.1, 1.1)
axes[1].set_title("Theoretical autocorrelation function of an SARIMA process")
axes[1].grid(True)

axes[2].stem(sm.tsa.ArmaProcess(ar, ma).pacf(lags=50))
axes[2].set_xlim(-1, 51)
axes[2].set_ylim(-1.1, 1.1)
axes[2].set_title("Theoretical partial autocorrelation function of an SARIMA process")
axes[2].grid(True)

sm.graphics.tsa.plot_acf(y, lags=50, ax=axes[3])
axes[3].set_xlim(-1, 51)
axes[3].set_ylim(-1.1, 1.1)
axes[3].set_title("Experimental autocorrelation function of an SARIMA process")
axes[3].grid(True)

sm.graphics.tsa.plot_pacf(y, lags=50, ax=axes[4])
axes[4].set_xlim(-1, 51)
axes[4].set_ylim(-1.1, 1.1)
axes[4].set_title("Experimental partial autocorrelation function of an SARIMA process")
axes[4].grid(True)

plt.tight_layout()
plt.show()
```

</details>

<details><summary>RP-GN : SARIMA(Seasonal ARIMA) - (0,0,0)(1,0,0,12)</summary>

```python
import numpy as np
import matplotlib.pyplot as plt
import statsmodels.api as sm

_, axes = plt.subplots(5,1, figsize=(12, 15))
ar_params = np.array([0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0.95])
ma_params = np.array([])
ar, ma = np.r_[1, -ar_params], np.r_[1, ma_params]
y = sm.tsa.ArmaProcess(ar, ma).generate_sample(500, burnin=50)

"""
white_noise = np.random.normal(size=500)
time_series = np.zeros_like(white_noise)
for t, noise in enumerate(white_noise):
    time_series[t] = 0.95*time_series[t-12] + noise

y = time_series
"""

axes[0].plot(y, 'o-')
axes[0].grid(True)
axes[1].stem(sm.tsa.ArmaProcess(ar, ma).acf(lags=50))
axes[1].set_xlim(-1, 51)
axes[1].set_ylim(-1.1, 1.1)
axes[1].set_title("Theoretical autocorrelation function of an SARIMA process")
axes[1].grid(True)

axes[2].stem(sm.tsa.ArmaProcess(ar, ma).pacf(lags=50))
axes[2].set_xlim(-1, 51)
axes[2].set_ylim(-1.1, 1.1)
axes[2].set_title("Theoretical partial autocorrelation function of an SARIMA process")
axes[2].grid(True)

sm.graphics.tsa.plot_acf(y, lags=50, ax=axes[3])
axes[3].set_xlim(-1, 51)
axes[3].set_ylim(-1.1, 1.1)
axes[3].set_title("Experimental autocorrelation function of an SARIMA process")
axes[3].grid(True)

sm.graphics.tsa.plot_pacf(y, lags=50, ax=axes[4])
axes[4].set_xlim(-1, 51)
axes[4].set_ylim(-1.1, 1.1)
axes[4].set_title("Experimental partial autocorrelation function of an SARIMA process")
axes[4].grid(True)

plt.tight_layout()
plt.show()
```

</details>


<details><summary>RP-GN : SARIMA(Seasonal ARIMA) - (0,0,1)(0,0,1,12)</summary>

```python
import numpy as np
import matplotlib.pyplot as plt
import statsmodels.api as sm

_, axes = plt.subplots(5,1, figsize=(12, 15))
phi, Phi = 0, 0
theta, Theta = 0.5, 0.8
ar_params = np.array([])
ma_params = np.array([theta, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, Theta, theta*Theta])
ar, ma = np.r_[1, -ar_params], np.r_[1, ma_params]
y = sm.tsa.ArmaProcess(ar, ma).generate_sample(500, burnin=50)


axes[0].plot(y, 'o-')
axes[0].grid(True)
axes[1].stem(sm.tsa.ArmaProcess(ar, ma).acf(lags=50))
axes[1].set_xlim(-1, 51)
axes[1].set_ylim(-1.1, 1.1)
axes[1].set_title("Theoretical autocorrelation function of an SARIMA process")
axes[1].grid(True)

axes[2].stem(sm.tsa.ArmaProcess(ar, ma).pacf(lags=50))
axes[2].set_xlim(-1, 51)
axes[2].set_ylim(-1.1, 1.1)
axes[2].set_title("Theoretical partial autocorrelation function of an SARIMA process")
axes[2].grid(True)

sm.graphics.tsa.plot_acf(y, lags=50, ax=axes[3])
axes[3].set_xlim(-1, 51)
axes[3].set_ylim(-1.1, 1.1)
axes[3].set_title("Experimental autocorrelation function of an SARIMA process")
axes[3].grid(True)

sm.graphics.tsa.plot_pacf(y, lags=50, ax=axes[4])
axes[4].set_xlim(-1, 51)
axes[4].set_ylim(-1.1, 1.1)
axes[4].set_title("Experimental partial autocorrelation function of an SARIMA process")
axes[4].grid(True)

plt.tight_layout()
plt.show()
```

</details>

<details><summary>RP-GN : SARIMA(Seasonal ARIMA) - (0,0,1)(1,0,0,12)</summary>

```python
import numpy as np
import matplotlib.pyplot as plt
import statsmodels.api as sm

_, axes = plt.subplots(5,1, figsize=(12, 15))
phi, Phi = 0, 0.75
theta, Theta = 0.5, 0
ar_params = np.array([0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, Phi])
ma_params = np.array([theta])
ar, ma = np.r_[1, -ar_params], np.r_[1, ma_params]
y = sm.tsa.ArmaProcess(ar, ma).generate_sample(500, burnin=50)


axes[0].plot(y, 'o-')
axes[0].grid(True)
axes[1].stem(sm.tsa.ArmaProcess(ar, ma).acf(lags=50))
axes[1].set_xlim(-1, 51)
axes[1].set_ylim(-1.1, 1.1)
axes[1].set_title("Theoretical autocorrelation function of an SARIMA process")
axes[1].grid(True)

axes[2].stem(sm.tsa.ArmaProcess(ar, ma).pacf(lags=50))
axes[2].set_xlim(-1, 51)
axes[2].set_ylim(-1.1, 1.1)
axes[2].set_title("Theoretical partial autocorrelation function of an SARIMA process")
axes[2].grid(True)

sm.graphics.tsa.plot_acf(y, lags=50, ax=axes[3])
axes[3].set_xlim(-1, 51)
axes[3].set_ylim(-1.1, 1.1)
axes[3].set_title("Experimental autocorrelation function of an SARIMA process")
axes[3].grid(True)

sm.graphics.tsa.plot_pacf(y, lags=50, ax=axes[4])
axes[4].set_xlim(-1, 51)
axes[4].set_ylim(-1.1, 1.1)
axes[4].set_title("Experimental partial autocorrelation function of an SARIMA process")
axes[4].grid(True)

plt.tight_layout()
plt.show()
```

</details>


<details><summary>RP-BN(Stochastic Trend) : ARIMA(AutoRegressive Integrated Moving Average) - (2,1,2)</summary>

[ARIMA](https://en.wikipedia.org/wiki/Autoregressive_integrated_moving_average)

```python
import numpy as np
import matplotlib.pyplot as plt
import statsmodels.api as sm

_, axes = plt.subplots(5,1, figsize=(12, 15))
ar_params = np.array([0.5, 0.25])
ma_params = np.array([-1, 0.6])
ar, ma = np.r_[1, -ar_params], np.r_[1, ma_params]
y = sm.tsa.ArmaProcess(ar, ma).generate_sample(500, burnin=50).cumsum()

"""
white_noise = np.random.normal(size=500)
time_series = np.zeros_like(white_noise)
for t, noise in enumerate(white_noise):
    time_series[t] = 0.5*time_series[t-1] + 0.25*time_series[t-2] + noise - 1*white_noise[t-1] + 0.6*white_noise[t-2]

y = np.cumsum(time_series)
"""

axes[0].plot(y, 'o-')
axes[0].grid(True)

axes[1].stem(sm.tsa.ArmaProcess(ar, ma).acf(lags=10))
axes[1].set_xlim(-1, 11)
axes[1].set_ylim(-1.1, 1.1)
axes[1].set_title("Theoretical autocorrelation function of an ARIMA process")
axes[1].grid(True)

axes[2].stem(sm.tsa.ArmaProcess(ar, ma).pacf(lags=10))
axes[2].set_xlim(-1, 11)
axes[2].set_ylim(-1.1, 1.1)
axes[2].set_title("Theoretical partial autocorrelation function of an ARIMA process")
axes[2].grid(True)

sm.graphics.tsa.plot_acf(np.diff(y), lags=10, ax=axes[3])
axes[3].set_xlim(-1, 11)
axes[3].set_ylim(-1.1, 1.1)
axes[3].set_title("Experimental autocorrelation function of an ARIMA process")
axes[3].grid(True)

sm.graphics.tsa.plot_pacf(np.diff(y), lags=10, ax=axes[4])
axes[4].set_xlim(-1, 11)
axes[4].set_ylim(-1.1, 1.1)
axes[4].set_title("Experimental partial autocorrelation function of an ARIMA process")
axes[4].grid(True)

plt.tight_layout()
plt.show()
```

</details>


<details><summary>RP-BN(Stochastic Seasonality) : SARIMA(Seasonal ARIMA) - (0,0,0)(0,1,1,12)</summary>

```python
import numpy as np
import matplotlib.pyplot as plt
import statsmodels.api as sm

_, axes = plt.subplots(5,1, figsize=(12, 15))
ar_params = np.array([0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0.99])
ma_params = np.array([0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0.95])
ar, ma = np.r_[1, -ar_params], np.r_[1, ma_params]
y = sm.tsa.ArmaProcess(ar, ma).generate_sample(500, burnin=50)

"""
white_noise = np.random.normal(size=500)
time_series = np.zeros_like(white_noise)
for t, noise in enumerate(white_noise):
    time_series[t] = time_series[t-12] + noise + 0.95*white_noise[t-12]

y = time_series
"""

axes[0].plot(y, 'o-')
axes[0].grid(True)
axes[1].stem(sm.tsa.ArmaProcess(ar, ma).acf(lags=50))
axes[1].set_xlim(-1, 51)
axes[1].set_ylim(-1.1, 1.1)
axes[1].set_title("Theoretical autocorrelation function of an SARIMA process")
axes[1].grid(True)

axes[2].stem(sm.tsa.ArmaProcess(ar, ma).pacf(lags=50))
axes[2].set_xlim(-1, 51)
axes[2].set_ylim(-1.1, 1.1)
axes[2].set_title("Theoretical partial autocorrelation function of an SARIMA process")
axes[2].grid(True)

sm.graphics.tsa.plot_acf(y, lags=50, ax=axes[3])
axes[3].set_xlim(-1, 51)
axes[3].set_ylim(-1.1, 1.1)
axes[3].set_title("Experimental autocorrelation function of an SARIMA process")
axes[3].grid(True)

sm.graphics.tsa.plot_pacf(y, lags=50, ax=axes[4])
axes[4].set_xlim(-1, 51)
axes[4].set_ylim(-1.1, 1.1)
axes[4].set_title("Experimental partial autocorrelation function of an SARIMA process")
axes[4].grid(True)

plt.tight_layout()
plt.show()
```

</details>

<details><summary>RP-BN(Stochastic Seasonality) : SARIMA(Seasonal ARIMA) - (0,0,0)(1,1,0,12)</summary>

```python
import numpy as np
import matplotlib.pyplot as plt
import statsmodels.api as sm

_, axes = plt.subplots(5,1, figsize=(12, 15))
ar_params = np.array([0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0.9, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, -0.1])
ma_params = np.array([])
ar, ma = np.r_[1, -ar_params], np.r_[1, ma_params]
y = sm.tsa.ArmaProcess(ar, ma).generate_sample(500, burnin=50)

"""
white_noise = np.random.normal(size=500)
time_series = np.zeros_like(white_noise)
for t, noise in enumerate(white_noise):
    time_series[t] = (1+0.1)*time_series[t-12] - 0.1*time_series[t-24] + noise

y = time_series
"""

axes[0].plot(y, 'o-')
axes[0].grid(True)
axes[1].stem(sm.tsa.ArmaProcess(ar, ma).acf(lags=50))
axes[1].set_xlim(-1, 51)
axes[1].set_ylim(-1.1, 1.1)
axes[1].set_title("Theoretical autocorrelation function of an SARIMA process")
axes[1].grid(True)

axes[2].stem(sm.tsa.ArmaProcess(ar, ma).pacf(lags=50))
axes[2].set_xlim(-1, 51)
axes[2].set_ylim(-1.1, 1.1)
axes[2].set_title("Theoretical partial autocorrelation function of an SARIMA process")
axes[2].grid(True)

sm.graphics.tsa.plot_acf(y, lags=50, ax=axes[3])
axes[3].set_xlim(-1, 51)
axes[3].set_ylim(-1.1, 1.1)
axes[3].set_title("Experimental autocorrelation function of an SARIMA process")
axes[3].grid(True)

sm.graphics.tsa.plot_pacf(y, lags=50, ax=axes[4])
axes[4].set_xlim(-1, 51)
axes[4].set_ylim(-1.1, 1.1)
axes[4].set_title("Experimental partial autocorrelation function of an SARIMA process")
axes[4].grid(True)

plt.tight_layout()
plt.show()
```

</details>

<details><summary>RP: VAR(Vector AutoRegression)</summary>

```python
import numpy as np
import matplotlib.pyplot as plt
import statsmodels
import statsmodels.api as sm

# https://en.wikipedia.org/wiki/General_matrix_notation_of_a_VAR(p)
# Y_t = c + A1*Y_t-1 + A2*Y_t-2 + e
c = np.array([5,
              3]) # intercept
A1 = np.array([[ 0.2,0.3],
               [-0.6,1.1]])
A2 = np.array([[0.1,0.1],                
               [0.1,0.1]])
A = np.array([A1,A2])
var_e = np.array([[1, 0.8],
                  [0.8, 2]]) # sigma_u

# VARProcess
fit = statsmodels.tsa.vector_ar.var_model.VARProcess(A, c, var_e)
fit.plotsim(steps=100) # simulation
fit.plot_acorr()       # auto-correlation
plt.show()

samples = statsmodels.tsa.vector_ar.util.varsim(fit.coefs, fit.intercept, fit.sigma_u, steps=100)
samples
```

</details>




<details><summary>FSC(Black Noise) : ARIMA(AutoRegressive Integrated Moving Average)</summary>

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import statsmodels.tsa.api as smt

white_noise = np.random.normal(size=500)
time_series = np.zeros_like(white_noise)
for t, noise in enumerate(white_noise):
    time_series[t] = 0.5*time_series[t-1] + 0.25*time_series[t-2] + noise - 1*white_noise[t-1] + 0.6*white_noise[t-2]

time_series = pd.Series(time_series.cumsum())
train = time_series[:70]
test = time_series[70:]

p, d, q = 2, 1, 2
model = smt.ARIMA(train, order=(p,d,q)).fit(trend='c')

_, axes = plt.subplots(1,1, figsize=(12,5))
model.plot_predict(start=d, end=100-1, ax=axes)
values = model.forecast(30)[0]
low_bound = model.forecast(30)[2][:,0]
high_bound = model.forecast(30)[2][:,1]
train.plot(label='train', ax=axes)
test.plot(label='test', ax=axes)
axes.plot(time_series, c='black', lw=0.5, ls='--', label='train+test')
axes.plot(range(70,100), values, label='model.forecast')
axes.plot(range(70,100), low_bound, c='red', ls='--', lw=1)
axes.plot(range(70,100), high_bound, c='red', ls='--', lw=1)
axes.grid(True)
axes.legend()
plt.show()
```

</details>

<details><summary>FSC(Black Noise) : SARIMA(Seasonal ARIMA)</summary>

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import statsmodels.api as sm
import statsmodels.tsa.api as smt

phi, Phi = 0, 0
theta, Theta = 0.5, 0.8
ar_params = np.array([])
ma_params = np.array([theta, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, Theta, theta*Theta])
ar, ma = np.r_[1, -ar_params], np.r_[1, ma_params]
y = sm.tsa.ArmaProcess(ar, ma).generate_sample(500, burnin=50)

time_series = pd.Series(y)
train = time_series[:400]
test = time_series[400:]

p, d, q = 0, 0, 1
P, D, Q = 0, 0, 1
model = smt.SARIMAX(train, order=(p,d,q), seasonal_order=(P,D,Q,12)).fit(trend='c')
prediction_train = model.predict()
prediction_test = model.get_forecast(len(test)).predicted_mean
prediction_test_bound = model.get_forecast(len(test)).conf_int()

_, axes = plt.subplots(1,1, figsize=(12,5))
axes.plot(test.index, prediction_test, c='r', label='predict')
axes.fill_between(pd.DataFrame(prediction_test_bound, index=test.index).index,
                  pd.DataFrame(prediction_test_bound, index=test.index).iloc[:,0],
                  pd.DataFrame(prediction_test_bound, index=test.index).iloc[:,1], color='k', alpha=0.15)

train.plot(label='train', ax=axes)
test.plot(label='test', ax=axes)
axes.grid(True)
axes.legend()
plt.show()
```

</details>


<details><summary>SARIMA(Seasonal ARIMA) Equation</summary>

```python
import sympy

def SARIMAEquation(trendparams:tuple=(0,0,0), seasonalparams:tuple=(0,0,0,1), trendAR=None, trendMA=None, seasonAR=None, seasonMA=None):
    p, d, q = trendparams
    P, D, Q, m = seasonalparams

    assert type(p) is int, 'Input parameter "p" is not an integer type.'
    assert type(d) is int, 'Input parameter "d" is not an integer type.'
    assert type(q) is int, 'Input parameter "q" is not an integer type.'
    assert type(P) is int, 'Input parameter "P" is not an integer type.'
    assert type(D) is int, 'Input parameter "D" is not an integer type.'
    assert type(Q) is int, 'Input parameter "Q" is not an integer type.'
    assert type(m) is int, 'Input parameter "m" is not an integer type.'

    if trendAR : assert len(trendAR) == p, f'The len(trendAR) must be {p}. Reset the parameters.'
    else : trendAR = [0.01]*p
    if trendMA : assert len(trendMA) == q, f'The len(trendMA) must be {q}. Reset the parameters.'
    else : trendMA = [0.01]*q
    if seasonAR : assert len(seasonAR) == P, f'The len(seasonAR) must be {P}. Reset the parameters.'
    else : seasonAR = [0.01]*P
    if seasonMA : assert len(seasonMA) == Q, f'The len(seasonMA) must be {Q}. Reset the parameters.'
    else : seasonMA = [0.01]*Q


    Y_order = p + P*m + d + D*m
    e_order = q + Q*m

    # define Y, e
    Y, e = sympy.symbols('Y_t, e_t')
    I, J = sympy.symbols('i, j')
    Y_ = {}; e_ = {}
    Y_['t'] = Y; Y__ = [ [Y_['t']] ]
    e_['t'] = e; e__ = [ [e_['t']] ]
    for i in range(1, Y_order+1):
        Y_[f't-{i}'] = sympy.symbols(f'Y_t-{i}')
        Y__.append( [Y_[f't-{i}']*(I**i)] )    # Y__ = [ [Y_['t']], [Y_['t-1']], ..., [Y_['t-(p+P*m+q+Q*m)']] ]
    for i in range(1, e_order+1):   
        e_[f't-{i}'] = sympy.symbols(f'e_t-{i}')
        e__.append( [e_[f't-{i}']*(J**i)] )    # e__ = [ [e_['t']], [e_['t-1']], ..., [e_['t-(q+Q*m)']] ]

    # define L
    L = sympy.symbols('L')
    S_Lag = L**m
    T_Lag = L
    S_Lag_Diff = (1-L**m)**D
    T_Lag_Diff = (1-L)**d

    # define coefficients : phis(T), Phis(S), thetas(T), Thetas(S)
    T_phi = {}; T_phis = []; L_byT_phi = []
    S_phi = {}; S_phis = []; L_byS_phi = []
    T_theta = {}; T_thetas = []; L_byT_theta = []
    S_theta = {}; S_thetas = []; L_byS_theta = []

    for p_ in range(0, p+1):
        T_phi[p_] = sympy.symbols(f'phi_{p_}')
        T_phis.append(-T_phi[p_])       # T_phis      = [T_phi[0], T_phi[1], ..., T_phi[p]]
        L_byT_phi.append([T_Lag**p_])   # L_byT_phi   = [[L**0], [L**1], ..., [L**p]]
    for P_ in range(0, P+1):
        S_phi[P_] = sympy.symbols(f'Phi_{P_}')
        S_phis.append(-S_phi[P_])       # S_phis      = [S_phi[0], S_phi[1], ..., S_phi[P]]
        L_byS_phi.append([S_Lag**P_])   # L_byS_phi   = [[(L**m)**0], [(L**m)**1], ..., [(L**m)**P]]
    for q_ in range(0, q+1):
        T_theta[q_] = sympy.symbols(f'theta_{q_}')
        T_thetas.append(T_theta[q_])    # T_thetas    = [T_theta[0], T_theta[1], ..., T_theta[q]]
        L_byT_theta.append([T_Lag**q_]) # L_byT_theta = [[L**0], [L**1], ..., [L**q]]
    for Q_ in range(0, Q+1):
        S_theta[Q_] = sympy.symbols(f'Theta_{Q_}')
        S_thetas.append(S_theta[Q_])    # S_thetas    = [T_theta[0], T_theta[1], ..., T_theta[Q]]
        L_byS_theta.append([S_Lag**Q_]) # L_byS_theta = [[(L**m)**0], [(L**m)**1], ..., [(L**m)**Q]]

    T_phi_Lag = sympy.Matrix([T_phis]) * sympy.Matrix(L_byT_phi)
    S_phi_Lag = sympy.Matrix([S_phis]) * sympy.Matrix(L_byS_phi)
    T_theta_Lag = sympy.Matrix([T_thetas]) * sympy.Matrix(L_byT_theta)
    S_theta_Lag = sympy.Matrix([S_thetas]) * sympy.Matrix(L_byS_theta)

    Y_operator = (T_phi_Lag * S_phi_Lag * T_Lag_Diff * S_Lag_Diff).subs(T_phi[0], -1).subs(S_phi[0], -1)[0]
    e_operator = (T_theta_Lag * S_theta_Lag).subs(T_theta[0], 1).subs(S_theta[0], 1)[0]

    Y_operation = sympy.collect(Y_operator.expand(), L)
    e_operation = sympy.collect(e_operator.expand(), L)

    Y_coeff = sympy.Poly(Y_operation, L).all_coeffs()[::-1]
    e_coeff = sympy.Poly(e_operation, L).all_coeffs()[::-1]

    Y_term = sympy.Matrix([Y_coeff]) * sympy.Matrix(Y__) # left-side
    e_term = sympy.Matrix([e_coeff]) * sympy.Matrix(e__) # right-side
    
    Time_Series = {}
    Time_Series['Y_t(i,j)'] = sympy.Poly(Y - Y_term[0] + e_term[0], (I,J))
    Time_Series['Y_t'] = Time_Series['Y_t(i,j)'].subs(I, 1).subs(J, 1)
    for i in range(1, int(p+P*m+d+D*m)+1):
        Time_Series['Y_t'] = sympy.collect(Time_Series['Y_t'], Y_[f't-{i}']).simplify()
    for i in range(1, int(q+Q*m)+1):
        Time_Series['Y_t'] = sympy.collect(Time_Series['Y_t'], e_[f't-{i}']).simplify()
    sympy.pprint(Time_Series['Y_t'])

    Time_Series['Analytic_Coeff_of_Y'] = Time_Series['Y_t(i,j)'].subs(J, 0).all_coeffs()[::-1]
    Time_Series['Analytic_Coeff_of_e'] = Time_Series['Y_t(i,j)'].subs(I, 0).all_coeffs()[::-1]

    Time_Series['Numeric_Coeff_of_Y'] = Time_Series['Y_t(i,j)'].subs(J, 0) - e_['t']
    Time_Series['Numeric_Coeff_of_e'] = Time_Series['Y_t(i,j)'].subs(I, 0)
    for i, (phi, Np) in enumerate(zip(list(T_phi.values())[1:], trendAR)):
        Time_Series['Numeric_Coeff_of_Y'] = Time_Series['Numeric_Coeff_of_Y'].subs(phi, Np)
    for i, (Phi, NP) in enumerate(zip(list(S_phi.values())[1:], seasonAR)):
        Time_Series['Numeric_Coeff_of_Y'] = Time_Series['Numeric_Coeff_of_Y'].subs(Phi, NP)
    for i, (theta, Nt) in enumerate(zip(list(T_theta.values())[1:], trendMA)):
        Time_Series['Numeric_Coeff_of_e'] = Time_Series['Numeric_Coeff_of_e'].subs(theta, Nt)
    for i, (Theta, NT) in enumerate(zip(list(S_theta.values())[1:], seasonMA)):
        Time_Series['Numeric_Coeff_of_e'] = Time_Series['Numeric_Coeff_of_e'].subs(Theta, NT)
    Time_Series['Numeric_Coeff_of_Y'] = sympy.Poly(Time_Series['Numeric_Coeff_of_Y'], I).all_coeffs()[::-1]
    Time_Series['Numeric_Coeff_of_e'] = sympy.Poly(Time_Series['Numeric_Coeff_of_e'], J).all_coeffs()[::-1]

    final_coeffs = [[], []]
    print('\n* [Y params]')
    print(f'- TAR({trendparams[0]}) phi : {trendAR}')
    print(f'- TMA({trendparams[2]}) theta : {trendMA}')
    for i, (A_coeff_Y, N_coeff_Y) in enumerate(zip(Time_Series['Analytic_Coeff_of_Y'], Time_Series['Numeric_Coeff_of_Y'])):
        if i == 0:
            pass
        elif i != 0:                
            A_coeff_Y = A_coeff_Y.subs(Y_[f"t-{i}"], 1)
            N_coeff_Y = N_coeff_Y.subs(Y_[f"t-{i}"], 1)
            print(f't-{i} : {A_coeff_Y} > {round(N_coeff_Y, 5)}')
            final_coeffs[0].append(N_coeff_Y)

    print('\n* [e params]')
    print(f'- SAR({seasonalparams[0]}) Phi : {seasonAR}')
    print(f'- SMA({seasonalparams[2]}) Theta : {seasonMA}')
    for i, (A_coeff_e, N_coeff_e) in enumerate(zip(Time_Series['Analytic_Coeff_of_e'], Time_Series['Numeric_Coeff_of_e'])):
        if i == 0:
            A_coeff_e = A_coeff_e.subs(e_[f"t"], 1)
            N_coeff_e = N_coeff_e.subs(e_[f"t"], 1)
            print(f't-{i} : {A_coeff_e} > {1}')

        elif i != 0:                
            A_coeff_e = A_coeff_e.subs(e_[f"t-{i}"], 1)
            N_coeff_e = N_coeff_e.subs(e_[f"t-{i}"], 1)
            print(f't-{i} : {A_coeff_e} > {round(N_coeff_e, 5)}')
            final_coeffs[1].append(N_coeff_e)

    #Time_Series['Y_t']
    return final_coeffs

trendAR=[]; trendMA=[]
seasonAR=[]; seasonMA=[]
SARIMAEquation((1,1,2), (2,0,1,4), trendAR=trendAR, trendMA=trendMA, seasonAR=seasonAR, seasonMA=seasonMA)
```

</details>



<details><summary>Detrending : with Differencing</summary>

```python
import numpy as np
import matplotlib.pyplot as plt
import statsmodels.tsa.api as smt

white_noise = np.random.normal(0,1, size=300)
time_series = np.zeros_like(white_noise)
for t, noise in enumerate(white_noise):
    deterministic_trend = 0*(0.03*t)**2 + 1*(0.03*t)**1 + 10*(0.03*t)**0
    deterministic_season = 0*np.cos(2*(2*np.pi)*t/(30)) + 0*np.cos(1*(2*np.pi)*t/(30)) + 1*np.cos(0*(2*np.pi)*t/(30))

    schtochastic_trend = 1*time_series[t-1] + 0*white_noise[t-1]
    schtochastic_season = 0*time_series[t-30] + 0*white_noise[t-30]

    deterministic_term = 1*deterministic_trend + 1*deterministic_season
    schtochastic_term = 1*schtochastic_trend + 1*schtochastic_season
    time_series[t] = 1*deterministic_term + 1*schtochastic_term + noise 

# [d=0] random process
y = time_series
_, axes = plt.subplots(9,1, figsize=(12, 25))
axes[0].plot(y, 'o-')
axes[0].set_title("[d+=0] Random Process")
axes[0].grid(True)

smt.graphics.plot_acf(y, lags=40, ax=axes[1])
axes[1].set_xlim(-1, 41)
axes[1].set_ylim(-1.1, 1.1)
axes[1].set_title("[d+=0] : Experimental partial autocorrelation function of an random process")
axes[1].grid(True)

smt.graphics.plot_pacf(y, lags=40, ax=axes[2])
axes[2].set_xlim(-1, 41)
axes[2].set_ylim(-1.1, 1.1)
axes[2].set_title("[d+=0] : Experimental partial autocorrelation function of an random process")
axes[2].grid(True)

# [d=1] random process
#y = np.diff(time_series)
y = list()
for i in range(1, len(time_series)):
    value = time_series[i] - time_series[i - 1]
    y.append(value)
axes[3].plot(y, 'o-')
axes[3].set_title("[d+=1] Random Process : Differencing")
axes[3].grid(True)

smt.graphics.plot_acf(y, lags=40, ax=axes[4])
axes[4].set_xlim(-1, 41)
axes[4].set_ylim(-1.1, 1.1)
axes[4].set_title("[d+=1] : Experimental partial autocorrelation function of an random process")
axes[4].grid(True)

smt.graphics.plot_pacf(y, lags=40, ax=axes[5])
axes[5].set_xlim(-1, 41)
axes[5].set_ylim(-1.1, 1.1)
axes[5].set_title("[d+=1] Experimental partial autocorrelation function of an random process")
axes[5].grid(True)

# [d=2] random process
#y = np.diff(time_series, n=2)
y = list()
for i in range(2, len(time_series)):
    value = time_series[i] - 2*time_series[i - 1] + time_series[i-2]
    y.append(value)
axes[6].plot(y, 'o-')
axes[6].set_title("[d+=2] Random Process : Differencing")
axes[6].grid(True)

smt.graphics.plot_acf(y, lags=40, ax=axes[7])
axes[7].set_xlim(-1, 41)
axes[7].set_ylim(-1.1, 1.1)
axes[7].set_title("[d+=2] : Experimental partial autocorrelation function of an random process")
axes[7].grid(True)

smt.graphics.plot_pacf(y, lags=40, ax=axes[8])
axes[8].set_xlim(-1, 41)
axes[8].set_ylim(-1.1, 1.1)
axes[8].set_title("[d+=2] Experimental partial autocorrelation function of an random process")
axes[8].grid(True)

plt.tight_layout()
plt.show()
```

</details>

<details><summary>Detrending : with Modeling</summary>

```python
import numpy as np
import matplotlib.pyplot as plt
import statsmodels.api as sm
import statsmodels.tsa.api as smt

white_noise = np.random.normal(0,1, size=300)
time_series = np.zeros_like(white_noise)
for t, noise in enumerate(white_noise):
    deterministic_trend = 0*(0.03*t)**2 + 1*(0.03*t)**1 + 10*(0.03*t)**0
    deterministic_season = 0*np.cos(2*(2*np.pi)*t/(30)) + 0*np.cos(1*(2*np.pi)*t/(30)) + 1*np.cos(0*(2*np.pi)*t/(30))

    schtochastic_trend = 1*time_series[t-1] + 0*white_noise[t-1]
    schtochastic_season = 0*time_series[t-30] + 0*white_noise[t-30]

    deterministic_term = 1*deterministic_trend + 1*deterministic_season
    schtochastic_term = 1*schtochastic_trend + 1*schtochastic_season
    time_series[t] = 1*deterministic_term + 1*schtochastic_term + noise 

# [d=0] random process
y = time_series
_, axes = plt.subplots(9,1, figsize=(12, 25))
axes[0].plot(y, 'o-')
axes[0].set_title("[d+=0] Random Process")
axes[0].grid(True)

smt.graphics.plot_acf(y, lags=40, ax=axes[1])
axes[1].set_xlim(-1, 41)
axes[1].set_ylim(-1.1, 1.1)
axes[1].set_title("[d+=0] : Experimental partial autocorrelation function of an random process")
axes[1].grid(True)

smt.graphics.plot_pacf(y, lags=40, ax=axes[2])
axes[2].set_xlim(-1, 41)
axes[2].set_ylim(-1.1, 1.1)
axes[2].set_title("[d+=0] : Experimental partial autocorrelation function of an random process")
axes[2].grid(True)

# [d=1] random process
X = np.arange(len(time_series))
X_ = sm.add_constant(X, has_constant='add')
Y = time_series
model = sm.OLS(Y,X_)
trend = model.fit()       
y = Y - trend.predict(X_) 
#axes[3].plot(X, Y, 'o-', c='gray')
#axes[3].plot(X, trend.predict(X_), c='black')   # trend #axes[3].plot(X, trend.params[1]*X + trend.params[0])
axes[3].plot(X, y, 'o-')                    # time series (y) removed trend
axes[3].set_title("[d+=1] Random Process : Differencing")
axes[3].grid(True)

smt.graphics.plot_acf(y, lags=40, ax=axes[4])
axes[4].set_xlim(-1, 41)
axes[4].set_ylim(-1.1, 1.1)
axes[4].set_title("[d+=1] : Experimental partial autocorrelation function of an random process")
axes[4].grid(True)

smt.graphics.plot_pacf(y, lags=40, ax=axes[5])
axes[5].set_xlim(-1, 41)
axes[5].set_ylim(-1.1, 1.1)
axes[5].set_title("[d+=1] Experimental partial autocorrelation function of an random process")
axes[5].grid(True)

# [d=2] random process
def polynomial(x, coef):
    degree = len(coef) - 1
    value = 0
    for i in range(degree+1):
        value += coef[i]*x**(degree-i)
    return value
X = np.arange(len(y))
Y = y
degree = 2
coef = np.polyfit(X, Y, degree); print(f'Coefficients: {coef}')
y = Y - polynomial(X, coef)
axes[6].plot(y, 'o-')
axes[6].set_title("[d+=2] Random Process : Differencing")
axes[6].grid(True)

smt.graphics.plot_acf(y, lags=40, ax=axes[7])
axes[7].set_xlim(-1, 41)
axes[7].set_ylim(-1.1, 1.1)
axes[7].set_title("[d+=2] : Experimental partial autocorrelation function of an random process")
axes[7].grid(True)

smt.graphics.plot_pacf(y, lags=40, ax=axes[8])
axes[8].set_xlim(-1, 41)
axes[8].set_ylim(-1.1, 1.1)
axes[8].set_title("[d+=2] Experimental partial autocorrelation function of an random process")
axes[8].grid(True)

plt.tight_layout()
plt.show()
```

</details>

<details><summary>Deseasonalizing : with Differencing</summary>

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import statsmodels.tsa.api as smt

white_noise = np.random.normal(0,1, size=300)
time_series = np.zeros_like(white_noise)
for t, noise in enumerate(white_noise):
    deterministic_trend = 0*(0.03*t)**2 + 0*(0.03*t)**1 + 0*(0.03*t)**0
    deterministic_season = -10*np.cos(2*(2*np.pi)*t/(30)) + 10*np.cos(1*(2*np.pi)*t/(30)) + 1*np.cos(0*(2*np.pi)*t/(30))

    schtochastic_trend = 0*time_series[t-1] + 0*white_noise[t-1]
    schtochastic_season = 1*time_series[t-30] + 0*white_noise[t-30]

    deterministic_term = 1*deterministic_trend + 1*deterministic_season
    schtochastic_term = 1*schtochastic_trend + 1*schtochastic_season
    time_series[t] = 1*deterministic_term + 1*schtochastic_term + noise 

# [d=0] random process
y = time_series
_, axes = plt.subplots(9,1, figsize=(12, 25))
axes[0].plot(y, 'o-')
axes[0].set_title("[d+=0] Random Process")
axes[0].grid(True)

smt.graphics.plot_acf(y, lags=40, ax=axes[1])
axes[1].set_xlim(-1, 41)
axes[1].set_ylim(-1.1, 1.1)
axes[1].set_title("[d+=0] : Experimental partial autocorrelation function of an random process")
axes[1].grid(True)

smt.graphics.plot_pacf(y, lags=40, ax=axes[2])
axes[2].set_xlim(-1, 41)
axes[2].set_ylim(-1.1, 1.1)
axes[2].set_title("[d+=0] : Experimental partial autocorrelation function of an random process")
axes[2].grid(True)

# [d=1] random process
#y = pd.Series(time_series).diff(periods=30).dropna()
y = list()
season = 30
for i in range(season, len(time_series)):
    value = time_series[i] - time_series[i - season]
    y.append(value)
axes[3].plot(y, 'o-')
axes[3].set_title("[d+=1] Random Process : Differencing")
axes[3].grid(True)

smt.graphics.plot_acf(y, lags=40, ax=axes[4])
axes[4].set_xlim(-1, 41)
axes[4].set_ylim(-1.1, 1.1)
axes[4].set_title("[d+=1] : Experimental partial autocorrelation function of an random process")
axes[4].grid(True)

smt.graphics.plot_pacf(y, lags=40, ax=axes[5])
axes[5].set_xlim(-1, 41)
axes[5].set_ylim(-1.1, 1.1)
axes[5].set_title("[d+=1] Experimental partial autocorrelation function of an random process")
axes[5].grid(True)

# [d=2] random process
#y = pd.Series(time_series).diff(periods=30).dropna()
#y = pd.Series(y).diff(periods=30).dropna()
y = list()
season = 30
for i in range(2*season, len(time_series)):
    value = time_series[i] - 2*time_series[i - 1*season] + time_series[i - 2*season]
    y.append(value)
axes[6].plot(y, 'o-')
axes[6].set_title("[d+=2] Random Process : Differencing")
axes[6].grid(True)

smt.graphics.plot_acf(y, lags=40, ax=axes[7])
axes[7].set_xlim(-1, 41)
axes[7].set_ylim(-1.1, 1.1)
axes[7].set_title("[d+=2] : Experimental partial autocorrelation function of an random process")
axes[7].grid(True)

smt.graphics.plot_pacf(y, lags=40, ax=axes[8])
axes[8].set_xlim(-1, 41)
axes[8].set_ylim(-1.1, 1.1)
axes[8].set_title("[d+=2] Experimental partial autocorrelation function of an random process")
axes[8].grid(True)

plt.tight_layout()
plt.show()
```

</details>

<details><summary>Deseasonalizing : with Modeling</summary>

```python
import numpy as np
from symfit import parameters, variables, sin, cos, Fit
import matplotlib.pyplot as plt
import statsmodels.api as sm
import statsmodels.tsa.api as smt

white_noise = np.random.normal(0,1, size=300)
time_series = np.zeros_like(white_noise)
for t, noise in enumerate(white_noise):
    deterministic_trend = 0*(0.03*t)**2 + 0*(0.03*t)**1 + 0*(0.03*t)**0
    deterministic_season = -10*np.cos(2*(2*np.pi)*t/(30)) + 10*np.cos(1*(2*np.pi)*t/(30)) + 1*np.cos(0*(2*np.pi)*t/(30))

    schtochastic_trend = 0*time_series[t-1] + 0*white_noise[t-1]
    schtochastic_season = 0*time_series[t-30] + 0*white_noise[t-30]

    deterministic_term = 1*deterministic_trend + 1*deterministic_season
    schtochastic_term = 1*schtochastic_trend + 1*schtochastic_season
    time_series[t] = 1*deterministic_term + 1*schtochastic_term + noise 

# [d=0] random process
y = time_series
_, axes = plt.subplots(9,1, figsize=(12, 25))
axes[0].plot(y, 'o-')
axes[0].set_title("[d+=0] Random Process")
axes[0].grid(True)

smt.graphics.plot_acf(y, lags=40, ax=axes[1])
axes[1].set_xlim(-1, 41)
axes[1].set_ylim(-1.1, 1.1)
axes[1].set_title("[d+=0] : Experimental partial autocorrelation function of an random process")
axes[1].grid(True)

smt.graphics.plot_pacf(y, lags=40, ax=axes[2])
axes[2].set_xlim(-1, 41)
axes[2].set_ylim(-1.1, 1.1)
axes[2].set_title("[d+=0] : Experimental partial autocorrelation function of an random process")
axes[2].grid(True)

# [d=1] random process
def fourier_series(x, f, n=0):
    # Make the parameter objects for all the terms
    a0, *A = parameters(','.join([f'a{i}' for i in range(0, n + 1)]))
    B = parameters(','.join([f'b{i}' for i in range(1, n + 1)]))
    # Construct the series
    series = a0 + sum(ai*cos(i*f*x) + bi*sin(i*f*x)
                     for i, (ai, bi) in enumerate(zip(A, B), start=1))
    return series

x_, y_ = variables('x, y')
w_, = parameters('w')
model_dict = {y_: fourier_series(x_, f=w_, n=5)}; print(model_dict)

X = np.arange(len(y)); Y = time_series
fit = Fit(model_dict, x=X, y=Y); # Define a Fit object for this model and data
fit_result = fit.execute(); print(fit_result)
y = Y - fit.model(x=X, **fit_result.params).y

axes[3].plot(X, fit.model(x=X, **fit_result.params).y, 'o-', c='r', alpha=0.5, label='fit value')
axes[3].plot(X, Y, 'o-', c='gray', label='previous')
axes[3].plot(X, y, 'o-', label='current')                    # time series (y) removed season
axes[3].set_title("[d+=1] Random Process : Differencing")
axes[3].legend()
axes[3].grid(True)

smt.graphics.plot_acf(y, lags=40, ax=axes[4])
axes[4].set_xlim(-1, 41)
axes[4].set_ylim(-1.1, 1.1)
axes[4].set_title("[d+=1] : Experimental partial autocorrelation function of an random process")
axes[4].grid(True)

smt.graphics.plot_pacf(y, lags=40, ax=axes[5])
axes[5].set_xlim(-1, 41)
axes[5].set_ylim(-1.1, 1.1)
axes[5].set_title("[d+=1] Experimental partial autocorrelation function of an random process")
axes[5].grid(True)

# [d=2] random process
def polynomial(x, coef):
    degree = len(coef) - 1
    value = 0
    for i in range(degree+1):
        value += coef[i]*x**(degree-i)
    return value
season = 15; degree = 2
X = np.arange(len(y))
X_ = X%season
Y = y
coef = np.polyfit(X_, Y, degree); print(f'Coefficients: {coef}')
y = Y - polynomial(X_, coef)
axes[6].plot(X, polynomial(X_, coef), 'o-', c='red', label='fit value')
axes[6].plot(X, Y, 'o-', c='gray', label='previous')
axes[6].plot(X, y, 'o-', label='current')
axes[6].set_title("[d+=2] Random Process : Differencing")
axes[6].legend()
axes[6].grid(True)

smt.graphics.plot_acf(y, lags=40, ax=axes[7])
axes[7].set_xlim(-1, 41)
axes[7].set_ylim(-1.1, 1.1)
axes[7].set_title("[d+=2] : Experimental partial autocorrelation function of an random process")
axes[7].grid(True)

smt.graphics.plot_pacf(y, lags=40, ax=axes[8])
axes[8].set_xlim(-1, 41)
axes[8].set_ylim(-1.1, 1.1)
axes[8].set_title("[d+=2] Experimental partial autocorrelation function of an random process")
axes[8].grid(True)

plt.tight_layout()
plt.show()
```

</details>

<details><summary>IRP(Impulse Response Precursor) through VAR</summary>

```python
import numpy as np
import matplotlib.pyplot as plt
import statsmodels
import statsmodels.api as sm

# https://en.wikipedia.org/wiki/General_matrix_notation_of_a_VAR(p)
# Y_t = c + A1*Y_t-1 + A2*Y_t-2 + e
c = np.array([5,
              3]) # intercept
A1 = np.array([[ 0.2,0.3],
               [-0.6,1.1]])
A2 = np.array([[0.1,0.1],                
               [0.1,0.1]])
A = np.array([A1,A2])
var_e = np.array([[1, 0.8],
                  [0.8, 2]]) # sigma_u

# VARProcess
fit = statsmodels.tsa.vector_ar.var_model.VARProcess(A, c, var_e)
samples = statsmodels.tsa.vector_ar.util.varsim(fit.coefs, fit.intercept, fit.sigma_u, steps=100)
fit = sm.tsa.VAR(samples).fit()
fit.irf(10).plot()

# Residual Analysis
fit.plot_acorr()
plt.tight_layout()
plt.show()
```

</details>

<details><summary>Granger Causality</summary>

```python
import numpy as np
import matplotlib.pyplot as plt
import statsmodels
import statsmodels.api as sm

# https://en.wikipedia.org/wiki/General_matrix_notation_of_a_VAR(p)
# Vector Form : Y_t = c + A1*Y_t-1 + A2*Y_t-2 + e
c = np.array([5,
              3]) # intercept
A1 = np.array([[ 0.2,  0],
               [-1.1,1.1]])
A = np.array([A1])
var_e = np.array([[  1, 0.8],
                  [0.8,   2]]) # sigma_u

# VARProcess
fit = statsmodels.tsa.vector_ar.var_model.VARProcess(A, c, var_e)
samples = statsmodels.tsa.vector_ar.util.varsim(fit.coefs, fit.intercept, fit.sigma_u, steps=100)
samples1 = np.c_[samples[:,0], samples[:,1]]
samples2 = np.c_[samples[:,1], samples[:,0]]

# Granger Causality Test
print('\n[Y2 -> Y1]')
sm.tsa.stattools.grangercausalitytests(samples1, maxlag=3, verbose=True)
print('\n[Y1 -> Y2]')
sm.tsa.stattools.grangercausalitytests(samples2, maxlag=3, verbose=True)
```

</details>


<details><summary>Cointegration</summary>

```python
import numpy as np
import statsmodels.api as sm

Y1 = np.random.normal(size=500).cumsum()    # deterministic/schtochastic
Y2 = 0.3 * Y1 + np.random.normal(size=500)  # schtochastic/deterministic
Y = 0.3 * Y1 - Y2

statistic, pvalue, _ = sm.tsa.coint(Y1, Y2)
if pvalue < 0.05:
    print(f'p-value : {pvalue}')
    print(' > Two time series have cointegration relation.')
else:
    print(f'p-value : {pvalue}')
    print(" > Two time series don't have cointegration relation.")
```

</details>


<details><summary>FDC : TS( N,N) - Simple Exponential Smoothing</summary>

```python
import statsmodels.api as sm
import statsmodels.tsa.api as smt
import matplotlib.pyplot as plt

# dataset
target = sm.datasets.sunspots.load_pandas().data['SUNACTIVITY']
target.plot(marker='o', color='black', legend=True, figsize=(12,5))

# TS(N,N) : Simple Exponential Smoothing
model = smt.SimpleExpSmoothing(target).fit(smoothing_level=0.9, optimized=False)
model.fittedvalues.plot(style='--',  color='blue', label=r'$\alpha=%s$'%model.model.params['smoothing_level'])
forecast = model.forecast(24).rename(r'$\alpha=%s$'%model.model.params['smoothing_level'])
forecast.plot(marker='o', color='blue')

plt.legend()
plt.show()

# [smt.SimpleExpSmoothing]
# initialization_method :(str) None, ‘estimated’, ‘heuristic’, ‘legacy-heuristic’, ‘known’
# initial_level:(float)
```

</details>


<details><summary>FDC : TS( A,N) - Holt Linear Method</summary>

```python
import statsmodels.api as sm
import statsmodels.tsa.api as smt
import matplotlib.pyplot as plt

# dataset
target = sm.datasets.sunspots.load_pandas().data['SUNACTIVITY'] + 10
target.plot(marker='o', color='black', legend=True, figsize=(12,5)) 

# Holt TS(A,N)
model = smt.Holt(target).fit()
model.fittedvalues.plot(style='--',  color='blue', label=r'$\alpha=%s$'%model.model.params['smoothing_level'])
forecast = model.forecast(24).rename(r'$\alpha=%s$'%model.model.params['smoothing_level'])
forecast.plot(marker='o', color='blue')

plt.legend()
plt.show()

# [smt.Holt]
# exponential :(bool)
# damped_trend :(bool)
# initialization_method :(str) None, ‘estimated’, ‘heuristic’, ‘legacy-heuristic’, ‘known’
# initial_level :(float)
# initial_trend :(float)
```

</details>


<details><summary>FDC : TS(Ad,N) - Additive Damped Trend Method</summary>

```python
import statsmodels.api as sm
import statsmodels.tsa.api as smt
import matplotlib.pyplot as plt

# dataset
target = sm.datasets.sunspots.load_pandas().data['SUNACTIVITY'] + 10
target.plot(marker='o', color='black', legend=True, figsize=(12,5)) 

# Holt TS(Ad,N)
model = smt.Holt(target, exponential=True, damped_trend=True).fit()
model.fittedvalues.plot(style='--',  color='blue', label=r'$\alpha=%s$'%model.model.params['smoothing_level'])
forecast = model.forecast(24).rename(r'$\alpha=%s$'%model.model.params['smoothing_level'])
forecast.plot(marker='o', color='blue')

plt.legend()
plt.show()

# [smt.Holt]
# exponential :(bool)
# damped_trend :(bool)
# initialization_method :(str) None, ‘estimated’, ‘heuristic’, ‘legacy-heuristic’, ‘known’
# initial_level :(float)
# initial_trend :(float)
```

</details>



<details><summary>FDC : TS( A,A) - Additive Holt-Winters' Method</summary>

```python
import statsmodels.api as sm
import statsmodels.tsa.api as smt
import matplotlib.pyplot as plt

# dataset
target = sm.datasets.sunspots.load_pandas().data['SUNACTIVITY'] + 10
target.plot(marker='o', color='black', legend=True, figsize=(12,5)) 

# Holt-Winter's TS(A,A)
model = smt.ExponentialSmoothing(target, seasonal_periods=24, trend='add', seasonal='add', damped_trend=False).fit(use_boxcox=True)
model.fittedvalues.plot(style='--',  color='blue', label=r'$\alpha=%s$'%model.model.params['smoothing_level'])
forecast = model.forecast(24).rename(r'$\alpha=%s$'%model.model.params['smoothing_level'])
forecast.plot(marker='o', color='blue')

plt.legend()
plt.show()

# [smt.ExponentialSmoothing]
# trend :(str) “add”, “mul”, “additive”, “multiplicative”, None
# damped_trend :(bool) 
# seasonal :(str) “add”, “mul”, “additive”, “multiplicative”, None
# initialization_method :(str) None, ‘estimated’, ‘heuristic’, ‘legacy-heuristic’, ‘known’
# initial_level :(float)
# initial_trend :(float)
# initial_seasonal :(array_like)
# use_boxcox : {True, False, ‘log’, float}
# bounds :(dict)[str, tuple[float, float]]
# dates :(array_like) of datetime
# freq :(str) ‘B’, ‘D’, ‘W’, ‘M’, ‘A’, or ‘Q’
# missing :(str)  ‘none’, ‘drop’, and ‘raise’
```

</details>

<details><summary>FDC : TS( A,M) - Multiplicative Holt-Winters' Method</summary>

```python
import statsmodels.api as sm
import statsmodels.tsa.api as smt
import matplotlib.pyplot as plt

# dataset
target = sm.datasets.sunspots.load_pandas().data['SUNACTIVITY'] + 10
target.plot(marker='o', color='black', legend=True, figsize=(12,5)) 

# Holt-Winter's TS(A,M)
model = smt.ExponentialSmoothing(target, seasonal_periods=24, trend='add', seasonal='mul', damped_trend=False).fit(use_boxcox=True)
model.fittedvalues.plot(style='--',  color='blue', label=r'$\alpha=%s$'%model.model.params['smoothing_level'])
forecast = model.forecast(24).rename(r'$\alpha=%s$'%model.model.params['smoothing_level'])
forecast.plot(marker='o', color='blue')

plt.legend()
plt.show()

# [smt.ExponentialSmoothing]
# trend :(str) “add”, “mul”, “additive”, “multiplicative”, None
# damped_trend :(bool) 
# seasonal :(str) “add”, “mul”, “additive”, “multiplicative”, None
# initialization_method :(str) None, ‘estimated’, ‘heuristic’, ‘legacy-heuristic’, ‘known’
# initial_level :(float)
# initial_trend :(float)
# initial_seasonal :(array_like)
# use_boxcox : {True, False, ‘log’, float}
# bounds :(dict)[str, tuple[float, float]]
# dates :(array_like) of datetime
# freq :(str) ‘B’, ‘D’, ‘W’, ‘M’, ‘A’, or ‘Q’
# missing :(str)  ‘none’, ‘drop’, and ‘raise’
```

</details>

<details><summary>FDC : TS(Ad,M) - Holt-Winters Damped Method</summary>

```python
import statsmodels.api as sm
import statsmodels.tsa.api as smt
import matplotlib.pyplot as plt

# dataset
target = sm.datasets.sunspots.load_pandas().data['SUNACTIVITY'] + 10
target.plot(marker='o', color='black', legend=True, figsize=(12,5)) 

# Holt-Winter's TS(Ad,M)
model = smt.ExponentialSmoothing(target, seasonal_periods=24, trend='add', seasonal='mul', damped_trend=True).fit(use_boxcox=True)
model.fittedvalues.plot(style='--',  color='blue', label=r'$\alpha=%s$'%model.model.params['smoothing_level'])
forecast = model.forecast(24).rename(r'$\alpha=%s$'%model.model.params['smoothing_level'])
forecast.plot(marker='o', color='blue')

plt.legend()
plt.show()

# [smt.ExponentialSmoothing]
# trend :(str) “add”, “mul”, “additive”, “multiplicative”, None
# damped_trend :(bool) 
# seasonal :(str) “add”, “mul”, “additive”, “multiplicative”, None
# initialization_method :(str) None, ‘estimated’, ‘heuristic’, ‘legacy-heuristic’, ‘known’
# initial_level : (float)
# initial_trend : (float)
# initial_seasonal : (array_like)
# use_boxcox : {True, False, ‘log’, float}
# bounds : (dict)[str, tuple[float, float]]
# dates : (array_like) of datetime
# freq : (str) ‘B’, ‘D’, ‘W’, ‘M’, ‘A’, or ‘Q’
# missing : (str)  ‘none’, ‘drop’, and ‘raise’
```

</details>

<details><summary>FDC : ETS(A,N,N) - Simple Exponential Smoothing with Additive Errors</summary>

```python
import statsmodels.api as sm
import statsmodels.tsa.api as smt
import matplotlib.pyplot as plt

# dataset
target = sm.datasets.sunspots.load_pandas().data['SUNACTIVITY'] + 10
target.plot(marker='o', color='black', legend=True, figsize=(12,5)) 

# ETS(A,N,N)
model = smt.ETSModel(target, seasonal_periods=24, error='add', trend=None, seasonal=None, damped_trend=False).fit(use_boxcox=True)
model.fittedvalues.plot(style='--',  color='blue', label=r'$ETS$')
forecast = model.forecast(24).rename(r'$ETS$')
forecast.plot(marker='o', color='blue')

plt.legend()
plt.show()

# [smt.ETSModel]
# error :(str) “add”-default or “mul”.
# trend :(str) “add”, “mul”, or None-default
# damped_trend :(bool) True, False-Default 
# seasonal :(str) “add”, “mul”, or None-default
# seasonal_periods :(int)
# initialization_method :(str) None, ‘estimated’-default, ‘heuristic’, ‘known’
# initial_level : (float)
# initial_trend : (float)
# initial_seasonal : (array_like)
# use_boxcox : {True, False, ‘log’, float}
# bounds : (dict)[str, tuple[float, float]]
# - “smoothing_level”
# - “smoothing_trend”
# - “smoothing_seasonal”
# - “damping_trend”
# - “initial_level”
# - “initial_trend”
# - “initial_seasonal.0”, …, “initial_seasonal.<m-1>”
# dates : (array_like) of datetime
# freq : (str) ‘B’, ‘D’, ‘W’, ‘M’, ‘A’, or ‘Q’
# missing : (str)  ‘none’, ‘drop’, and ‘raise’
```

</details>

<details><summary>FDC : ETS(M,N,N) - Simple Exponential Smoothing with Multiplicative Errors</summary>

```python
import statsmodels.api as sm
import statsmodels.tsa.api as smt
import matplotlib.pyplot as plt

# dataset
target = sm.datasets.sunspots.load_pandas().data['SUNACTIVITY'] + 10
target.plot(marker='o', color='black', legend=True, figsize=(12,5)) 

# ETS(M,N,N)
model = smt.ETSModel(target, seasonal_periods=24, error='mul', trend=None, seasonal=None, damped_trend=False).fit(use_boxcox=True)
model.fittedvalues.plot(style='--',  color='blue', label=r'$ETS$')
forecast = model.forecast(24).rename(r'$ETS$')
forecast.plot(marker='o', color='blue')

plt.legend()
plt.show()

# [smt.ETSModel]
# error :(str) “add”-default or “mul”.
# trend :(str) “add”, “mul”, or None-default
# damped_trend :(bool) True, False-Default 
# seasonal :(str) “add”, “mul”, or None-default
# seasonal_periods :(int)
# initialization_method :(str) None, ‘estimated’-default, ‘heuristic’, ‘known’
# initial_level : (float)
# initial_trend : (float)
# initial_seasonal : (array_like)
# use_boxcox : {True, False, ‘log’, float}
# bounds : (dict)[str, tuple[float, float]]
# - “smoothing_level”
# - “smoothing_trend”
# - “smoothing_seasonal”
# - “damping_trend”
# - “initial_level”
# - “initial_trend”
# - “initial_seasonal.0”, …, “initial_seasonal.<m-1>”
# dates : (array_like) of datetime
# freq : (str) ‘B’, ‘D’, ‘W’, ‘M’, ‘A’, or ‘Q’
# missing : (str)  ‘none’, ‘drop’, and ‘raise’
```

</details>

<details><summary>FDC : ETS(A,A,N) - Holt’s Linear Method with Additive Errors</summary>

```python
import statsmodels.api as sm
import statsmodels.tsa.api as smt
import matplotlib.pyplot as plt

# dataset
target = sm.datasets.sunspots.load_pandas().data['SUNACTIVITY'] + 10
target.plot(marker='o', color='black', legend=True, figsize=(12,5)) 

# ETS(A,A,N)
model = smt.ETSModel(target, seasonal_periods=24, error='add', trend='add', seasonal=None, damped_trend=False).fit(use_boxcox=True)
model.fittedvalues.plot(style='--',  color='blue', label=r'$ETS$')
forecast = model.forecast(24).rename(r'$ETS$')
forecast.plot(marker='o', color='blue')

plt.legend()
plt.show()

# [smt.ETSModel]
# error :(str) “add”-default or “mul”.
# trend :(str) “add”, “mul”, or None-default
# damped_trend :(bool) True, False-Default 
# seasonal :(str) “add”, “mul”, or None-default
# seasonal_periods :(int)
# initialization_method :(str) None, ‘estimated’-default, ‘heuristic’, ‘known’
# initial_level : (float)
# initial_trend : (float)
# initial_seasonal : (array_like)
# use_boxcox : {True, False, ‘log’, float}
# bounds : (dict)[str, tuple[float, float]]
# - “smoothing_level”
# - “smoothing_trend”
# - “smoothing_seasonal”
# - “damping_trend”
# - “initial_level”
# - “initial_trend”
# - “initial_seasonal.0”, …, “initial_seasonal.<m-1>”
# dates : (array_like) of datetime
# freq : (str) ‘B’, ‘D’, ‘W’, ‘M’, ‘A’, or ‘Q’
# missing : (str)  ‘none’, ‘drop’, and ‘raise’
```

</details>

<details><summary>FDC : ETS(M,A,N) - Holt’s Linear Method with Multiplicative Errors</summary>

```python
import statsmodels.api as sm
import statsmodels.tsa.api as smt
import matplotlib.pyplot as plt

# dataset
target = sm.datasets.sunspots.load_pandas().data['SUNACTIVITY'] + 10
target.plot(marker='o', color='black', legend=True, figsize=(12,5)) 

# ETS(M,A,N)
model = smt.ETSModel(target, seasonal_periods=24, error='mul', trend='add', seasonal=None, damped_trend=False).fit(use_boxcox=True)
model.fittedvalues.plot(style='--',  color='blue', label=r'$ETS$')
forecast = model.forecast(24).rename(r'$ETS$')
forecast.plot(marker='o', color='blue')

plt.legend()
plt.show()

# [smt.ETSModel]
# error :(str) “add”-default or “mul”.
# trend :(str) “add”, “mul”, or None-default
# damped_trend :(bool) True, False-Default 
# seasonal :(str) “add”, “mul”, or None-default
# seasonal_periods :(int)
# initialization_method :(str) None, ‘estimated’-default, ‘heuristic’, ‘known’
# initial_level : (float)
# initial_trend : (float)
# initial_seasonal : (array_like)
# use_boxcox : {True, False, ‘log’, float}
# bounds : (dict)[str, tuple[float, float]]
# - “smoothing_level”
# - “smoothing_trend”
# - “smoothing_seasonal”
# - “damping_trend”
# - “initial_level”
# - “initial_trend”
# - “initial_seasonal.0”, …, “initial_seasonal.<m-1>”
# dates : (array_like) of datetime
# freq : (str) ‘B’, ‘D’, ‘W’, ‘M’, ‘A’, or ‘Q’
# missing : (str)  ‘none’, ‘drop’, and ‘raise’
```

</details>



<br><br><br>




***

<!-- ---------------------------------------------------------------------------------------------------------------------------- -->
# [regression]


<details><summary>Analytic solution : statsmodels</summary>

```python
import numpy as np
import matplotlib.pyplot as plt
import statsmodels.api as sm

white_noise = np.random.normal(size=100)
time_series = np.zeros_like(white_noise)
for t, noise in enumerate(white_noise):
    time_series[t] = time_series[t-1] + noise

Y = time_series
X = np.arange(len(Y))
X_ = sm.add_constant(X, has_constant='add')
model = sm.OLS(Y,X_).fit()
plt.plot(time_series)
plt.plot(model.predict(X_))
plt.plot(model.params[1]*X+ model.params[0], ls='--')
```

</details>


<details><summary>Analytic solution : numpy</summary>

```python
import numpy as np
from numpy import linalg
import matplotlib.pyplot as plt

data = np.array([[0.05, 0.12],
                 [0.18, 0.22],
                 [0.31, 0.35],
                 [0.42, 0.38],
                 [0.5, 0.49]])

x, y = data[:,0], data[:,1]
bias = np.ones_like(x)
X = np.c_[bias, x]

b = linalg.inv(X.T@X) @ X.T @ y
yhat = X@b

plt.scatter(x, y)
plt.plot(x, yhat, color='red')
plt.show()
```

</details>


<details><summary>Analytic Solution via QR Decomposition</summary>

```python
import numpy as np
from numpy import linalg
import matplotlib.pyplot as plt

data = np.array([[0.05, 0.12],
                 [0.18, 0.22],
                 [0.31, 0.35],
                 [0.42, 0.38],
                 [0.5, 0.49]])

X, y = data[:,0], data[:,1]
X = X.reshape((len(X), 1))

Q, R = linalg.qr(X)
b = linalg.inv(R) @ Q.T @ y
yhat = X@b

plt.scatter(X, y)
plt.plot(X, yhat, color='red')
plt.show()
```

</details>


<details><summary>Analytic Solution via truncated SVD</summary>

```python
import numpy as np
from numpy import linalg
import matplotlib.pyplot as plt

data = np.array([[0.05, 0.12],
                 [0.18, 0.22],
                 [0.31, 0.35],
                 [0.42, 0.38],
                 [0.5, 0.49]])

X, y = data[:,0], data[:,1]
X = X.reshape((len(X), 1))

b = linalg.pinv(X) @ y
yhat = X@b

plt.scatter(X, y)
plt.plot(X, yhat, color='red')
plt.show()
```
```python
import numpy as np
from numpy import linalg
import matplotlib.pyplot as plt

data = np.array([[0.05, 0.12],
                 [0.18, 0.22],
                 [0.31, 0.35],
                 [0.42, 0.38],
                 [0.5, 0.49]])

X, y = data[:,0], data[:,1]
X = X.reshape((len(X), 1))

b, residuals, rank, s = linalg.lstsq(X, y)
yhat = X@b

plt.scatter(X, y)
plt.plot(X, yhat, color='red')
plt.show()
```

</details>


<br><br><br>

***

<!-- ---------------------------------------------------------------------------------------------------------------------------- -->
# [hypothesis test]

<details><summary>Cohen's measure</summary>

> <a href="https://en.wikipedia.org/wiki/Effect_size" target="_blank">Cohen's d</a><br>
>> 0.01 : very small <br>
>> 0.20 : Small  <br>
>> 0.50 : Medium <br>
>> 0.80 : Large	  <br>
>> 1.20 : Very large <br>
>> 2.0	: Huge <br>


```python
import numpy as np

def cohen_d(data1, data2):
    u1, u2 = np.mean(data1), np.mean(data2)

    n1, n2 = len(data1), len(data2)
    s1, s2 = np.var(data1, ddof=1), np.var(data2, ddof=1)
    s = np.sqrt(((n1 - 1) * s1 + (n2 - 1) * s2) / (n1 + n2 - 2))  # the pooled standard deviation

    return (u1 - u2) / s

data1 = 11 + 10 * np.random.randn(10000)
data2 = 10 + 10 * np.random.randn(10000)

# calculate cohen's d
d = cohen_d(data1, data2)
print('Cohens d : %.3f' % d)
```

</details>


<details><summary>Binomial-test</summary>

```python
from scipy import stats
import numpy as np

N, mu_0 = 100, 0.5
x = stats.bernoulli(mu_0).rvs(N)
n = np.count_nonzero(x)
stats.binom_test(n, N)
```

</details>


<details><summary>Independent t-test</summary>

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy import stats

data1 = 5 * np.random.normal(size=100) + 50
data2 = 5 * np.random.normal(size=100) + 51

stat, p = stats.ttest_ind(data1, data2)
print('Statistics=%.3f, p=%.3f' % (stat, p))

alpha = 0.05
if p > alpha:
    print('Same distributions (fail to reject H0)')
else:
    print('Different distributions (reject H0)')

_, axes = plt.subplots(2,1)
axes[0].hist(data1, bins=30)
axes[1].hist(data2, bins=30)
axes[0].grid(True)
axes[1].grid(True)
plt.show()
```

</details>







<details><summary>Paired t-test</summary>

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy import stats

data1 = 5 * np.random.normal(size=100) + 50
data2 = data1 + np.random.normal(1, 1, size=100)

stat, p = stats.ttest_rel(data1, data2)
print('Statistics=%.3f, p=%.3f' % (stat, p))

alpha = 0.05
if p > alpha:
    print('Same distributions (fail to reject H0)')
else:
    print('Different distributions (reject H0)')

_, axes = plt.subplots(2,1)
axes[0].hist(data1, bins=30)
axes[1].hist(data2, bins=30)
axes[0].grid(True)
axes[1].grid(True)
plt.show()
```

</details>

<details><summary>ANOVA : one-way</summary>

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy import stats

# generate three independent samples
data1 = 5 * np.random.normal(size=100) + 50
data2 = 5 * np.random.normal(size=100) + 50
data3 = 5 * np.random.normal(size=100) + 52

# compare samples
stat, p = stats.f_oneway(data1, data2, data3)
print('Statistics=%.3f, p=%.3f' % (stat, p))

# interpret
alpha = 0.05
if p > alpha:
    print('Same distributions (fail to reject H0)')
else:
    print('Different distributions (reject H0)')

_, axes = plt.subplots(3,1)
axes[0].hist(data1, bins=30)
axes[1].hist(data2, bins=30)
axes[2].hist(data3, bins=30)
axes[0].grid(True)
axes[1].grid(True)
axes[2].grid(True)
plt.show()
```

</details>


<details><summary>Mann-Whitney U Test</summary>

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy import stats

data1 = 50 + (np.random.rand(100) * 10)
data2 = 51 + (np.random.rand(100) * 10)

# compare samples
stat, p = stats.mannwhitneyu(data1, data2)
print('Statistics=%.3f, p=%.3f' % (stat, p))

# interpret
alpha = 0.05
if p > alpha:
    print('Same distribution (fail to reject H0)')
else:
    print('Different distribution (reject H0)')

_, axes = plt.subplots(2,1)
axes[0].hist(data1, bins=30)
axes[1].hist(data2, bins=30)
axes[0].grid(True)
axes[1].grid(True)
plt.show()
```

</details>


<details><summary>Wilcoxon Signed-Rank Test</summary>

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy import stats

data1 = 50 + (np.random.rand(100) * 10)
data2 = 51 + (np.random.rand(100) * 10)

# compare samples
stat, p = stats.wilcoxon(data1, data2)
print('Statistics=%.3f, p=%.3f' % (stat, p))

# interpret
alpha = 0.05
if p > alpha:
    print('Same distribution (fail to reject H0)')
else:
    print('Different distribution (reject H0)')

_, axes = plt.subplots(2,1)
axes[0].hist(data1, bins=30)
axes[1].hist(data2, bins=30)
axes[0].grid(True)
axes[1].grid(True)
plt.show()
```

</details>

<details><summary>Kruskal-Wallis H Test</summary>

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy import stats

data1 = 50 + (np.random.rand(100) * 10)
data2 = 51 + (np.random.rand(100) * 10)
data3 = 52 + (np.random.rand(100) * 10)

# compare samples
stat, p = stats.kruskal(data1, data2, data3)
print('Statistics=%.3f, p=%.3f' % (stat, p))

# interpret
alpha = 0.05
if p > alpha:
    print('Same distribution (fail to reject H0)')
else:
    print('Different distribution (reject H0)')

_, axes = plt.subplots(3,1)
axes[0].hist(data1, bins=30)
axes[1].hist(data2, bins=30)
axes[2].hist(data3, bins=30)
axes[0].grid(True)
axes[1].grid(True)
axes[2].grid(True)
plt.show()
```

</details>

<details><summary>Friedman Test</summary>

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy import stats

data1 = 50 + (np.random.rand(100) * 10)
data2 = data1 + np.random.normal(size=100)
data3 = data2 + np.random.normal(size=100)

# compare samples
stat, p = stats.friedmanchisquare(data1, data2, data3)
print('Statistics=%.3f, p=%.3f' % (stat, p))

# interpret
alpha = 0.05
if p > alpha:
    print('Same distribution (fail to reject H0)')
else:
    print('Different distribution (reject H0)')

_, axes = plt.subplots(3,1)
axes[0].hist(data1, bins=30)
axes[1].hist(data2, bins=30)
axes[2].hist(data3, bins=30)
axes[0].grid(True)
axes[1].grid(True)
axes[2].grid(True)
plt.show()
```

</details>

<br><br><br>

***






<!-- ---------------------------------------------------------------------------------------------------------------------------- -->
# [theory]


<details><summary>Chi-Square test</summary>

```python
from scipy.stats import chisquare

chisquare([1,2,3,4,5,6,7,8,9,9,9,9,9,9,9,9,100,100], axis=None)
```

</details>


<details><summary>Z test</summary>

```python
import math
import numpy as np
from numpy.random import randn
from statsmodels.stats.weightstats import ztest
  
# Generate a random array of 50 numbers having mean 110 and sd 15
# similar to the IQ scores data we assume above
mean_iq = 110
sd_iq = 15/math.sqrt(50)
alpha =0.05
null_mean =100
data = sd_iq*randn(50)+mean_iq
# print mean and sd
print('mean=%.2f stdv=%.2f' % (np.mean(data), np.std(data)))
  
# now we perform the test. In this function, we passed data, in the value parameter
# we passed mean value in the null hypothesis, in alternative hypothesis we check whether the
# mean is larger
  
ztest_Score, p_value= ztest(data,value = null_mean, alternative='larger')
# the function outputs a p_value and z-score corresponding to that value, we compare the 
# p-value with alpha, if it is greater than alpha then we do not null hypothesis 
# else we reject it.
  
if(p_value <  alpha):
  print("Reject Null Hypothesis")
else:
  print("Fail to Reject NUll Hypothesis")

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


<details><summary>Anderson–Darling test</summary>

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy import stats
import statsmodels.api as sm

# generate univariate observations
data = 50 + 5 * np.random.randn(100)

# normality test : the anderson-darling test
result = stats.anderson(data)
print('Statistic: %.3f' % result.statistic)

for i in range(len(result.critical_values)):
    sl, cv = result.significance_level[i], result.critical_values[i]
    if result.statistic < result.critical_values[i]:
        print('%.3f: %.3f, data looks normal (fail to reject H0)' % (sl, cv))
    else:
        print('%.3f: %.3f, data does not look normal (reject H0)' % (sl, cv))

_, axes = plt.subplots(2,1)
axes[0].hist(data, bins=30)
sm.graphics.qqplot(data, ax=axes[1])
axes[0].grid(True)
axes[1].grid(True)
plt.show()
```

</details>


<details><summary>D'Agostino's K-squared test</summary>

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy import stats
import statsmodels.api as sm

data = 5 * np.random.normal(size=100) + 50

# normality test
stat, p = stats.normaltest(data)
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

<br><br><br>

***



<!-- ---------------------------------------------------------------------------------------------------------------------------- -->
# [estimation theory]

<details><summary>Tolerance Interval : Confidence + Coverage(proportion)</summary>

<a href="https://www.itl.nist.gov/div898/handbook/prc/section2/prc263.htm" target="_blank">Tolerance Interval1</a>,
<a href="https://ncss-wpengine.netdna-ssl.com/wp-content/themes/ncss/pdf/Procedures/NCSS/Tolerance_Intervals.pdf" target="_blank">Tolerance Interval2</a>
<br>

`Gaussian`
```python
import numpy as np
import matplotlib.pyplot as plt
from scipy import stats

for n in range(5,15):
    # generate dataset
    data = 50 + 5 * np.random.randn(n)
    # calculate degrees of freedom
    dof = n - 1

    # specify data coverage
    prop_coverage = 0.95
    prop_coverage_inv = (1.0 - prop_coverage) / 2.0  # two-sided
    gauss_critical = stats.norm.ppf(prop_coverage_inv)

    # specify confidence
    prob_confidence = 0.99
    prop_confidence_inv = 1.0 - prob_confidence
    chi_critical = stats.chi2.ppf(prop_confidence_inv, dof)

    # tolerance
    u = gauss_critical*np.sqrt( 1+(1/n) )
    v = np.sqrt( dof/chi_critical )
    w = np.sqrt( 1 + ((n-3-chi_critical)/(2*(n+1)**2)) )
    s = np.std(data, ddof=1)
    tolerance = u*v*w*s

    # data
    plt.scatter([n]*n, data, c='gray')
    # mean + interval
    plt.errorbar(n, 50, yerr=tolerance, color='blue', fmt='o')
```

</details>


<details><summary>Confidence Interval : Confidence</summary>

`Gaussian`
```python
import numpy as np
from scipy import stats

#define sample data
data = np.array([12, 12, 13, 13, 15, 16, 17, 22, 23, 25, 26, 27, 28, 28, 29])

intervals = {}
#create 95% confidence interval for population mean weight
intervals['90'] = stats.t.interval(alpha=0.90, df=len(data)-1, loc=np.mean(data), scale=stats.sem(data)) 
intervals['95'] = stats.t.interval(alpha=0.95, df=len(data)-1, loc=np.mean(data), scale=stats.sem(data)) 
intervals['99'] = stats.t.interval(alpha=0.99, df=len(data)-1, loc=np.mean(data), scale=stats.sem(data)) 

for interval in intervals.items():
    print(interval)
```
```python
import numpy as np
from scipy import stats

data = np.array([12, 12, 13, 13, 15, 16, 17, 22, 23, 25, 26, 27, 28, 28, 29])

confs = [0.90, 0.95, 0.99]
for conf in confs:
    t_stat = abs(stats.t.ppf((1 - conf)*0.5, len(data)-1))
    left_side = data.mean() - t_stat*data.std(ddof=1)/np.sqrt(len(data))
    right_side = data.mean() + t_stat*data.std(ddof=1)/np.sqrt(len(data))
    print(f'{conf}% ]', left_side, right_side)
```
`Non-Parametric`
```python
import numpy as np
import pandas as pd

data = np.array([12, 12, 13, 13, 15, 16, 17, 22, 23, 25, 26, 27, 28, 28, 29])

# confidence intervals (100 - alpha)
alpha = 5.0
lower_p = alpha / 2.0
upper_p = 100 - lower_p

# retrieve observation
lower = np.percentile(data, lower_p)
upper = np.percentile(data, upper_p)
median = np.median(data)

print(f'{lower_p}% percentile = {lower}')
print(f'50% percentile (median) = {median}')
print(f'{upper_p}% percentile = {upper}')
pd.DataFrame(data).describe()
```

</details>



<details><summary>Prediction Interval : Confidence</summary>

```python
import numpy as np
import matplotlib.pyplot as plt
from scipy import stats

# prepare data
x = 100 + 20 * np.random.randn(1000)
y = x + (10 * randn(1000) + 50)
plt.scatter(x, y)

# make predictions
b1, b0, r_value, p_value, std_err = stats.linregress(x, y)
yhat = b0 + b1 * x
plt.plot(x, yhat, color='red')

# estimate stdev of yhat
conf = 0.95
z_stat = abs(stats.norm.ppf((1 - conf)*0.5))
stdev = np.sqrt(1/(len(y)-2) * np.sum((y - yhat)**2))

interval = z_stat * stdev
plt.errorbar(x[0], yhat[0], yerr=interval, color='black', fmt='o')
```

</details>


<details><summary>Density Estimation</summary>

```python
import numpy as np
import matplotlib.pyplot as plt

RV = np.linspace(10-3,10+3,1000)
samples = np.random.normal(10,size=100)
sigma = 1
f = lambda x,y : np.exp(-(x-y)**2/sigma**2)

Y = []
for rv in RV: # 1000
    y_ = []
    for sample in samples:
        y = f(rv, sample)
        y_.append(y)
    Y.append(np.sum(y_))

plt.plot(RV,Y/sum(Y))
plt.grid()
```

</details>



<br><br><br>

***






<!-- ---------------------------------------------------------------------------------------------------------------------------- -->
# [stochastic process]

<details><summary>Gaussian Process</summary>

```python
import numpy as np
import matplotlib.pyplot as plt
from sklearn.gaussian_process import GaussianProcessRegressor
from sklearn.gaussian_process.kernels import (RBF, Matern, RationalQuadratic,
                                              ExpSineSquared, DotProduct,
                                              ConstantKernel)

kernels = [1.0 * RBF(length_scale=1.0, length_scale_bounds=(1e-1, 10.0)),
           1.0 * RationalQuadratic(length_scale=1.0, alpha=0.1),
           1.0 * ExpSineSquared(length_scale=1.0, periodicity=3.0,
                                length_scale_bounds=(0.1, 10.0),
                                periodicity_bounds=(1.0, 10.0)),
           ConstantKernel(0.1, (0.01, 10.0))
               * (DotProduct(sigma_0=1.0, sigma_0_bounds=(0.1, 10.0)) ** 2),
           1.0 * Matern(length_scale=1.0, length_scale_bounds=(1e-1, 10.0),
                        nu=1.5)]

x = np.random.uniform(0, 5, 10)
y = np.sin((x - 2.5) ** 2)
plt.scatter(x, y)

gp = GaussianProcessRegressor(kernel=kernels[0])
gp.fit(x[:, np.newaxis], y)

I = {} # interpolation
I['x'] = np.linspace(0, 5, 100)
I['y_mean'], I['y_std'] = gp.predict(I['x'][:, np.newaxis], return_std=True)
plt.plot(I['x'], I['y_mean'], 'k', lw=3, zorder=9)
plt.fill_between(I['x'], I['y_mean']-I['y_std'], I['y_mean']+I['y_std'], alpha=0.2, color='k')

#I['y_sample'] = gp.sample_y(I['x'][:, np.newaxis], 10)
#plt.plot(I['x'], I['y_sample'], lw=1)
```

</details>



<br><br><br>

***
