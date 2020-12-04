<details><summary>Machine Learning</summary>

```python
```

</details>

<!-- ---------------------------------------------------------------------------------------------------------------------------- -->
## [classifier]

<details><summary>Decision Tree</summary>

`criterion : gini`
```python
from sklearn import datasets
from sklearn.tree import DecisionTreeClassifier, export_graphviz
from sklearn.metrics import confusion_matrix
import graphviz

iris = datasets.load_iris()
X = iris.data
y = iris.target

model = DecisionTreeClassifier(criterion='gini')
model.fit(X, y)
model.predict_proba(X)
model.predict(X)
confusion_matrix(y, model.predict(X))

dot_data=export_graphviz(model,
                         out_file=None,
                         feature_names=iris.feature_names,
                         class_names=iris.target_names,
                         filled=True,
                         rounded=True,
                         special_characters=True)
graphviz.Source(dot_data)
```
`criterion : entropy`
```python
from sklearn import datasets
from sklearn.tree import DecisionTreeClassifier, export_graphviz
from sklearn.metrics import confusion_matrix
import graphviz

iris = datasets.load_iris()
X = iris.data
y = iris.target

model = DecisionTreeClassifier(criterion='entropy')
model.fit(X, y)
model.predict_proba(X)
model.predict(X)
confusion_matrix(y, model.predict(X))

dot_data=export_graphviz(model,
                         out_file=None,
                         feature_names=iris.feature_names,
                         class_names=iris.target_names,
                         filled=True,
                         rounded=True,
                         special_characters=True)
graphviz.Source(dot_data)
```

</details>




<details><summary>Gaussian Naive Bayes</summary>

[wikipeida](https://en.wikipedia.org/wiki/Naive_Bayes_classifier)  

`artificial-case`
```python
import numpy as np
from sklearn.metrics import confusion_matrix
from sklearn.naive_bayes import GaussianNB

X = np.random.random((100, 2)) # 100 pts in 2 dims
y = (X[:, 0] + X[:, 1] > 1).astype(int)

model = GaussianNB(priors=[0.2, 0.8])
model.fit(X, y)
model.predict_proba(X)
model.predict(X)

confusion_matrix(y, model.predict(X))
```

`real-case`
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
import numpy as np
from sklearn.metrics import confusion_matrix
from sklearn.naive_bayes import BernoulliNB

X = np.random.randint(5, size=(6, 100))
y = np.array([1, 2, 3, 4, 5, 6])

model = BernoulliNB(class_prior=[1/6, 1/6, 1/6, 1/6, 1/6, 1/6])
model.fit(X, y)
model.predict_proba(X)
model.predict(X)

confusion_matrix(y, model.predict(X))
```

</details>

<details><summary>Multinomial Naive Bayes</summary>

[wikipeida](https://en.wikipedia.org/wiki/Naive_Bayes_classifier)
```python
import numpy as np
from sklearn.metrics import confusion_matrix
from sklearn.naive_bayes import MultinomialNB

X = np.random.randint(5, size=(6, 100))
y = np.array([1, 2, 3, 4, 5, 6])

model = MultinomialNB(class_prior=[1/6, 1/6, 1/6, 1/6, 1/6, 1/6])
model.fit(X, y)
model.predict_proba(X)
model.predict(X)

confusion_matrix(y, model.predict(X))
```

</details>

<details><summary>K-Nearest Neighbors</summary>

```python
import numpy as np
from sklearn.metrics import confusion_matrix
from sklearn.model_selection import cross_val_score
from sklearn.neighbors import KNeighborsClassifier

X = np.random.randint(5, size=(100, 3))
y = np.random.randint(2, size=(100,))

# for finding out best_k!
k_range = range(1, len(X)-50)
k_scores= []
for k in k_range:
    test_model = KNeighborsClassifier(k)
    scores = cross_val_score(test_model, X, y, cv=10, scoring="accuracy")
    k_scores.append(scores.mean())
plt.plot(k_range, k_scores)
best_k = np.argmax(k_scores)+1

model = KNeighborsClassifier(n_neighbors=best_k)
model.fit(X, y)
model.predict_proba(X)
model.predict(X)

confusion_matrix(y, model.predict(X))
```

</details>

<details><summary>Linear Discriminant Analysis</summary>

```python
import numpy as np
from sklearn.discriminant_analysis import LinearDiscriminantAnalysis
from sklearn.metrics import confusion_matrix

X = np.random.randint(5, size=(100, 4))
y = np.random.randint(2, size=(100,))

model = LinearDiscriminantAnalysis()
model.fit(X,y)
model.predict_proba(X)
model.predict(X)

confusion_matrix(y, model.predict(X))
```

</details>

<details><summary>Quadratic Discriminant Analysis</summary>

```python
import numpy as np
from sklearn.discriminant_analysis import QuadraticDiscriminantAnalysis
from sklearn.metrics import confusion_matrix

X = np.random.randint(5, size=(100, 4))
y = np.random.randint(2, size=(100,))

model = QuadraticDiscriminantAnalysis()
model.fit(X,y)
model.predict_proba(X)
model.predict(X)

confusion_matrix(y, model.predict(X))
```

</details>



<details><summary>Support Vector Machine</summary>

`kernel : linear with squared hinge loss`
```python
import numpy as np
from sklearn.svm import LinearSVC
from sklearn.metrics import confusion_matrix

X = np.random.randint(5, size=(100, 4))
y = np.random.randint(2, size=(100,))

reg_param = 1
model = LinearSVC(C=reg_param, max_iter=10000)
model.fit(X,y)
model.predict(X)

confusion_matrix(y, model.predict(X))
```
`kernel : linear with regular hinge loss`
```python
import numpy as np
from sklearn.svm import SVC
from sklearn.metrics import confusion_matrix

X = np.random.randint(5, size=(100, 4))
y = np.random.randint(2, size=(100,))

reg_param = 1
model = SVC(kernel='linear', C=reg_param, max_iter=10000)
model.fit(X,y)
model.predict(X)

confusion_matrix(y, model.predict(X))
```
`kernel : rbf`
```python
import numpy as np
from sklearn.svm import SVC
from sklearn.metrics import confusion_matrix

X = np.random.randint(5, size=(100, 4))
y = np.random.randint(2, size=(100,))

reg_param = 1
model = SVC(kernel='rbf', gamma=0.7, C=reg_param, max_iter=10000)
model.fit(X,y)
model.predict(X)

confusion_matrix(y, model.predict(X))
```
`kernel : poly`
```python
from sklearn.svm import SVC
from sklearn.metrics import confusion_matrix

X = np.random.randint(5, size=(100, 4))
y = np.random.randint(2, size=(100,))

reg_param = 1
model = SVC(kernel='poly', degree=3, C=reg_param, gamma='auto')
model.fit(X,y)
model.predict(X)

confusion_matrix(y, model.predict(X))
```

</details>




<br><br><br>




<!-- ---------------------------------------------------------------------------------------------------------------------------- -->
## [regressor]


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
