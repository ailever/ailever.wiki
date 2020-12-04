<details><summary>Machine Learning</summary>

```python
```

</details>

<!-- ---------------------------------------------------------------------------------------------------------------------------- -->
## [classifier]

<details><summary>Gaussian Naive Bayes</summary>

[wikipeida](https://en.wikipedia.org/wiki/Naive_Bayes_classifier)
```python
from sklearn import datasets
from sklearn.metrics import confusion_matrix
from sklearn.naive_bayes import GaussianNB

iris = datasets.load_iris()
model = GaussianNB(priors=[0.1, 0.1, 0.8])

model.fit(iris.data, iris.target)
model.predict_proba(iris.data)
model.predict(iris.data)

confusion_matrix(iris.target, model.predict(iris.data))
```

</details>

<details><summary>Bernoulli Naive Bayes</summary>

[wikipeida](https://en.wikipedia.org/wiki/Naive_Bayes_classifier)
```python
```

</details>

<details><summary>Multinomial Naive Bayes</summary>

[wikipeida](https://en.wikipedia.org/wiki/Naive_Bayes_classifier)
```python
```

</details>

<br><br><br>



<!-- ---------------------------------------------------------------------------------------------------------------------------- -->
## [feature selection]

<details><summary>Principal Component Analysis</summary>

`numpy`
```python
import numpy as np
from numpy import linalg

# raw data
A = np.array([[1, 2],
              [3, 4],
              [5, 6]])

C = A - np.mean(A, axis=0)
V = np.cov(C.T)
eigen_values, eigen_vectors = linalg.eig(V)

# project data
P = eigen_vectors.T@C.T

print(eigen_values)
print(eigen_vectors)
print(P.T)
```
`sklearn`
```python
import numpy as np
from sklearn.decomposition import PCA

# raw data
A = np.array([[1, 2],
              [3, 4],
              [5, 6]])

pca = PCA(2)
pca.fit(A)
eigen_values = pca.explained_variance_
eigen_vectors = pca.components_
P = pca.transform(A)

print(eigen_values)
print(eigen_vectors)
print(P)
```

</details>
