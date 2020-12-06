<details><summary>Finance Engineering</summary>

```python
```

</details>


<!-- ---------------------------------------------------------------------------------------------------------------------------- -->
## [preprocessing]


<!-- ---------------------------------------------------------------------------------------------------------------------------- -->
## [analysis]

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
import pandas as pd
import FinanceDataReader as fdr

app = dash.Dash(__name__,
                external_stylesheets=[dbc.themes.BOOTSTRAP],
                suppress_callback_exceptions=True)
server = app.server

df = px.data.stocks()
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
            {'label': 'Scatter', 'value':'S'}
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

@app.callback(
    Output("time-series-chart", "figure"),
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
    Input("histo-price_type", "value"),
    Input("histo-difference", "value"))
def display_time_series(ticker, price_type, diff, plot_type, zoom, histo_price_type, histo_diff):
    stock_info = df[df.Name==ticker]
    symbol = stock_info.Symbol.values[0]

    price = fdr.DataReader(symbol)

    if diff == '1':
        if plot_type == 'S':
            fig1 = px.scatter(price[price_type].diff())
        else:
            fig1 = px.line(price[price_type].diff())
    elif diff == '2':
        if plot_type == 'S':
            fig1 = px.scatter(price[price_type].diff().diff())
        else:
            fig1 = px.line(price[price_type].diff().diff())
    else:
        if plot_type == 'S':
            fig1 = px.scatter(price[price_type])
        else:
            fig1 = px.line(price[price_type])

    if zoom == 'RZ':
        fig1.update_xaxes(rangeslider_visible=True)

    if histo_diff == '1':
        fig2 = px.histogram(price[histo_price_type].diff())
    elif histo_diff == '2':
        fig2 = px.histogram(price[histo_price_type].diff().diff())
    else:
        fig2 = px.histogram(price[histo_price_type])

    return fig1, fig2, stock_info['Symbol'], stock_info['Market'], stock_info['Name'], stock_info['Sector'], stock_info['Industry'], stock_info['ListingDate'], stock_info['SettleMonth'], stock_info['Representative'], stock_info['HomePage'], stock_info['Region']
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


<!-- ---------------------------------------------------------------------------------------------------------------------------- -->
## [strategy]

