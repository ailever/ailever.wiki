<details><summary>Deep Learning</summary>

```python
```

</details>


<!-- ---------------------------------------------------------------------------------------------------------------------------- -->
# [computational resource]

<details><summary>Directed Acyclic Graph</summary>

```bash
$ apt install graphviz
$ pip install torchviz
```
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

```bash
$ pip install torch-summary
```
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

<details><summary>Checkpoints</summary>

```python
import torch
import torch.nn as nn
from torch import optim

class Model(nn.Module):
    def __init__(self):
        super(Model, self).__init__()
        self.linear = nn.Linear(1,1)

    def forward(self, x):
        x = self.linear(x)
        return x

model = Model()
optimizer = optim.SGD(model.parameters(), lr=0.01)

# [SAVE]
torch.save({'model_state_dict': model.state_dict(),
            'optimizer_state_dict': optimizer.state_dict()}, 'checkpoint.pth')

# [LOAD]
checkpoint = torch.load('checkpoint.pth')
model.load_state_dict(checkpoint['model_state_dict'])
optimizer.load_state_dict(checkpoint['optimizer_state_dict'])
```

</details>


<details><summary>Training Template</summary>

```python
```

</details>



<br><br><br>

***

<!-- ---------------------------------------------------------------------------------------------------------------------------- -->
# [methodology]

<details><summary>Activation, Dropout, BatchNorm, Initialization</summary>

```python
import torch
import torch.nn as nn
from torch import optim

class Model(nn.Module):
    def __init__(self):
        super(Model, self).__init__()
        self.linear1 = nn.Linear(1,10)
        self.linear2 = nn.Linear(10,10)
        self.linear3 = nn.Linear(10,1)
        self.sigmoid = nn.Sigmoid()
        self.relu = nn.ReLU()
        self.drop = nn.Dropout(p=0)
        self.batch_norm = torch.nn.BatchNorm1d(10)

        nn.init.xavier_uniform_(self.linear1.weight)
        nn.init.xavier_uniform_(self.linear2.weight)
        nn.init.xavier_uniform_(self.linear3.weight)

    def forward(self, x):
        x = self.linear1(x)
        x = self.linear2(self.drop(self.relu(x)))
        x = self.linear3(self.drop(self.sigmoid(self.batch_norm(x))))
        return x

class Criterion(nn.Module):
    def __init__(self):
        super(Criterion, self).__init__()
        self.mse = nn.MSELoss()

    def forward(self, hypothesis, target):
        return self.mse(hypothesis, target)

x_train = torch.arange(0,100).type(torch.FloatTensor).unsqueeze(-1)
target = x_train.mul(5).add(10)

model = Model()
criterion = Criterion()
optimizer = optim.SGD(model.parameters(), lr=0.01)

epochs = 5000
for epoch in range(epochs):
    hypothesis = model(x_train)
    cost = criterion(hypothesis, target)

    optimizer.zero_grad()
    cost.backward()
    optimizer.step()

    if epoch%100 == 0:
        print(cost)
```

</details>




<br><br><br>

***

<!-- ---------------------------------------------------------------------------------------------------------------------------- -->
# [lightweight]






<br><br><br>

***

<!-- ---------------------------------------------------------------------------------------------------------------------------- -->
# [multi-layer perceptron]




<br><br><br>

***

<!-- ---------------------------------------------------------------------------------------------------------------------------- -->
# [convolutional]


<br><br><br>

***

<!-- ---------------------------------------------------------------------------------------------------------------------------- -->
# [recurrent]

<details><summary>LSTM</summary>

```python
import torch
import torch.nn as nn
from torch import optim

class Model(nn.Module):
    def __init__(self):
        super(Model, self).__init__()
        self.lstm = nn.LSTM(1,16,1, batch_first=True)
        self.linear = nn.Linear(16,1)

    def forward(self, x):
        o, (h, c) = self.lstm(x)
        x = self.linear(h[-1]).squeeze()

        """
        x = (batch, sequence, x_dim)
        o = (batch, sequence, h_dim)
        h = (layer, batch, h_dim)

        x = torch.Size([5, 3, 1])
        o = torch.Size([5, 3, 16])
        h = torch.Size([1, 5, 16])
        """

        return x

class Criterion(nn.Module):
    def __init__(self):
        super(Criterion, self).__init__()
        self.mse = nn.MSELoss()

    def forward(self, hypothesis, target):
        return self.mse(hypothesis, target)

x_train = torch.arange(5*3).type(torch.FloatTensor).view(5,3,1)
target = x_train.mean(dim=1).squeeze()
print(x_train)
print(target, '\n')

model = Model()
optimizer = optim.SGD(model.parameters(), lr=0.1)
criterion = Criterion()

epochs = 3000
for epoch in range(epochs):
    hypothesis = model(x_train)
    cost = criterion(hypothesis, target)

    optimizer.zero_grad()
    cost.backward()
    optimizer.step()

    if epoch%100 == 0:
        print(cost)
```

</details>

<details><summary>Attention</summary>

```python
import torch
import torch.nn as nn
from torch import optim

class Model(nn.Module):
    def __init__(self):
        super(Model, self).__init__()
        self.linear = nn.Linear(3,1)
        self.head_attention = nn.MultiheadAttention(embed_dim=1, num_heads=1)

    def forward(self, x):
        q = x.transpose(0,1)
        Q, w = self.head_attention(q,q,q)
        Q_t = Q.transpose(0,1).squeeze(-1)
        harmonic_x = self.linear(Q_t).squeeze()

        """
        x = (batch, sequence, x_dim)
        q = (sequence, batch, x_dim)
        Q = (sequence, batch, x_dim)
        Q_t = (batch, sequence)

        x = (5,3,1)
        q = (3,5,1)
        Q = (3,5,1)
        Q_t = (5,3)
        """

        return harmonic_x

class Criterion(nn.Module):
    def __init__(self):
        super(Criterion, self).__init__()
        self.mse = nn.MSELoss()

    def forward(self, hypothesis, target):
        return self.mse(hypothesis, target)

x_train = torch.arange(5*3).type(torch.FloatTensor).view(5,3,1)
target = x_train.mean(dim=1).squeeze()
print(x_train)
print(target, '\n')

model = Model()
optimizer = optim.SGD(model.parameters(), lr=0.001)
criterion = Criterion()

epochs = 3000
for epoch in range(epochs):
    hypothesis = model(x_train)
    cost = criterion(hypothesis, target)

    optimizer.zero_grad()
    cost.backward()
    optimizer.step()

    if epoch%100 == 0:
        print(cost)
```

</details>








<br><br><br>

***

<!-- ---------------------------------------------------------------------------------------------------------------------------- -->
# [generative]






<br><br><br>

***

<!-- ---------------------------------------------------------------------------------------------------------------------------- -->
# [bayesian]






<br><br><br>

***

<!-- ---------------------------------------------------------------------------------------------------------------------------- -->
# [adversarial]






<br><br><br>

***

<!-- ---------------------------------------------------------------------------------------------------------------------------- -->
# [visualization]





<br><br><br>

***
