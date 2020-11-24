<details><summary>Deep Learning</summary>

```python
```

</details>


<!-- ---------------------------------------------------------------------------------------------------------------------------- -->
# [computational resource]

<details><summary>Directed Acyclic Graph</summary>

```python
import torch
import torch.nn as nn
from torchviz import make_dot

class Model(nn.Module):
    def __init__(self):
        super(Model, self).__init__()
        self.linear = nn.Linear(2,2)

    def forward(self, x):
        return self.linear(x)

model = Model()
x = torch.Tensor(100,2).uniform_(0,1)
y = model(x)

make_dot(y, params=dict(model.named_parameters()))
```

</details>

<details><summary>Information for Network Structure</summary>

```python
import torch
import torch.nn as nn
from torchsummary import summary

class Model(nn.Module):
    def __init__(self):
        super(Model, self).__init__()
        self.linear = nn.Linear(2,2)

    def forward(self, x):
        return self.linear(x)

model = Model()
x = torch.Tensor(100,2).uniform_(0,1)
y = model(x)

summary(model, (2,))
```

</details>

***

<br><br><br>




<!-- ---------------------------------------------------------------------------------------------------------------------------- -->
# [methodology]

***

<br><br><br>





<!-- ---------------------------------------------------------------------------------------------------------------------------- -->
# [lightweight]

***

<br><br><br>




<!-- ---------------------------------------------------------------------------------------------------------------------------- -->
# [multi-layer perceptron]

***

<br><br><br>






<!-- ---------------------------------------------------------------------------------------------------------------------------- -->
# [convolutional]

***

<br><br><br>




<!-- ---------------------------------------------------------------------------------------------------------------------------- -->
# [recurrent]

***

<br><br><br>







<!-- ---------------------------------------------------------------------------------------------------------------------------- -->
# [generative]

***

<br><br><br>






<!-- ---------------------------------------------------------------------------------------------------------------------------- -->
# [bayesian]

***

<br><br><br>






<!-- ---------------------------------------------------------------------------------------------------------------------------- -->
# [adversarial]

***

<br><br><br>


