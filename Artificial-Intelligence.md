<details><summary>Artificial Intelligence</summary>

```python
```

</details>


<!-- ---------------------------------------------------------------------------------------------------------------------------- -->
<!-- ---------------------------------------------------------------------------------------------------------------------------- -->
# [Natural Language Processing]



<!-- ---------------------------------------------------------------------------------------------------------------------------- -->
<!-- ---------------------------------------------------------------------------------------------------------------------------- -->
# [Computer Vision]



<!-- ---------------------------------------------------------------------------------------------------------------------------- -->
<!-- ---------------------------------------------------------------------------------------------------------------------------- -->
# [Financial Engineering]
[krx](http://marketdata.krx.co.kr/main/main.jsp)|

<details><summary>Korean Stock Item : From KRX Crawling</summary>

[URL](http://marketdata.krx.co.kr/mdi#document=040201)
```python
```

</details>




<details><summary>Korean Stock Real-Time Price : From KRX API</summary>

[URL](https://kasp.krx.co.kr/contents/02/02010000/ASP02010000.jsp)
- 실시간시세(국문) : `http://asp1.krx.co.kr/servlet/krx.asp.XMLSise?code=단축종목코드`
- 실시간시세(영문) : `http://asp1.krx.co.kr/servlet/krx.asp.XMLSiseEng?code=단축종목코드`
- 공시정보(국,영문) : `http://asp1.krx.co.kr/servlet/krx.asp.DisList4MainServlet?code=단축코드&gubun=K (K:국문/E:영문)`
- 텍스트 : `http://asp1.krx.co.kr/servlet/krx.asp.XMLText?code=단축종목코드`
```python
from urllib.parse import urlencode, quote_plus
from urllib.request import urlopen, Request
import xmltodict, json
import pandas as pd

code = '035420'
url = f"http://asp1.krx.co.kr/servlet/krx.asp.XMLSise?code={code}"
request = Request(url)
request.get_method = lambda: 'GET'
response = urlopen(request).read().decode('utf-8')
stock = json.loads(json.dumps(xmltodict.parse(response[1:-1])))

stock['stockprice']['@querytime']
stock['stockprice']['TBL_DailyStock']
stock['stockprice']['TBL_AskPrice']
stock['stockprice']['TBL_StockInfo']
stock['stockprice']['TBL_Hoga']
stock['stockprice']['TBL_TimeConclude']
stock['stockprice']['stockInfo']
```

</details>


<details><summary>Korean Stock Real-Time Price (with saving .csv file) : From KRX API</summary>

```python
from urllib.request import urlopen, Request
import xmltodict, json, os
import pandas as pd

code = '035420'
url = f"http://asp1.krx.co.kr/servlet/krx.asp.XMLSise?code={code}"
request = Request(url)
request.get_method = lambda: 'GET'
response = urlopen(request).read().decode('utf-8')
stock = json.loads(json.dumps(xmltodict.parse(response[1:-1])))

if os.path.isfile(f'{code}.csv'):
    df = pd.read_csv(f'{code}.csv', thousands = ',').drop('Unnamed: 0', axis=1)
    realtime = pd.DataFrame(data={'date':[stock['stockprice']['@querytime']], 'price':[stock['stockprice']['TBL_StockInfo']['@CurJuka']]})
    df.append(realtime).to_csv(f'{code}.csv')
else:
    pd.DataFrame(data={'date':[stock['stockprice']['@querytime']], 'price':[stock['stockprice']['TBL_StockInfo']['@CurJuka']]}).to_csv(f'{code}.csv')
```

</details>


<details><summary>Korean Stock Dataset : From FinanceDataReader</summary>

```python
import matplotlib.pyplot as plt
import numpy as np
import FinanceDataReader as fdr
import pandas as pd
import seaborn as sns

stock_list = fdr.StockListing('KRX')
stock_list = stock_list.set_index('Name')
symbol = stock_list[stock_list.index == '삼성전자'].Symbol.values.squeeze()
_, axes = plt.subplots(6,1, figsize=(13,20))

stock = fdr.DataReader(str(symbol), start='2020-01-01')['Close']
stock.plot(ax=axes[0])
stock.diff().plot(ax=axes[1])
sns.distplot(stock.diff(), kde=True, ax=axes[2])
pd.plotting.lag_plot(stock.diff(), lag=5, ax=axes[3])
pd.plotting.autocorrelation_plot(stock.diff().dropna(), ax=axes[4])
stock.cumsum().plot(ax=axes[5])
plt.tight_layout()

axes[0].grid(True)
axes[1].grid(True)
axes[2].grid(True)
axes[3].grid(True)
axes[4].grid(True)
axes[5].grid(True)
```

</details>





<details><summary>Time Series Analysis For Stock Price</summary>

```
- index.py
- app.py
- apps
   |-- __init__.py
   |-- app1.py
   |-- app2.py
```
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
    if pathname == '/apps':
        return app.layout
    elif pathname == '/apps/app1':
        return app1.layout
    elif pathname == '/apps/app2':
        return app2.layout
    else:
        return '404'

if __name__ == '__main__':
    app.run_server(debug=True)
```
`app.py`
```python
import dash
import dash_core_components as dcc
import dash_html_components as html
import dash_bootstrap_components as dbc
from dash.dependencies import Input, Output
import plotly.express as px
import plotly.graph_objects as go
import pandas as pd
import FinanceDataReader as fdr
from datetime import date

app = dash.Dash(__name__,
                external_stylesheets=[dbc.themes.BOOTSTRAP],
                suppress_callback_exceptions=True)
server = app.server

today = date.today()
df = fdr.StockListing('KRX')
init_name = '삼성전자'
init_frame = df[df.Name==init_name]

app.layout = html.Div([
    dcc.Dropdown(
        id="ticker",
        options=[{"label": x, "value": x} for x in df.Name],
        value=init_name,
        clearable=False,
    ),
    html.Hr(),
    dcc.Markdown('''
    ## Stock Price
    '''),
    dcc.RadioItems(
        id="price_type",
        options=[
            {'label': 'Open', 'value':'Open'},
            {'label': 'Close', 'value':'Close'},
            {'label': 'High', 'value':'High'},
            {'label': 'Low', 'value':'Low'}
        ],
        value='Close'
    ),  
    dcc.RadioItems(
        id="difference",
        options=[
            {'label': 'Diff-0', 'value':'default'},
            {'label': 'Diff-1', 'value':'1'},
            {'label': 'Diff-2', 'value':'2'}
        ],
        value='default'
    ),  
    dcc.RadioItems(
        id="plot-type",
        options=[
            {'label': 'Line', 'value':'default'},
            {'label': 'Scatter', 'value':'S'},
            {'label': 'Candlestick', 'value':'C'}
        ],
        value='default'
    ),  
    dcc.RadioItems(
        id="zoom",
        options=[
            {'label': 'Zoom', 'value':'default'},
            {'label': 'Rectangular Zoom', 'value':'RZ'}
        ],
        value='default'
    ),  
    dcc.Graph(id="time-series-chart"),
    dcc.DatePickerSingle(
        id='purchase-date',
        date=today
    ),
    dcc.DatePickerSingle(
        id='sale-date',
        date=today
    ),
    dcc.Input(
        id='volume',
        placeholder='Enter a volume...',
        type='number',
        value=1
    ),
    html.Div(
        0,
        id='profit'
    ),
    html.Hr(),
    dcc.Markdown('''
    ## Histogram
    '''),
    dcc.RadioItems(
        id="histo-price_type",
        options=[
            {'label': 'Open', 'value':'Open'},
            {'label': 'Close', 'value':'Close'},
            {'label': 'High', 'value':'High'},
            {'label': 'Low', 'value':'Low'}
        ],
        value='Close'
    ),  
    dcc.RadioItems(
        id="histo-difference",
        options=[
            {'label': 'Diff-0', 'value':'default'},
            {'label': 'Diff-1', 'value':'1'},
            {'label': 'Diff-2', 'value':'2'}
        ],
        value='default'
    ),  
    dcc.Graph(id="histogram"),
    html.Table([
        html.Tr([html.Td('Symbol'),
                 html.Td('Market'),
                 html.Td('Name'),
                 html.Td('Sector'),
                 html.Td('Industry'),
                 html.Td('ListingDate'),
                 html.Td('SettleMonth'),
                 html.Td('Representative'),
                 html.Td('HomePage'),
                 html.Td('Region')]),
        html.Tr([html.Td(id='Symbol'),
                 html.Td(id='Market'),
                 html.Td(id='Name'),
                 html.Td(id='Sector'),
                 html.Td(id='Industry'),
                 html.Td(id='ListingDate'),
                 html.Td(id='SettleMonth'),
                 html.Td(id='Representative'),
                 html.Td(id='HomePage'),
                 html.Td(id='Region')]),
    ]),

    

])

click_events = []

@app.callback(
    Output("time-series-chart", "figure"),
    Output("profit", "children"),
    Output("histogram", "figure"),
    Output("Symbol", "children"),
    Output("Market", "children"),
    Output("Name", "children"),
    Output("Sector", "children"),
    Output("Industry", "children"),
    Output("ListingDate", "children"),
    Output("SettleMonth", "children"),
    Output("Representative", "children"),
    Output("HomePage", "children"),
    Output("Region", "children"),
    Input("ticker", "value"),
    Input("price_type", "value"),
    Input("difference", "value"),
    Input("plot-type", "value"),
    Input("zoom", "value"),
    Input('time-series-chart', 'clickData'),
    Input("purchase-date", "date"),
    Input("sale-date", "date"),
    Input("volume", "value"),
    Input("histo-price_type", "value"),
    Input("histo-difference", "value"))
def display_time_series(ticker,
                        price_type,
                        diff,
                        plot_type,
                        zoom,
                        click,
                        purchase,
                        sale,
                        volume,
                        histo_price_type,
                        histo_diff):
    stock_info = df[df.Name==ticker]
    symbol = stock_info.Symbol.values[0]

    price = fdr.DataReader(symbol)

    if diff == '1':
        stock_df = price.diff()
        if plot_type == 'S':
            fig1 = px.scatter(stock_df[price_type])
        elif plot_type == 'C':
            fig1 = go.Figure(data=[go.Candlestick(x=stock_df.index,
                             open=stock_df['Open'],
                             high=stock_df['High'],
                             low=stock_df['Low'],
                             close=stock_df['Close'])]) 
        else:
            fig1 = px.line(stock_df.reset_index(), x='Date', y=price_type)
    elif diff == '2':
        stock_df = price.diff().diff()
        if plot_type == 'S':
            fig1 = px.scatter(stock_df[price_type])
        elif plot_type == 'C':
            fig1 = go.Figure(data=[go.Candlestick(x=stock_df.index,
                             open=stock_df['Open'],
                             high=stock_df['High'],
                             low=stock_df['Low'],
                             close=stock_df['Close'])]) 
        else:
            fig1 = px.line(stock_df.reset_index(), x='Date', y=price_type)
    else:
        stock_df = price
        if plot_type == 'S':
            fig1 = px.scatter(stock_df[price_type])
        elif plot_type == 'C':
            fig1 = go.Figure(data=[go.Candlestick(x=stock_df.index,
                             open=stock_df['Open'],
                             high=stock_df['High'],
                             low=stock_df['Low'],
                             close=stock_df['Close'])]) 
        else:
            fig1 = px.line(stock_df.reset_index(), x='Date', y=price_type)

    Profit = price[price_type]
    sale_price = Profit[Profit.index==f'{sale[:10]}'].values
    purchase_price = Profit[Profit.index==f'{purchase[:10]}'].values
    profit = volume*(sale_price - purchase_price)
    profit = 'PROFIT : '+str(profit) + f'        | BUY:{purchase_price} , SELL:{sale_price}'

    try:
        global click_events
        x = click['points'][0]['x']
        y = click['points'][0]['y']
        click_events.append([x, y])
        if len(click_events) == 2:
            profit = volume*(click_events[1][1] - click_events[0][1])
            profit = 'PROFIT : '+str(profit) + f'        | BUY:{click_events[0][1]}({click_events[0][0]}) , SELL:{click_events[1][1]}({click_events[1][0]})'
            click_events = []
    except:
        pass

    if zoom == 'RZ':
        fig1.update_xaxes(rangeslider_visible=True)

    if histo_diff == '1':
        fig2 = px.histogram(price[histo_price_type].diff())
    elif histo_diff == '2':
        fig2 = px.histogram(price[histo_price_type].diff().diff())
    else:
        fig2 = px.histogram(price[histo_price_type])

    return fig1, profit, fig2, stock_info['Symbol'], stock_info['Market'], stock_info['Name'], stock_info['Sector'], stock_info['Industry'], stock_info['ListingDate'], stock_info['SettleMonth'], stock_info['Representative'], stock_info['HomePage'], stock_info['Region']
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

