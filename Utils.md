[pyautogui-wikidoc](https://wikidocs.net/book/4706)|
[chromedriver](https://sites.google.com/a/chromium.org/chromedriver/downloads)|
[firefox driver](https://github.com/mozilla/geckodriver/releases)|
[phantomjs driver](https://phantomjs.org/download.html)|
[css-selector](https://www.w3schools.com/cssref/css_selectors.asp)|
[dash-urls](https://dash.plotly.com/urls)|
[plotly community](https://community.plotly.com/top)|
[bootstrap theme](https://themes.getbootstrap.com/)|

<details><summary>Utils</summary>

```python
```

</details>



<!-- ---------------------------------------------------------------------------------------------------------------------------- -->
# [automation]

<details><summary>Encode : percentage encoder</summary>

```python
from urllib.parse import urlencode, parse_qs
urlencode(parse_qs('query=대한민국'), doseq=True)
```

</details>

<details><summary>Time Object : python</summary>

```python
import datetime

# 10^-6
Format = '%Y-%m-%d %H:%M:%S'
str_TO = '2020-01-01 00:00:01'
python_TO = datetime.datetime.strptime(str_TO, Format)
str_TO = python_TO.strftime(Format)
```

</details>

<details><summary>Time Object : numpy</summary>

```python
import numpy as np

# 10^-18
str_TO = '2020-01-02'
numpy_TO = np.datetime64(str_TO) # iso 8601
str_TO = np.datetime_as_string(numpy_TO)

str_TO_group = ['2007-01-01', '2007-01-02', '2007-01-03']
numpy_TO_group = np.array(str_TO_group, dtype='datetime64')
str_TO_group = np.datetime_as_string(numpy_TO_group).tolist()

numpy_TO_range = np.arange('2007-01-01', '2007-01-31', dtype='datetime64')
numpy_TO_range = np.arange('2007-01-01', '2020-01-01', dtype='datetime64[Y]')
numpy_TO_range = np.arange('2007-01-01', '2007-12-31', dtype='datetime64[M]')
numpy_TO_range = np.arange('2007-01-01', '2007-01-31', dtype='datetime64[W]')
numpy_TO_range = np.arange('2007-01-01', '2007-01-31', dtype='datetime64[D]')
numpy_TO_range = np.arange('2007-01-01', '2007-01-02', dtype='datetime64[h]')
numpy_TO_range = np.arange('2007-01-01 00:00:00', '2007-01-01 01:00:00', dtype='datetime64[m]')
numpy_TO_range = np.arange('2007-01-01 00:00:00', '2007-01-01 00:01:00', dtype='datetime64[s]')
str_TO_range = np.datetime_as_string(numpy_TO_range).tolist()
```

</details>

<details><summary>Time Object : pandas</summary>

- timestamp(TO1), period(TO2) : https://pandas.pydata.org/pandas-docs/stable/reference/arrays.html
```python
"""
format : https://pandas.pydata.org/pandas-docs/stable/user_guide/timeseries.html
[%a, %A, %b, %B, %c, %d, %H, %l, %j, %m, %M, %p, %S, %w, %x, %X, %y, %Y, %%]

freq
[None, B, W, M, MS, BM, BMS, W-MON]
"""

import pandas as pd

Format = '%Y-%m-%d %H:%M:%S'
str_TO = '2020-01-01 00:00:01'
python_TO = pd.datetime.strptime(str_TO, Format)
str_TO = python_TO.strftime(Format)

str_TO = '2020-01-01 00:00:00'
pandas_TO1 = pd.Timestamp(str_TO)
str_TO = pandas_TO1.strftime('%Y-%m-%d %I:%M:%S')

str_TO = '2020-01-01'
pandas_TO2 = pd.Period(str_TO)
pandas_TO2.start_time
pandas_TO2.end_time
str_TO = pandas_TO2.strftime('%Y-%m-%d %I:%M:%S')

str_TO_group = ['2020-01-01', '2020-01-02']
pandas_TO1_group = pd.to_datetime(str_TO_group)
str_TO_group = pandas_TO1_group.strftime('%Y-%m-%d %I:%M:%S').tolist()

pandas_TO1_range = pd.date_range('2019-01', '2019-02', freq='D')
str_TO_range = pandas_TO1_range.strftime('%Y-%m-%d %I:%M:%S').tolist()

pandas_TO2_range = pd.period_range('2020-01-01', '2020-01-02', freq='D')
str_TO_range = pandas_TO2_range.strftime('%Y-%m-%d %I:%M:%S').tolist()
```

</details>


<details><summary>Scheduler : Bash</summary>

`crontab` : [URL](https://www.fun-coding.org/linux_basic6.html)
```bash
# python interpreter path
$ which python
```
```bash
$ crontab -e
$ crontab -l
$ crontab -r
```
```bash
# * * * * * [python interpreter path] [command]
* * * * * /bin/python /home/user/file.py
```
```bash
$ service cron restart
$ service cron status
```

</details>


<details><summary>Scheduler : Python</summary>

```python
import threading

cnt = 0
def scheduler():
    global cnt
    cnt += 1
    if cnt > 10 : return 
    
    print("TIMER!")
    threading.Timer(1, scheduler).start()
 
scheduler()
```

</details>


<details><summary>Argument Parser : Bash</summary>

```python
```

</details>

<details><summary>Argument Parser : Python</summary>

`file.py`
```python
import argparse

parser = argparse.ArgumentParser(description="set your environment")
parser.add_argument('--env', type=str, required=False, help="env")
args = parser.parse_args()
args.env
```
```bash
$ python file.py --env "string"
```

</details>



<details><summary>Control : Mouse & Keyboard & Messagebox</summary>

```python
import pyautogui
import pyperclip

#%%
# MOUSE
if False:
    pyautogui.position()
    pyautogui.moveTo(100, 200, duration=2)
    pyautogui.moveRel(100, 200, duration=3)
    pyautogui.size()
    pyautogui.click(clicks= 2, interval=2, button='left')
    pyautogui.doubleClick()
    pyautogui.scroll(10)
    pyautogui.drag(0, 300, 1, button='left')

# KEYBORAD
if False:
    pyautogui.write('hello world!', interval=0.25)
    pyautogui.press('enter', presses=3, interval=3)
    pyautogui.keyDown('ctrl')
    pyautogui.keyUp('ctrl') 
    pyautogui.hotkey('ctrl', 'v')
    pyperclip.copy("안녕하세요") 

# MESSAGE BOX
if False:
    pyautogui.alert(text='contents', title='title', button='OK')
    pyautogui.confirm(text='contents', title='title', buttons=['OK', 'Cancel'])
    pyautogui.prompt(text='contents', title='title', default='Input your command')
    pyautogui.password(text='contents', title='title', default='Input your password', mask='*')


""" auto-hotkey
['\t', '\n', '\r', ' ', '!', '"', '#', '$', '%', '&', "'", '(',
')', '*', '+', ',', '-', '.', '/', '0', '1', '2', '3', '4', '5', '6', '7',
'8', '9', ':', ';', '<', '=', '>', '?', '@', '[', '\\', ']', '^', '_', '`',
'a', 'b', 'c', 'd', 'e','f', 'g', 'h', 'i', 'j', 'k', 'l', 'm', 'n', 'o',
'p', 'q', 'r', 's', 't', 'u', 'v', 'w', 'x', 'y', 'z', '{', '|', '}', '~',
'accept', 'add', 'alt', 'altleft', 'altright', 'apps', 'backspace',
'browserback', 'browserfavorites', 'browserforward', 'browserhome',
'browserrefresh', 'browsersearch', 'browserstop', 'capslock', 'clear',
'convert', 'ctrl', 'ctrlleft', 'ctrlright', 'decimal', 'del', 'delete',
'divide', 'down', 'end', 'enter', 'esc', 'escape', 'execute', 'f1', 'f10',
'f11', 'f12', 'f13', 'f14', 'f15', 'f16', 'f17', 'f18', 'f19', 'f2', 'f20',
'f21', 'f22', 'f23', 'f24', 'f3', 'f4', 'f5', 'f6', 'f7', 'f8', 'f9',
'final', 'fn', 'hanguel', 'hangul', 'hanja', 'help', 'home', 'insert', 'junja',
'kana', 'kanji', 'launchapp1', 'launchapp2', 'launchmail',
'launchmediaselect', 'left', 'modechange', 'multiply', 'nexttrack',
'nonconvert', 'num0', 'num1', 'num2', 'num3', 'num4', 'num5', 'num6',
'num7', 'num8', 'num9', 'numlock', 'pagedown', 'pageup', 'pause', 'pgdn',
'pgup', 'playpause', 'prevtrack', 'print', 'printscreen', 'prntscrn',
'prtsc', 'prtscr', 'return', 'right', 'scrolllock', 'select', 'separator',
'shift', 'shiftleft', 'shiftright', 'sleep', 'space', 'stop', 'subtract', 'tab',
'up', 'volumedown', 'volumemute', 'volumeup', 'win', 'winleft', 'winright', 'yen',
'command', 'option', 'optionleft', 'optionright']
"""
```

</details>


<details><summary>Email</summary>

```python
import os
import smtplib
from email.mime.multipart import MIMEMultipart
from email.mime.text import MIMEText
from email.utils import formatdate
from email.mime.application import MIMEApplication
from email.mime.base import MIMEBase
from email.encoders import encode_base64
from email.header import Header

# Account
id = 'username@gmail.com'
to = 'username@naver.com'
pw = 'password'
smtp = smtplib.SMTP_SSL("smtp.gmail.com", 465) 
smtp.login(id, pw)
msg = MIMEMultipart('alternative')
msg['From'] = id
msg['To'] = to
msg['Date'] = formatdate(localtime=True)
msg['Subject'] = "[Emergency] This is urgent."

# Contents : Message
msg.attach(MIMEText("""Hello, I am Ailever!"""))    #msg.attach(MIMEText("""<p>Hello, I am Ailever!</p>""", "html", _charset="utf-8"))

# Contents : File
my_file = "text.txt"
if os.path.isfile(my_file):
    with open(my_file, "rb") as attach_file:
        file_data = MIMEBase("application", "octet-stream")
        file_data.set_payload(attach_file.read())

        encode_base64(file_data)
        file_data.add_header('Content-Disposition', 'attachment', filename=my_file)
        msg.attach(file_data)

# Send
smtp.sendmail(id, to, msg.as_string())
```

</details>


<details><summary>Clipboard Control</summary>

`Image`
```python
from PIL.ImageGrab import grabclipboard
img = grabclipboard()
img.save('fig.png', 'PNG')
```
`Text`
```python
import clipboard
clipboard.paste()
```


</details>

<details><summary>PDF</summary>

`create`
```python
pdfkit.from_url('https://google.com', 'google.pdf')
```

`merge`
```bash
pdfunite A.pdf B.pdf merge.pdf
```


</details>

<br><br><br>

***

<!-- ---------------------------------------------------------------------------------------------------------------------------- -->
# [dataset]

<details><summary>Dataset Links</summary>

- [List of datasets for machine-learning research](https://en.wikipedia.org/wiki/List_of_datasets_for_machine-learning_research)
- [statsmodels datasets](https://www.statsmodels.org/devel/datasets/index.html)
```python
import statsmodels.api as sm

sm.datasets.macrodata.load_pandas().data
sm.datasets.sunspots.load_pandas().data
sm.datasets.anes96.load_pandas().data
sm.datasets.cancer.load_pandas().data
sm.datasets.ccard.load_pandas().data
sm.datasets.china_smoking.load_pandas().data
sm.datasets.co2.load_pandas().data
sm.datasets.committee.load_pandas().data
sm.datasets.copper.load_pandas().data
sm.datasets.cpunish.load_pandas().data
sm.datasets.elnino.load_pandas().data
sm.datasets.engel.load_pandas().data
sm.datasets.fair.load_pandas().data
sm.datasets.fertility.load_pandas().data
sm.datasets.grunfeld.load_pandas().data
sm.datasets.heart.load_pandas().data
sm.datasets.interest_inflation.load_pandas().data
sm.datasets.longley.load_pandas().data
sm.datasets.modechoice.load_pandas().data
sm.datasets.nile.load_pandas().data
sm.datasets.randhie.load_pandas().data
sm.datasets.scotland.load_pandas().data
sm.datasets.spector.load_pandas().data
sm.datasets.stackloss.load_pandas().data
sm.datasets.star98.load_pandas().data
sm.datasets.statecrime.load_pandas().data
sm.datasets.strikes.load_pandas().data
```
- [scikit-learn datasets](https://scikit-learn.org/stable/modules/classes.html#module-sklearn.datasets)
```python
import numpy as np
from sklearn.datasets import load_boston
from sklearn.datasets import load_breast_cancer
from sklearn.datasets import load_diabetes
from sklearn.datasets import load_digits
from sklearn.datasets import load_iris
from sklearn.datasets import load_wine

X, y = load_boston(return_X_y=True); print(X.shape, y.shape); y = y.reshape(506,1); np.savetxt('boston_data.csv', np.hstack((X,y)))
X, y = load_breast_cancer(return_X_y=True); print(X.shape, y.shape); y = y.reshape(569,1); np.savetxt('breast_cancer_data.csv', np.hstack((X,y)))
X, y = load_diabetes(return_X_y=True); print(X.shape, y.shape); y = y.reshape(442,1); np.savetxt('diabetes_data.csv', np.hstack((X,y)))
X, y = load_digits(return_X_y=True); print(X.shape, y.shape); y = y.reshape(1797,1); np.savetxt('digits_data.csv', np.hstack((X,y)))
X, y = load_iris(return_X_y=True); print(X.shape, y.shape); y = y.reshape(150,1); np.savetxt('iris_data.csv', np.hstack((X,y)))
X, y = load_wine(return_X_y=True); print(X.shape, y.shape); y = y.reshape(178,1); np.savetxt('wine_data.csv', np.hstack((X,y)))
```

</details>

<details><summary>Downloader</summary>

`bash`
```bash
$ wget [URL]
```
`python`
```python
from urllib.request import urlretrieve
urlretrieve('[URL]', '[Saving File Name with path]')
```

</details>



<details><summary>Crawler : urllib</summary>

```python
from urllib.request import urlopen
from bs4 import BeautifulSoup

response = urlopen('[URL]')
bs = BeautifulSoup(response.read().decode('utf-8'), 'html.parser')
print(bs.prettify())

# https://www.w3schools.com/cssref/css_selectors.asp
bs.select('[CSS SELECTOR]')
bs.select_one('[CSS SELECTOR]')
bs.find_all('[Tag]', {'[Attr]':'[Value]'})
bs.find('[Tag]', {'[Attr]':'[Value]'})
```

</details>


<details><summary>Crawler : requests</summary>

```python
import requests
from bs4 import BeautifulSoup

response = requests.get("[URL]")
bs = BeautifulSoup(response.text, 'html.parser')
print(bs.prettify())

# https://www.w3schools.com/cssref/css_selectors.asp
bs.select('[CSS SELECTOR]')
bs.select_one('[CSS SELECTOR]')
bs.find_all('[Tag]', {'[Attr]':'[Value]'})
bs.find('[Tag]', {'[Attr]':'[Value]'})
```

</details>



<details><summary>Crawler : selenium</summary>

```python
from selenium import webdriver
from selenium.webdriver.common.by import By
from selenium.webdriver.support.ui import WebDriverWait
from selenium.webdriver.support import expected_conditions as EC
from bs4 import BeautifulSoup

options = webdriver.ChromeOptions()
options.binary_location = "C:\\Program Files\\Google\\Chrome\\Application\\chrome.exe"
options.add_argument("--headless")

# https://sites.google.com/a/chromium.org/chromedriver/downloads
driver = webdriver.Chrome("chromedriver.exe", options=options)
driver.implicitly_wait(5)
driver.get("[URL]")
driver.maximize_window()
WebDriverWait(driver, 3).until(EC.presence_of_element_located((By.XPATH, '[XPATH]'))).click()
WebDriverWait(driver, 3).until(EC.presence_of_element_located((By.XPATH, '[XPATH]'))).click()
WebDriverWait(driver, 3).until(EC.presence_of_element_located((By.XPATH, '[XPATH]'))).click()

# keyword search
element = browser.find_element_by_css_selector('CSS SELECTOR') # input selector
element.send_keys('lion')                                      # search word(input keyword)
element.submit()                                               # form submit

bs = BeautifulSoup(driver.page_source, 'html.parser')
print(bs.prettify())

# https://www.w3schools.com/cssref/css_selectors.asp
bs.select('[CSS SELECTOR]')
bs.select_one('[CSS SELECTOR]')
bs.find_all('[Tag]', {'[Attr]':'[Value]'})
bs.find('[Tag]', {'[Attr]':'[Value]'})

driver.quit()
```

</details>


<details><summary>Crawler : scrapy(shell)</summary>

```bash
$ scrapy shell '[URL]' --set="ROBOTSTXT_OBEY=False"
```
```python
view(response)
fetch('[URL]')

response.url
response.urljoin('[SUB_URL]')
response.status
response.meta
response.text
response.body
response.css('[CSS_SELECTOR]').get()
response.css('[CSS_SELECTOR]').getall()
response.css('[CSS_SELECTOR]').extract_first()
response.css('[CSS_SELECTOR]').extract()
response.xpath('[XPATH]').get()
response.xpath('[XPATH]').getall()
response.xpath('[XPATH]').extract_first()
response.xpath('[XPATH]').extract()
```

</details>


<details><summary>Crawler : scrapy(spider)</summary>

`DIR STRUCTURE`
```
CRAWLER
|-- CRAWLER
|---- __init__.py
|---- items.py
|---- middlewares.py
|---- pipelines.py
|---- settings.py
|---- spiders
|------ __init__.py
|------ SPIDER.py
|-- scrapy.cfg
```
`cmd`:`./`
```bash
$ scrapy startproject "[CRAWLER]"
```
`cmd`:`./CRAWLER/`
```bash
$ scrapy genspider "[SPIDER]" "[URL]"
$ scrapy crawl "[SPIDER]" -o "[OUTFILE]" -t "[json|jsonlines|jl|csv|xml|marshal|pickle]" --nolog
```
`cmd`:`./CRAWLER/CRAWLER/spiders/`
```bash
$ scrapy runspider SPIDER.py --nolog
```
`./CRAWLER/CRAWLER/spiders/SPIDER.py`
```python
import scrapy
from urllib.parse import urlencode, parse_qs

class SpiderSpider(scrapy.Spider):
    name = 'SPIDER'
    allowed_domains = ['search.naver.com']
    query_string = urlencode(parse_qs('query=대한민국'), doseq=True)
    start_urls = [f'https://search.naver.com/search.naver?where=news&sm=tab_jum&{query_string}']
    
    def parse(self, response):
        for url in response.css('#main_pack > div.api_sc_page_wrap > div > div > a::attr("href")').getall():
            yield scrapy.Request(response.urljoin(url), self.subparse)
    
    def subparse(self, response):
        contents = response.css('#main_pack > section > div > div.group_news > ul a::attr("title")').getall()
        print(contents)
        yield contents
```
`./CRAWLER/CRAWLER/settings.py`
```python
BOT_NAME = 'CRAWLER'
ROBOTSTXT_OBEY = True
DOWNLOAD_DELAY = 1
USER_AGENT = 'Mozilla/5.0 (Windows NT 10.0; Win64; x64) ~ '
DEFAULT_REQUEST_HEADERS = {
   'Referer': 'https://www.naver.com/',
}
```
`./CRAWLER/CRAWLER/items.py`
```python
import scrapy

class CrawlerItem(scrapy.Item):
    # define the fields for your item here like:
    # name = scrapy.Field()
    pass
```
`./CRAWLER/CRAWLER/pipelines.py`
```python
from itemadapter import ItemAdapter

class CrawlerPipeline:
    def process_item(self, item, spider):
        return item
```
`./CRAWLER/CRAWLER/middlewares.py`
```python

```

</details>


<details><summary>Crawler : scrapy | search.naver.com </summary>

`command`
```bash
$ scrapy startproject CRAWLER # cd CRAWLER
$ scrapy genspider SPIDER search.naver.com
$ scrapy crawl SPIDER --nolog
```
`./CRAWLER/CRAWLER/spiders/SPIDER.py`
```python
import scrapy
from urllib.parse import urlencode, parse_qs

class SpiderSpider(scrapy.Spider):
    name = 'SPIDER'
    allowed_domains = ['search.naver.com']
    query_string = urlencode(parse_qs('query=대한민국'), doseq=True)
    start_urls = [f'https://search.naver.com/search.naver?where=news&sm=tab_jum&{query_string}']
    
    def parse(self, response):
        for url in response.css('#main_pack > div.api_sc_page_wrap > div > div > a::attr("href")').getall():
            yield scrapy.Request(response.urljoin(url), self.subparse)
    
    def subparse(self, response):
        contents = response.css('#main_pack > section > div > div.group_news > ul a::attr("title")').getall()
        dates = response.css('#main_pack > section > div > div.group_news > ul span::text').getall()
        for content, date in zip(contents, dates):
            print(date,content)
        yield contents
```
`./CRAWLER/CRAWLER/settings.py`
```python
BOT_NAME = 'CRAWLER'
ROBOTSTXT_OBEY = False
DOWNLOAD_DELAY = 1
USER_AGENT = 'Mozilla/5.0 (Windows NT 10.0; Win64; x64) ~ '
DEFAULT_REQUEST_HEADERS = {
   'Referer': 'https://www.naver.com/',
}
```

</details>

<details><summary>Crawler : scrapy | en.wikipedia.org | Special pages - All pages with prefix </summary>

`command`
```bash
$ scrapy startproject CRAWLER # cd CRAWLER
$ scrapy genspider SPIDER en.wikipedia.org
$ scrapy crawl SPIDER --nolog
```
`./CRAWLER/CRAWLER/spiders/SPIDER.py`
```python
import scrapy
import json

class SpiderSpider(scrapy.Spider):
    name = 'SPIDER'
    allowed_domains = ['en.wikipedia.org']
    start_urls = ['https://en.wikipedia.org/wiki/Special:PrefixIndex/List']

    def parse(self, response):
        if not hasattr(self, 'section'):
            self.section = 0
            self.materials = dict()
        else:
            self.section += 1

        contents = response.css('#mw-content-text > div.mw-prefixindex-body > ul a::text').getall()
        self.materials[self.section] = contents

        with open('wiki-titles.json', 'w') as f:
            json.dump(self.materials, f, indent=4)
            for content in contents:
                print(content)

        url = response.css('#mw-content-text > div:nth-child(3) > a::attr("href")').get()
        yield scrapy.Request(response.urljoin(url))
```
`./CRAWLER/CRAWLER/settings.py`
```python
BOT_NAME = 'CRAWLER'
ROBOTSTXT_OBEY = False
DOWNLOAD_DELAY = 1
USER_AGENT = 'Mozilla/5.0 (Windows NT 10.0; Win64; x64) ~ '
DEFAULT_REQUEST_HEADERS = {
    'referer':'https://en.wikipedia.org/'
}
```

</details>


<details><summary>Crawler : scrapy | en.wikipedia.org | Special pages - Search </summary>

`command`
```bash
$ scrapy startproject CRAWLER
$ scrapy genspider SPIDER en.wikipedia.org
$ scrapy crawl SPIDER --nolog
```
`./CRAWLER/CRAWLER/spiders/SPIDER.py`
```python
import scrapy
import json

class SpiderSpider(scrapy.Spider):
    name = 'SPIDER'
    allowed_domains = ['en.wikipedia.org']
    start_urls = ['https://en.wikipedia.org/w/index.php?title=Special:Search&limit=500&offset=0&profile=default&search=korea&advancedSearch-current=%7B%7D&ns0=1']

    def parse(self, response):
        if not hasattr(self, 'section'):
            self.section = 0
            self.materials = dict()
        else:
            self.section += 1

        contents = response.css('#mw-content-text > div.searchresults.mw-searchresults-has-iw > ul a::attr("title")').getall()
        if not contents:
            return None
        self.materials[self.section] = contents

        with open('wiki-search-korea.json', 'w') as f:
            json.dump(self.materials, f, indent=4)
            for content in contents:
                print(content)

        url = f'https://en.wikipedia.org/w/index.php?title=Special:Search&limit=500&offset={int((self.section+1)*500)}&profile=default&search=korea&advancedSearch-current=%7B%7D&ns0=1'
        yield scrapy.Request(response.urljoin(url))
```
`./CRAWLER/CRAWLER/settings.py`
```python
BOT_NAME = 'CRAWLER'
ROBOTSTXT_OBEY = False
DOWNLOAD_DELAY = 1
USER_AGENT = 'Mozilla/5.0 (Windows NT 10.0; Win64; x64) ~ '
DEFAULT_REQUEST_HEADERS = {
    'referer':'https://en.wikipedia.org/'
}
```

</details>


<details><summary>Crawler : scrapy | ... </summary>

`command`
```bash
$ scrapy startproject CRAWLER
$ scrapy genspider SPIDER ['URL']
$ scrapy crawl SPIDER --nolog
```
`./CRAWLER/CRAWLER/spiders/SPIDER.py`
```python
```
`./CRAWLER/CRAWLER/settings.py`
```python
```

</details>


<br><br><br>
<!-- ---------------------------------------------------------------------------------------------------------------------------- -->
# [programming]


<details><summary>MetaClass(1)</summary>

```python
State = type('State', (dict,), {'values':None})
state = State()
```

</details>

<details><summary>MetaClass(2)</summary>

```python
class MetaClass(type):
    def __new__(cls, clsname, bases, namespace):
        namespace['__str__'] = lambda self: str(self.values)
        namespace['values'] = None
        return type.__new__(cls, clsname, bases, namespace)

State = MetaClass('State', (dict,), {})
state = State()
```

</details>

<details><summary>MetaClass(3)</summary>

```python
class MetaClass(type):
    def __new__(cls, clsname, bases, namespace):
        return type.__new__(cls, clsname, bases, namespace)

class State(metaclass=MetaClass):
    def __init__(self):
        self.values = None

    def __str__(self):
        return str(self.values)

state = State()
```

</details>


<br><br><br>
<!-- ---------------------------------------------------------------------------------------------------------------------------- -->
# [container]

<details><summary>Query : python</summary>

```python
# tuple
container = (1,2,3,4,5)
index = container.index(5)
container[index]

# list
container = [1,2,3,4,5]
index = container.index(5)
container[index]

# dict
container = {'a':1, 'b':2, 'c':3, 'd':4, 'e':5}
index_ = tuple(container.values()).index(5)
index = tuple(container.keys())[index_]
container[index]
```

</details>

<details><summary>Query : numpy</summary>

```python
import numpy as np

# 1D
container = np.array([1,2,3,3,3])
index = np.where(container==5)[0]
for index in zip(index):
    i = index[0]
    container[i]

# 2D
container = np.array([[1,1,1,1,1],
                      [2,2,2,2,2], 
                      [3,3,3,3,3], 
                      [4,4,4,4,4], 
                      [5,5,5,5,5]])
index_0 = np.where(container==5)[0]
index_1 = np.where(container==5)[1]
for index in zip(index_0, index_1):
    i = index[0]
    j = index[1]
    container[i][j]

# 3D
container = np.array([[[1,1,1],
                       [2,2,2]],

                      [[3,3,3], 
                       [4,4,4]],

                      [[5,5,5],
                       [6,6,6]]])
index_0 = np.where(container==5)[0]
index_1 = np.where(container==5)[1]
index_2 = np.where(container==5)[2]
for index in zip(index_0, index_1, index_2):
    i = index[0]
    j = index[1]
    k = index[2]
    container[i][j][k]
```
```python
import numpy as np
container = np.array([[[1,1,1],
                       [2,2,2]],

                      [[3,3,3], 
                       [4,4,4]],

                      [[5,5,5],
                       [6,6,6]]])
element = container
np.where(element==1, element*10, element*-1)
```
```python
import numpy as np
container = np.array([[[1,1,1],
                       [2,2,2]],

                      [[3,3,3], 
                       [4,4,4]],

                      [[5,5,5],
                       [6,6,6]]])
boolean_index = container == 1
container[boolean_index]
```
```python
import numpy as np

container = np.array([[[1,1,1],
                       [2,2,2]],

                      [[3,3,3], 
                       [4,4,4]],

                      [[5,5,5],
                       [6,6,6]]])
it = np.nditer(container, flags=['multi_index'])
while not it.finished:
    print(it.iterindex, it.multi_index, it.value); it.iternext()
```

</details>

<details><summary>Query : pandas</summary>

```python
import pandas as pd
container = pd.DataFrame({'a':[1,2,3,4,5],
                          'b':[2,3,4,5,6]})
boolean_index = container == 5
container[boolean_index]
```
```python
import pandas as pd
container = pd.DataFrame({'a':[1,2,3,4,5],
                          'b':[2,3,4,5,6]})
container.query('a == 1')
```

</details>

<details><summary>Query : pytorch</summary>

```python
import torch

# 1D
container = torch.tensor([1,2,3,4,5])
index = torch.where(container==5)[0]
for index in zip(index):
    i = index[0]
    container[i]

# 2D
container = torch.tensor([[1,1,1,1,1],
                          [2,2,2,2,2], 
                          [3,3,3,3,3], 
                          [4,4,4,4,4], 
                          [5,5,5,5,5]])
index_0 = torch.where(container==5)[0]
index_1 = torch.where(container==5)[1]
for index in zip(index_0, index_1):
    i = index[0]
    j = index[1]
    container[i][j]

# 3D
container = torch.tensor([[[1,1,1],
                           [2,2,2]],

                          [[3,3,3], 
                           [4,4,4]],

                          [[5,5,5],
                           [6,6,6]]])
index_0 = torch.where(container==5)[0]
index_1 = torch.where(container==5)[1]
index_2 = torch.where(container==5)[2]
for index in zip(index_0, index_1, index_2):
    i = index[0]
    j = index[1]
    k = index[2]
    container[i][j][k]
```
```python
import torch
container = torch.tensor([[[1,1,1],
                           [2,2,2]],

                          [[3,3,3], 
                           [4,4,4]],

                          [[5,5,5],
                           [6,6,6]]])
boolean_index = container == 1
container[boolean_index]
```

</details>


<br><br><br>

***


<!-- ---------------------------------------------------------------------------------------------------------------------------- -->
# [documentation]


<details><summary>Dash Template - Raw</summary>

```python
import dash
import dash_core_components as dcc
import dash_html_components as html

external_stylesheets = ['https://codepen.io/chriddyp/pen/bWLwgP.css']
app = dash.Dash(__name__, suppress_callback_exceptions=True, external_stylesheets=external_stylesheets)

app.layout = dcc.Markdown('''

## Ailever!
- contents 1
- contents 2

''')

if __name__ == '__main__':
    app.run_server(host="127.0.0.1", port='8050', debug=True)
```

</details>


<details><summary>Dash Template - Simple Project</summary>

```python
################################## CONFIG ##################################
import dash
import dash_html_components as html
import dash_core_components as dcc
import dash_bootstrap_components as dbc
from plotly.subplots import make_subplots
import plotly.graph_objs as go
config = {}
config['dash-server'] = '127.0.0.1'
config['dash-port'] = '8050'
app = dash.Dash(suppress_callback_exceptions=True, external_stylesheets=[dbc.themes.BOOTSTRAP])
################################## CONFIG ##################################
################################## CODEBLOCK ##################################





# O[T,0,0] : Figure
fig = make_subplots(rows=1, cols=1, subplot_titles=['TITLE'])
fig.add_trace(go.Scatter(x=[1,2,3], y=[3,2,1], mode='lines+markers'), row=1, col=1)
# O[T,0,1] : Description
description1 = "Description"
# O[T,1,0] : Description
description2 = "Description"
# O[T,1,1] : Description
description3 = "Description"





################################## CODEBLOCK ##################################
################################## DASHBOARD ##################################
O = {}
O['T,_,_'] = None
O['T,0,0'] = dcc.Graph(figure=fig)
O['T,0,1'] = dcc.Markdown(description1)
O['T,1,0'] = dcc.Markdown(description2)
O['T,1,1'] = dcc.Markdown(description3)
C = {} # color code : primary, secondary, info, success, warning, danger, light, dark
C['T,0,0'] = [dbc.Card([dbc.CardHeader('T,0,0'), dbc.CardBody(O['T,0,0'])], color='light', inverse=False, outline=True)]
C['T,0,1'] = [dbc.Card([dbc.CardHeader('T,0,1'), dbc.CardBody(O['T,0,1'])], color='light', inverse=False, outline=True)]
C['T,1,0'] = [dbc.Card([dbc.CardHeader('T,1,0'), dbc.CardBody(O['T,1,0'])], color='light', inverse=False, outline=True)]
C['T,1,1'] = [dbc.Card([dbc.CardHeader('T,1,1'), dbc.CardBody(O['T,1,1'])], color='light', inverse=False, outline=True)]
################################## DASHBOARD ##################################
contents = {}; contents['page'] = {}; page_layouts = {}
contents['page']['tab'] = [dbc.Row([dbc.Col(C['T,0,0'], width=6), dbc.Col(C['T,0,1'], width=6)]), html.Br(),
                           dbc.Row([dbc.Col(C['T,1,0'], width=6), dbc.Col(C['T,1,1'], width=6)]), html.Br(),
                           html.Br()]
page_layouts['page'] = dbc.Tabs([dbc.Tab(dbc.Card(dbc.CardBody(contents['page']['tab'])), label="PAGE1", disabled=False)])
main = html.Div([html.H2(html.A('PROJECT TITLE', href="/")),
                 html.H6('Promulgate values for a better tomorrow'),
                 html.Div([dbc.Button("Ailever", color="secondary", href='https://github.com/ailever/ailever/wiki')]),
                 html.Br()])
app.layout = html.Div([main, page_layouts['page']])
if __name__ == '__main__':
    app.run_server(host=config['dash-server'], port=config['dash-port'], debug=True) 
################################## DASHBOARD ##################################
```

</details>



<details><summary>Dash Template - Real Time Analysis</summary>

```python
################################## CONFIG ##################################
import torch
import torch.nn as nn
from visdom import Visdom
import dash
import dash_html_components as html
import dash_core_components as dcc
import dash_bootstrap_components as dbc
from dash.dependencies import Input, Output, State
from plotly.subplots import make_subplots
import plotly.graph_objs as go
config = {}
config['visdom-server'] = 'http://localhost'
config['visdom-port'] = '8097'
config['dash-server'] = '127.0.0.1'
config['dash-port'] = '8050'
vis = Visdom(server=config['visdom-server'], port=config['visdom-port'], env='main') # python -m visdom.sever
vis.close(env='main')
app = dash.Dash(suppress_callback_exceptions=True, external_stylesheets=[dbc.themes.BOOTSTRAP])
################################## CONFIG ##################################
################################## CODEBLOCK ##################################





# O[T,0,0] : Figure
fig = make_subplots(rows=1, cols=1, subplot_titles=['TITLE'])
fig.add_trace(go.Scatter(x=[1,2,3], y=[3,2,1], mode='lines+markers'), row=1, col=1)

# O[T,0,1] : Description
description = "Description"

# Real-Time Analysis
@app.callback(
    Output("visdom-server", "children"),
    Input("real-time", "n_clicks"))
def real_time_analysis(click):
    window = vis.line(Y=torch.Tensor(1).zero_(), opts=dict(title='TITLE'))
    white_noise = torch.Tensor(500).normal_()
    time_series = torch.zeros_like(white_noise)
    for t, noise in enumerate(white_noise):
        time_series[t] = time_series[t-1] + noise
        vis.line(X=torch.tensor([t]), Y=torch.tensor([time_series[t]]), win=window, update='append')
    return 'Real-Time Analysis is over.'





################################## CODEBLOCK ##################################
################################## DASHBOARD ##################################
O = {}
O['T,0,0'] = dcc.Graph(figure=fig)
O['T,0,1'] = dcc.Markdown(description)
O['T,1,0'] = None
O['T,1,1'] = None
################################## DASHBOARD ##################################
contents = {}; contents['page'] = {}; page_layouts = {}
contents['page']['tab'] = [dbc.Row([dbc.Col(O['T,0,0'], width=6), dbc.Col(O['T,0,1'], width=6)]),
                           dbc.Row([dbc.Col(O['T,1,0'], width=6), dbc.Col(O['T,1,1'], width=6)]),
                           html.Br()]
page_layouts['page'] = dbc.Tabs([dbc.Tab(dbc.Card(dbc.CardBody(contents['page']['tab'])), label="AILEVER1", disabled=False)])
main = html.Div([html.H2(html.A('PROJECT TITLE', href="/")),
                 html.H6('Promulgate values for a better tomorrow'),
                 html.Div([dbc.Button("Ailever", color="secondary", href='https://github.com/ailever/ailever/wiki'),
                           dbc.Button("Real-Time Analysis", id='real-time', color="secondary", href=config['visdom-server']+':'+config['visdom-port'])]),
                 html.P(id='visdom-server'),
                 html.Br()])
app.layout = html.Div([main, page_layouts['page']])
if __name__ == '__main__':
    app.run_server(host=config['dash-server'], port=config['dash-port'], debug=True) 
################################## DASHBOARD ##################################
```

</details>


<details><summary>Dash Template - Sidebar</summary>

```python
import dash
import dash_bootstrap_components as dbc
import dash_core_components as dcc
import dash_html_components as html
from dash.dependencies import Input, Output

app = dash.Dash(suppress_callback_exceptions=True, external_stylesheets=[dbc.themes.BOOTSTRAP])
sidebar = html.Div([html.H2(html.A("Ailever", href="/"), className="display-4"),
                    html.Hr(),
                    html.P("Promulgate values for a better tomorrow", className="lead"),
                    dbc.Nav([dbc.NavLink("Page 1", href="/page1", id="page1"),
                             dbc.NavLink("Page 2", href="/page2", id="page2"),
                             dbc.NavLink("Page 3", href="/page3", id="page3")], vertical=True, pills=True)])
content = html.Div(id="page-content")
main = dbc.Row([dbc.Col(sidebar, width=2), dbc.Col(content, width=10)])
app.layout = html.Div([dcc.Location(id="url"), main])

contents = {}
contents['root'] = html.Div('Root Page')
contents['page1'] = html.Div('Page 1')
contents['page2'] = html.Div('Page 2')
contents['page3'] = html.Div('Page 3')



@app.callback([Output(f"page{i}", "active") for i in range(1, 4)],
              Input("url", "pathname"))
def toggle_active_links(pathname):
    if pathname == "/":
        return True, False, False
    return [pathname == f"/page{i}" for i in range(1, 4)]

@app.callback(Output("page-content", "children"),
              Input("url", "pathname"))
def render_page_content(pathname):
    if pathname == "/" : return contents['root']
    elif pathname == "/page1" : return contents['page1']
    elif pathname == "/page2" : return contents['page2']
    elif pathname == "/page3" : return contents['page3']
    return dbc.Jumbotron([html.H1("404: Not found", className="text-danger"),
                          html.Hr(),
                          html.P(f"The pathname {pathname} was not recognised...")])


if __name__ == '__main__':
    app.run_server(host="127.0.0.1", port='8050', debug=True)
```

</details>



<details><summary>Dash Template - Topbar</summary>

```python
import dash
import dash_bootstrap_components as dbc
import dash_core_components as dcc
import dash_html_components as html
from dash.dependencies import Input, Output

app = dash.Dash(suppress_callback_exceptions=True, external_stylesheets=[dbc.themes.BOOTSTRAP])
main = html.Div([html.H2(html.A("Ailever", href="/")),
                 html.H6('Promulgate values for a better tomorrow'),
                 html.Hr()])
topbar = dbc.Nav([dbc.NavItem(dbc.NavLink("Page1", id='page1', active=True, disabled=False, href="/page1")),
                  dbc.NavItem(dbc.NavLink("Page2", id='page2', active=False, disabled=False, href="/page2")),
                  dbc.NavItem(dbc.NavLink("Page3", id='page3', active=False, disabled=False, href="/page3")),
                  dbc.DropdownMenu([dbc.DropdownMenuItem("Item 1"), dbc.DropdownMenuItem("Item 2")], label="Dropdown", nav=True)], pills=True)
content = html.Div(id="page-content")
app.layout = html.Div([dcc.Location(id="url"), main, topbar, content])

contents = {}
contents['root'] = html.Div('Root Page')
contents['page1'] = html.Div('Page 1')
contents['page2'] = html.Div('Page 2')
contents['page3'] = html.Div('Page 3')

@app.callback([Output(f"page{i}", "active") for i in range(1, 4)],
              Input("url", "pathname"))
def toggle_active_links(pathname):
    if pathname == "/":
        return True, False, False
    return [pathname == f"/page{i}" for i in range(1, 4)]

@app.callback(Output("page-content", "children"),
              Input("url", "pathname"))
def render_page_content(pathname):
    if pathname == "/" : return contents['root']
    elif pathname == "/page1" : return contents['page1']
    elif pathname == "/page2" : return contents['page2']
    elif pathname == "/page3" : return contents['page3']
    return dbc.Jumbotron([html.H1("404: Not found", className="text-danger"),
                          html.Hr(),
                          html.P(f"The pathname {pathname} was not recognised...")])

if __name__ == '__main__':
    app.run_server(host="127.0.0.1", port='8050', debug=True)
```

</details>

<details><summary>Dash Template - Tabbar</summary>

```python
import dash
import dash_bootstrap_components as dbc
import dash_core_components as dcc
import dash_html_components as html
from dash.dependencies import Input, Output

app = dash.Dash(suppress_callback_exceptions=True, external_stylesheets=[dbc.themes.BOOTSTRAP])
main = html.Div([html.H2(html.A("Ailever", href="/")),
                 html.H6('Promulgate values for a better tomorrow')])
contents = {}
contents['root'] = html.Div('Root Page')
contents['tab1'] = html.Div('Page 1')
contents['tab2'] = html.Div('Page 2')
contents['tab3'] = html.Div('Page 3')
tabbar = dbc.Tabs([dbc.Tab(dbc.Card(dbc.CardBody(contents['tab1'])), label="Tab 1", disabled=False),
                   dbc.Tab(dbc.Card(dbc.CardBody(contents['tab2'])), label="Tab 2", disabled=False),
                   dbc.Tab(dbc.Card(dbc.CardBody(contents['tab3'])), label="Tab 3", disabled=True)])
app.layout = html.Div([dcc.Location(id="url"), main, tabbar])

if __name__ == '__main__':
    app.run_server(host="127.0.0.1", port='8050', debug=True)
```

</details>



<details><summary>Dash Template - Sidebar + Topbar</summary>

```bash
$ python app.py
```
```
- app.py
- assets
```
<br><br><br>
```python
import dash
import dash_bootstrap_components as dbc
import dash_core_components as dcc
import dash_html_components as html
from dash.dependencies import Input, Output
import plotly.express as px

SIDEBAR_STYLE = {}
SIDEBAR_STYLE["position"] = "fixed"
SIDEBAR_STYLE["top"] = 0
SIDEBAR_STYLE["left"] = 0
SIDEBAR_STYLE["bottom"] = 0
SIDEBAR_STYLE["width"] = "16rem"
SIDEBAR_STYLE["padding"] = "2rem 1rem"
SIDEBAR_STYLE["background-color"] = "#f8f9fa"

TOPBAR_STYLE = {}
TOPBAR_STYLE["margin-left"] = "18rem"
TOPBAR_STYLE["margin-right"] = "2rem"
TOPBAR_STYLE["padding"] = "2rem 1rem"

CONTENT_STYLE = {}
CONTENT_STYLE["margin-left"] = "18rem"
CONTENT_STYLE["margin-right"] = "2rem"
CONTENT_STYLE["padding"] = "2rem 1rem"

sidebar = html.Div([html.H2(html.A("Application", href="/"), className="display-4"),
                    html.H6(html.A('- Ailever', href="https://github.com/ailever/ailever/wiki", target="_blank")),
                    html.Hr(),
                    html.P("Promulgate values for a better tomorrow", className="lead"),
                    dbc.Nav([dbc.NavLink("Page 1", href="/page1/1", id="side1"),
                             dbc.NavLink("Page 2", href="/page2/1", id="side2"),
                             dbc.NavLink("Page 3", href="/page3/1", id="side3"),
                             dbc.NavLink("Page 4", href="/page4/1", id="side4")],
                            vertical=True,
                            pills=True)],
                   style=SIDEBAR_STYLE)
topbar = html.Div([dbc.Nav(id='topbar', pills=False),
                   html.Hr(),
                   html.H2(id='topbar-title')], style=TOPBAR_STYLE)
topbars = {}
topbars['root'] = [html.Div()]
topbars['page1'] = [dbc.NavItem(dbc.NavLink("P1,T1", id='side1-top1', active=True, disabled=False, href="/page1/1")),
                    dbc.NavItem(dbc.NavLink("P1,T2", id='side1-top2', active=False, disabled=False, href="/page1/2")),
                    dbc.NavItem(dbc.NavLink("P1,T3", id='side1-top3', active=False, disabled=False, href="/page1/3")),
                    dbc.DropdownMenu([dbc.DropdownMenuItem("Item 1"), dbc.DropdownMenuItem("Item 2")], label="Dropdown", nav=True)]
topbars['page2'] = [dbc.NavItem(dbc.NavLink("P2,T1", id='side2-top1', active=True, disabled=False, href="/page2/1")),
                    dbc.NavItem(dbc.NavLink("P2,T2", id='side2-top2', active=False, disabled=False, href="/page2/2")),
                    dbc.NavItem(dbc.NavLink("P2,T3", id='side2-top3', active=False, disabled=False, href="/page2/3")),
                    dbc.DropdownMenu([dbc.DropdownMenuItem("Item 1"), dbc.DropdownMenuItem("Item 2")], label="Dropdown", nav=True)]
topbars['page3'] = [dbc.NavItem(dbc.NavLink("P3,T1", id='side3-top1', active=True, disabled=False, href="/page3/1")),
                    dbc.NavItem(dbc.NavLink("P3,T2", id='side3-top2', active=False, disabled=False, href="/page3/2")),
                    dbc.NavItem(dbc.NavLink("P3,T3", id='side3-top3', active=False, disabled=False, href="/page3/3")),
                    dbc.DropdownMenu([dbc.DropdownMenuItem("Item 1"), dbc.DropdownMenuItem("Item 2")], label="Dropdown", nav=True)]
topbars['page4'] = [dbc.NavItem(dbc.NavLink("P4,T1", id='side4-top1', active=True, disabled=False, href="/page4/1")),
                    dbc.NavItem(dbc.NavLink("P4,T2", id='side4-top2', active=False, disabled=False, href="/page4/2")),
                    dbc.NavItem(dbc.NavLink("P4,T3", id='side4-top3', active=False, disabled=False, href="/page4/3")),
                    dbc.DropdownMenu([dbc.DropdownMenuItem("Item 1"), dbc.DropdownMenuItem("Item 2")], label="Dropdown", nav=True)]
content = html.Div(id="page-content", style=CONTENT_STYLE)

app = dash.Dash(__name__, suppress_callback_exceptions=True, external_stylesheets=[dbc.themes.BOOTSTRAP])
app.layout = html.Div([dcc.Location(id="url"), sidebar, topbar, content])


##############################################################################################################################################################################################

O = {}
O['P,T,0,0'] = dcc.Markdown("""
## Ailever App materials URL
- [FinanceDataReader](https://github.com/FinanceData/FinanceDataReader/wiki/Users-Guide)
- [Investopedia](https://www.investopedia.com/)
- [Investing](https://www.investing.com/)
""")

page_layouts = {}
page_layouts['/'] = html.Div([dbc.Row([dbc.Col(O['P,T,0,0'], width=12)])])
page_layouts['/page1/1'] = html.Div([dbc.Row([dbc.Col(width=12)])])
page_layouts['/page1/2'] = html.Div([dbc.Row([dbc.Col(width=12)])])
page_layouts['/page1/3'] = html.Div([dbc.Row([dbc.Col(width=12)])])
page_layouts['/page2/1'] = html.Div([dbc.Row([dbc.Col(width=12)])])
page_layouts['/page2/2'] = html.Div([dbc.Row([dbc.Col(width=12)])])
page_layouts['/page2/3'] = html.Div([dbc.Row([dbc.Col(width=12)])])
page_layouts['/page3/1'] = html.Div([dbc.Row([dbc.Col(width=12)])])
page_layouts['/page3/2'] = html.Div([dbc.Row([dbc.Col(width=12)])])
page_layouts['/page3/3'] = html.Div([dbc.Row([dbc.Col(width=12)])])
page_layouts['/page4/1'] = html.Div([dbc.Row([dbc.Col(width=12)])])
page_layouts['/page4/2'] = html.Div([dbc.Row([dbc.Col(width=12)])])
page_layouts['/page4/3'] = html.Div([dbc.Row([dbc.Col(width=12)])])


##############################################################################################################################################################################################


# this callback uses the current pathname to set the active state of the
# corresponding nav link to true, allowing users to tell see page they are on
@app.callback([Output(f"side{i}", "active") for i in range(1,5)],
              Output("topbar", "children"),
              Output("topbar-title", "children"),
              Input("url", "pathname"))
def side_toggle_active_links(pathname):
    if pathname == "/":
        outs = []
        side_toggle = [False]*4
        topbar = topbars['root']
        topbar_title = None
        outs.extend(side_toggle)
        outs.append(topbar)
        outs.append(topbar_title)
        return outs
    outs = []
    side_toggle = [pathname[:6] == f"/page{i}" for i in range(1,5)]
    topbar = topbars[pathname[1:6]]
    topbar_title = f'TITLE {pathname[5:6]}, {pathname[7:8]}'
    outs.extend(side_toggle)
    outs.append(topbar)
    outs.append(topbar_title)
    return outs

@app.callback(Output("page-content", "children"),
              [Input("url", "pathname")])
def render_page_content(pathname):
    if pathname == "/" : return page_layouts['/']
    elif pathname == "/page1/1" : return page_layouts['/page1/1']
    elif pathname == "/page1/2" : return page_layouts['/page1/2']
    elif pathname == "/page1/3" : return page_layouts['/page1/3']
    elif pathname == "/page2/1" : return page_layouts['/page2/1']
    elif pathname == "/page2/2" : return page_layouts['/page2/2']
    elif pathname == "/page2/3" : return page_layouts['/page2/3']
    elif pathname == "/page3/1" : return page_layouts['/page3/1']
    elif pathname == "/page3/2" : return page_layouts['/page3/2']
    elif pathname == "/page3/3" : return page_layouts['/page3/3']
    elif pathname == "/page4/1" : return page_layouts['/page4/1']
    elif pathname == "/page4/2" : return page_layouts['/page4/2']
    elif pathname == "/page4/3" : return page_layouts['/page4/3']
    # If the user tries to reach a different page, return a 404 message
    return dbc.Jumbotron(
        [
            html.H1("404: Not found", className="text-danger"),
            html.Hr(),
            html.P(f"The pathname {pathname} was not recognised..."),
        ]
    )


if __name__ == "__main__":
    app.run_server(host="127.0.0.1", port='8050', debug=True)
```

</details>


<details><summary>Dash Template - Sidebar + Tabbar</summary>

```bash
$ python app.py
```
```
- app.py
- assets
```
<br><br><br>
```python
import dash
import dash_bootstrap_components as dbc
import dash_core_components as dcc
import dash_html_components as html
from dash.dependencies import Input, Output

app = dash.Dash(suppress_callback_exceptions=True, external_stylesheets=[dbc.themes.BOOTSTRAP])

# the style arguments for the sidebar. We use position:fixed and a fixed width
SIDEBAR_STYLE = {}
SIDEBAR_STYLE["position"] = "fixed"
SIDEBAR_STYLE["top"] = 0
SIDEBAR_STYLE["left"] = 0
SIDEBAR_STYLE["bottom"] = 0
SIDEBAR_STYLE["width"] = "16rem"
SIDEBAR_STYLE["padding"] = "2rem 1rem"
SIDEBAR_STYLE["background-color"] = "#f8f9fa"

# the styles for the main content position it to the right of the sidebar and
# add some padding.
CONTENT_STYLE = {}
CONTENT_STYLE["margin-left"] = "18rem"
CONTENT_STYLE["margin-right"] = "2rem"
CONTENT_STYLE["padding"] = "2rem 1rem"

sidebar = html.Div([html.H2(html.A("Ailever", href="/"), className="display-4"),
                    html.Hr(),
                    html.P("Promulgate values for a better tomorrow", className="lead"),
                    dbc.Nav([dbc.NavLink("Page 1", href="/page-1", id="page-1-link"),
                             dbc.NavLink("Page 2", href="/page-2", id="page-2-link"),
                             dbc.NavLink("Page 3", href="/page-3", id="page-3-link")], vertical=True, pills=True)],
                   style=SIDEBAR_STYLE)

content = html.Div(id="page-content", style=CONTENT_STYLE)
app.layout = html.Div([dcc.Location(id="url"), sidebar, content])


contents = {}
contents['page1'] = {}
contents['page2'] = {}
contents['page3'] = {}
contents['page1']['tab1'] = [html.P("This is tab 1!", className="card-text")]
contents['page1']['tab2'] = [html.P("This is tab 2!", className="card-text")]
contents['page1']['tab3'] = [html.P("This is tab 3!", className="card-text")]
contents['page2']['tab1'] = [html.P("This is tab 1!", className="card-text")]
contents['page2']['tab2'] = [html.P("This is tab 2!", className="card-text")]
contents['page2']['tab3'] = [html.P("This is tab 3!", className="card-text")]
contents['page3']['tab1'] = [html.P("This is tab 1!", className="card-text")]
contents['page3']['tab2'] = [html.P("This is tab 2!", className="card-text")]
contents['page3']['tab3'] = [html.P("This is tab 3!", className="card-text")]


page_layouts = {}
page_layouts['/'] = html.P("This is the content of main page!")
page_layouts['/page-1'] = dbc.Tabs([dbc.Tab(dbc.Card(dbc.CardBody(contents['page1']['tab1'])), label="Tab 1", disabled=False),
                                    dbc.Tab(dbc.Card(dbc.CardBody(contents['page1']['tab2'])), label="Tab 2", disabled=False),
                                    dbc.Tab(dbc.Card(dbc.CardBody(contents['page1']['tab3'])), label="Tab 3", disabled=True)])
page_layouts['/page-2'] = dbc.Tabs([dbc.Tab(dbc.Card(dbc.CardBody(contents['page2']['tab1'])), label="Tab 1", disabled=False),
                                    dbc.Tab(dbc.Card(dbc.CardBody(contents['page2']['tab2'])), label="Tab 2", disabled=False),
                                    dbc.Tab(dbc.Card(dbc.CardBody(contents['page2']['tab3'])), label="Tab 3", disabled=True)])
page_layouts['/page-3'] = dbc.Tabs([dbc.Tab(dbc.Card(dbc.CardBody(contents['page3']['tab1'])), label="Tab 1", disabled=False),
                                    dbc.Tab(dbc.Card(dbc.CardBody(contents['page3']['tab2'])), label="Tab 2", disabled=False),
                                    dbc.Tab(dbc.Card(dbc.CardBody(contents['page3']['tab3'])), label="Tab 3", disabled=True)])



# this callback uses the current pathname to set the active state of the
# corresponding nav link to true, allowing users to tell see page they are on
@app.callback([Output(f"page-{i}-link", "active") for i in range(1, 4)],
              Input("url", "pathname"))
def toggle_active_links(pathname):
    if pathname == "/":
        # Treat page 1 as the homepage / index
        return True, False, False
    return [pathname == f"/page-{i}" for i in range(1, 4)]


@app.callback(Output("page-content", "children"),
              Input("url", "pathname"))
def render_page_content(pathname):
    if pathname in ["/"]:
        return page_layouts['/']
    elif pathname in ["/page-1"]:
        return page_layouts['/page-1']
    elif pathname == "/page-2":
        return page_layouts['/page-2']
    elif pathname == "/page-3":
        return page_layouts['/page-3']
    return dbc.Jumbotron([html.H1("404: Not found", className="text-danger"),
                          html.Hr(),
                          html.P(f"The pathname {pathname} was not recognised...")])


if __name__ == '__main__':
    app.run_server(host="127.0.0.1", port='8050', debug=True)
```

</details>






<details><summary>Dash Template - structure5(multiple-url [1])</summary>

```bash
$ python index.py
```
```
- index.py
- app.py
- layouts.py
- callbacks.py
- assets
```
<br><br><br>
`index.py`
```python
import dash_core_components as dcc
import dash_html_components as html
from dash.dependencies import Input, Output

from app import app
from layouts import layout1, layout2
import callbacks

app.layout = html.Div([
    dcc.Location(id='url', refresh=False),
    html.Div(id='page-content')
])

@app.callback(Output('page-content', 'children'),
              Input('url', 'pathname'))
def display_page(pathname):
    if pathname == '/apps/app1':
         return layout1
    elif pathname == '/apps/app2':
         return layout2
    else:
        return '404'

if __name__ == '__main__':
    app.run_server(debug=True)
```
`app.py`
```python
import dash

app = dash.Dash(__name__, suppress_callback_exceptions=True)
server = app.server
```
`layouts.py`
```python
import dash_core_components as dcc
import dash_html_components as html

layout1 = html.Div([
    html.H3('App 1'),
    dcc.Dropdown(
        id='app-1-dropdown',
        options=[
            {'label': 'App 1 - {}'.format(i), 'value': i} for i in [
                'NYC', 'MTL', 'LA'
            ]
        ]
    ),
    html.Div(id='app-1-display-value'),
    dcc.Link('Go to App 2', href='/apps/app2')
])

layout2 = html.Div([
    html.H3('App 2'),
    dcc.Dropdown(
        id='app-2-dropdown',
        options=[
            {'label': 'App 2 - {}'.format(i), 'value': i} for i in [
                'NYC', 'MTL', 'LA'
            ]
        ]
    ),
    html.Div(id='app-2-display-value'),
    dcc.Link('Go to App 1', href='/apps/app1')
])
```
`callbacks.py`
```python
from dash.dependencies import Input, Output

from app import app

@app.callback(
    Output('app-1-display-value', 'children'),
    Input('app-1-dropdown', 'value'))
def display_value(value):
    return 'You have selected "{}"'.format(value)

@app.callback(
    Output('app-2-display-value', 'children'),
    Input('app-2-dropdown', 'value'))
def display_value(value):
    return 'You have selected "{}"'.format(value)
```

</details>


<details><summary>Dash Template - structure6(multiple-url [2])</summary>

```bash
$ python index.py
```
```
- index.py
- app.py
- apps
   |-- __init__.py
   |-- app1.py
   |-- app2.py
- assets
```
<br><br><br>
`index.py`
```python
import dash_core_components as dcc
import dash_html_components as html
from dash.dependencies import Input, Output

from app import app
from apps import app1, app2


@app.callback(Output('page-content', 'children'),
              Input('url', 'pathname'))
def display_page(pathname):
    if pathname == '/apps/app1':
        return app1.layout
    elif pathname == '/apps/app2':
        return app2.layout
    else:
        return app.layout

if __name__ == '__main__':
    app.run_server(debug=True)
```
`app.py`
```python
import dash

app = dash.Dash(__name__, suppress_callback_exceptions=True)
server = app.server

app.layout = html.Div([
    dcc.Location(id='url', refresh=False),
    html.Div(id='page-content')
])
```
`apps/__init__.py`
```python
```
`apps/app1.py`
```python
import dash_core_components as dcc
import dash_html_components as html
from dash.dependencies import Input, Output

from app import app

layout = html.Div([
    html.H3('App 1'),
    dcc.Dropdown(
        id='app-1-dropdown',
        options=[
            {'label': 'App 1 - {}'.format(i), 'value': i} for i in [
                'NYC', 'MTL', 'LA'
            ]
        ]
    ),
    html.Div(id='app-1-display-value'),
    dcc.Link('Go to App 2', href='/apps/app2')
])


@app.callback(
    Output('app-1-display-value', 'children'),
    Input('app-1-dropdown', 'value'))
def display_value(value):
    return 'You have selected "{}"'.format(value)
```
`apps/app2.py`
```python
import dash_core_components as dcc
import dash_html_components as html
from dash.dependencies import Input, Output

from app import app

layout = html.Div([
    html.H3('App 2'),
    dcc.Dropdown(
        id='app-1-dropdown',
        options=[
            {'label': 'App 1 - {}'.format(i), 'value': i} for i in [
                'NYC', 'MTL', 'LA'
            ]
        ]
    ),
    html.Div(id='app-2-display-value'),
    dcc.Link('Go to App 1', href='/apps/app1')
])


@app.callback(
    Output('app-2-display-value', 'children'),
    Input('app-2-dropdown', 'value'))
def display_value(value):
    return 'You have selected "{}"'.format(value)
```


</details>

<br><br><br>

***


<!-- ---------------------------------------------------------------------------------------------------------------------------- -->
# [visualization]

<details><summary>matplotlib : multiple axes</summary>

```python
import statsmodels.api as sm
import matplotlib.pyplot as plt

data = sm.datasets.macrodata.load_pandas().data.set_index('year')
_, axes = plt.subplots(len(data.columns), figsize=(10,20))

for i, ax in enumerate(axes.flatten()):
    ax.plot(data[data.columns[i]])
    ax.set_title(data.columns[i])
plt.tight_layout()
```

</details>


<details><summary>matplotlib : direction field</summary>

```python
#%%
import numpy as np
import matplotlib.pyplot as plt
import sympy

#%%
x = sympy.symbols("x")
y = sympy.Function("y")
f = y(x)**2 + x
f = sympy.lambdify((x, y(x)), f)

grid_x = np.linspace(-5, 5, 20)
grid_y = np.linspace(-5, 5, 20) 

dx = grid_x[1] - grid_x[0]
dy = grid_y[1] - grid_y[0]


for x in grid_x:
    for y in grid_y:
        # df/dx = f(x,y)
        # vector field : x*[x_unit_vector] + f(x,y)*[y_unit_vector]
        Dy = f(x, y) * dx
        cos_t = dx / (np.sqrt(dx**2 + Dy**2))
        sin_t = Dy / (np.sqrt(dx**2 + Dy**2))
        
        Dx = dx*cos_t
        Dy = dy*sin_t
        plt.plot([x-Dx/2, x+Dx/2], [y-Dy/2, y+Dy/2], 'b', lw=0.5)

```

</details>

<details><summary>matplotlib : 3d plot</summary>

```python
import numpy as np
import matplotlib.pyplot as plt
from mpl_toolkits.mplot3d import Axes3D

x, y = np.mgrid[-3:3:100j, -5:5:100j]
F = lambda x,y : np.exp(-x**2-y**2)

fig = plt.figure()
axes = fig.add_subplot(111, projection='3d')
axes.plot_surface(x,y, F(x,y))
plt.show()
```

</details>

<details><summary>matplotlib : animate one figure with IPython.display</summary>

```python
import numpy as np
import matplotlib.pyplot as plt
from IPython import display

for _ in range(10):
    plt.clf()
    plt.plot(np.random.normal(size=1000))
    plt.ylim(-3,3)
    plt.grid()
    display.display(plt.gcf())
    display.clear_output(wait=True)
```

</details>

<details><summary>matplotlib : animate multiple figure with IPython.display</summary>

```python
import numpy as np
import matplotlib.pyplot as plt
from IPython import display

_, axes = plt.subplots(2,1)
for _ in range(10):
    axes[0].clear()
    axes[1].clear()
    axes[0].plot(np.random.normal(0,1, size=100))
    axes[1].plot(np.random.normal(0,1, size=100))
    display.display(plt.gcf())
    display.clear_output(wait=True)
```

</details>

<details><summary>matplotlib : trajectory-2d with IPython.display</summary>

```python
import numpy as np
import matplotlib.pyplot as plt
from IPython import display

x = np.arange(-10,11)
y = lambda x : x**2

for i in x:
    plt.clf()
    plt.plot(x, y(x))
    plt.plot(i, y(i), marker='o')
    plt.xlim(-12,12)
    plt.ylim(-1,120)
    plt.grid(True)
    display.display(plt.gcf())
    display.clear_output(wait=True)
```

</details>


<details><summary>matplotlib : trajectory-3d with IPython.display</summary>

```python
import numpy as np
import matplotlib.pyplot as plt
from mpl_toolkits.mplot3d import Axes3D

x, y = np.mgrid[-3:3:30j, -5:5:30j]
F = lambda x,y : np.exp(-x**2-y**2)

fig = plt.figure()
axes = fig.add_subplot(111, projection='3d')

for i in x:
    axes.clear()
    axes.plot_surface(x,y, F(x,y), alpha=0.87)
    axes.plot(i, i, F(i,i)+0.01, marker='*', c='r')
    axes.set_xlim(-3,3)
    axes.set_ylim(-5,5)
    plt.grid(True)
    display.display(plt.gcf())
    display.clear_output(wait=True)
```

</details>

<details><summary>matplotlib : UI Interface for one figure with ipywidgets</summary>

```python
import numpy as np
import matplotlib.pyplot as plt
from ipywidgets import interact

@interact(x=(-10,10,1))
def f(x):
    plt.plot(np.arange(0,10), x*np.arange(0,10))
```

</details>

<details><summary>matplotlib : UI Interface for multiple figure with ipywidgets</summary>

```python
import numpy as np
import matplotlib.pyplot as plt
from ipywidgets import interact

@interact(x=(-10,10,1))
def f(x):
    _, axes = plt.subplots(2,1, figsize=(10,8))
    axes[0].plot(np.arange(0,10), x*np.arange(0,10))
    axes[1].plot(np.arange(0,10), np.arange(0,10)**abs(x))
    axes[0].set_ylim([-20,20])
    axes[1].set_ylim([-20,20])
```

</details>

<details><summary>matplotlib : UI Interface for trajectory with ipywidgets</summary>

```python
import numpy as np
import matplotlib.pyplot as plt
from ipywidgets import interact

x = np.arange(-10,11)
y = lambda x : x**2

@interact(i=(-10,10,1))
def f(i):
    plt.plot(x, y(x))
    plt.plot(i, y(i), marker='o')
```

</details>



<details><summary>dash : Card Grid</summary>

![image](https://user-images.githubusercontent.com/52376448/103294757-cf811f00-4a35-11eb-8058-5e41181a8609.png)

```python
import dash
import dash_bootstrap_components as dbc
import dash_core_components as dcc
import dash_html_components as html

app = dash.Dash(suppress_callback_exceptions=True, external_stylesheets=[dbc.themes.BOOTSTRAP])

cardsets = {}
for r in range(1,6):
    for c in range(1,3):
        cardsets[f"row{r}-col{c}"] = dbc.Card([dbc.CardBody(dcc.Graph(id=f'P1T2-graph-{r}-{c}')),
                                               dbc.CardFooter(dbc.InputGroup([dbc.InputGroupAddon(dbc.Button('Submit'),
                                                                                                  addon_type='prepend'),
                                                                              dbc.Select(id=f'P1T2-s_name-{r}-{c}',
                                                                                         options=[{'label':x, 'value': x} for x in range(10)])]))])

app.layout = html.Div([dbc.Row([dbc.Col(cardsets['row1-col1'], width=6),
                                dbc.Col(cardsets['row1-col2'], width=6)]),
                       html.Br(),
                       dbc.Row([dbc.Col(cardsets['row2-col1'], width=6),
                                dbc.Col(cardsets['row2-col2'], width=6)]),
                       html.Br(),
                       dbc.Row([dbc.Col(cardsets['row3-col1'], width=6),
                                dbc.Col(cardsets['row3-col2'], width=6)]),
                       html.Br(),
                       dbc.Row([dbc.Col(cardsets['row4-col1'], width=6),
                                dbc.Col(cardsets['row4-col2'], width=6)]),
                       html.Br(),
                       dbc.Row([dbc.Col(cardsets['row5-col1'], width=6),
                                dbc.Col(cardsets['row5-col2'], width=6)])])


if __name__ == '__main__':
    app.run_server(host="127.0.0.1", port='8050', debug=True)
```

</details>



<details><summary>plotly : subplots</summary>

```python
import plotly.graph_objects as go
from plotly.subplots import make_subplots

# create
fig = make_subplots(rows=2, cols=2, subplot_titles=['P11','P12','P21', 'P22'])
fig.add_trace(go.Scatter(x=[1,2], y=[2,1]), row=1, col=1)
fig.add_trace(go.Scatter(x=[2,3], y=[2,1]), row=1, col=2)
fig.add_trace(go.Scatter(x=[3,4], y=[2,1]), row=2, col=1)
fig.add_trace(go.Scatter(x=[4,5], y=[2,1]), row=2, col=2)

# update : title
fig['layout']['annotations'][0]['text'] = 'Fig11'
fig['layout']['annotations'][1]['text'] = 'Fig12'
fig['layout']['annotations'][2]['text'] = 'Fig21'
fig['layout']['annotations'][3]['text'] = 'Fig22'

# update : data
fig.data[0].y = (1,1)
fig.data[1].y = (2,2)
fig.data[2].y = (3,3)
fig.data[3].y = (4,4)

fig.show()
```

</details>


<details><summary>plotly : Parallel Coordinates Chart</summary>

```python
import plotly.graph_objects as go

p = {'values':[0,1,2,3,4]}
q = {'values':[5,6,5,6,7]}
r = {'values':[3,3,4,6,5]}
s = {'values':[5,1,2,3,4]}
fig = go.Figure(data=go.Parcoords(dimensions=[p,q,r,s]))
fig.show()
```

</details>



<br><br><br>

***


