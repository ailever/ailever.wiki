[word cloud](https://amueller.github.io/word_cloud/index.html)|
[opencv](https://opencv.org/)
<details><summary>Artificial Intelligence</summary>

```python
```

</details>



<!-- ---------------------------------------------------------------------------------------------------------------------------- -->
## [natural language processing]

<details><summary>Word Cloud</summary>

```python
from wordcloud import WordCloud, STOPWORDS
import matplotlib.pyplot as plt

text = "튼튼한 앞다리와 발톱을 가지고 있어 적이 다가올 때 땅을 신속하게 파서 몸을 숨길 수 있으며, 헤엄도 칠 수 있다. 지하에 판 토굴에서 생활하는 데 알맞도록 진화했으며, 혈중 이산화탄소 농도 과잉과 산소 농도 결핍에 대한 저항력이 뛰어나다. 천적에게 적극적으로 맞서 싸울 만한 능력이나 수단은 갖고 있지 않으나, 대신 가시가 빼곡하게 돋아난 몸을 웅크리고 둥글게 말아서 공격해 오는 적을 찌르는 식으로 몸을 사수한다. 땀샘이 없어 땀을 흘리지 않는 동물이라 열에 민감하고, 고열에는 다소 취약하기 때문에 무더운 낮 동안은 행동하는 일이 거의 없고, 밤중에 또는 선선한 날씨일 때 주로 활동한다. 주둥이 끝에는 기계수용체와 전기수용체가 분포하고 있어 주둥이로 주변 환경 정보를 파악할 수 있다."
stopwords = set(STOPWORDS) 
stopwords.add('튼튼한') 
wordcloud = WordCloud(font_path='font/NanumGothic.ttf', stopwords=stopwords, background_color='white')
wordcloud = wordcloud.generate(text)

plt.figure(figsize=(13,13))
plt.imshow(wordcloud, interpolation='lanczos')
plt.axis('off')
plt.show() 
```

</details>




<br><br><br>

---

<!-- ---------------------------------------------------------------------------------------------------------------------------- -->
## [computer vision]

<br><br><br>

---
