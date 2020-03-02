## Users API

`POST: /api/Register`

Create a new User with a username and password in JSON body like such:
> {
> "username": "trader1",
> "password": "test12345"
> }


`POST: /api/Login`

Login with the same input you provided during the Register call, you will receive a JSON response with your access token as such:

> {
>     "id": 9,
>     "userID": 10,
>     "token": "TOKEN_HERE"
> }

## Quotes API

`GET: /api/Quotes/LatestPrice/{Symbol}`

Retrieve the latest bid or quote price for a equity or ETF, for example to get the latest price for Apple stock it would be GET /api/Quotes/LatestPrice/AAPL. You will receive a response with the symbol name, price, timestamp, and source:

> {
>     "symbol": "AAPL",
>     "price": 273.36,
>     "timestamp": "2020-03-01T21:44:39.5219259-06:00",
>     "source": "Alpha Vantage Global Quote"
> }

### IMPORTANT NOTE

Two data providers are used to deliver quote data that is used both for displaying equity and ETF data and also for executing trades. The best bid price offered on IEX is used as the first preference for a quote, falling back to Alpha Vantage's Global Quote in the event that IEX TOPS data is unavailable. Due to the variation in data that is being pulled in from the two sources, you may see fluctuations in accuracy compared to real-time pricing.

## Trading API
`POST: /api/Trade/Execute`

Execute trades (BUYs and SELLs) for a specific equity or ETF for your account
You'll need to provide order input in the body of the request like so:
> {
> 	"Token": "YOUR_TOKEN_HERE",
> 	"Symbol": "SLYG",
> 	"Quantity": 10,
>         "Type": "BUY"
> }

On successful order, you will receive a response like so:
> {
>     "id": 8,
>     "symbol": "SLYG",
>     "type": "BUY",
>     "price": 57.81,
>     "quantity": 10,
>     "date": "2020-03-01T21:31:30.1444081-06:00",
>     "transactionID": "TRANSACTION_ID_HERE"
> }

## Account API

`POST: /api/Account/Positions`
Get all positions for an account. Provide the token in the request body:
> {
> 	"Token": "YOUR_TOKEN_HERE"
> }

You will receive a list of positions in the response:
> [
>     {
>         "id": 3,
>         "accountId": 4,
>         "orderId": 4,
>         "value": 3240.2,
>         "symbol": "MSFT",
>         "quantity": 20
>     },
>     {
>         "id": 5,
>         "accountId": 4,
>         "orderId": 8,
>         "value": 578.1,
>         "symbol": "SLYG",
>         "quantity": 10
>     }
> ]

`POST: /api/Account/Summary`

Get an summary for an account including balance, values, and number of positions held. Provide the token in the same input body format used in the Positions API. You will get a response like such:
> {
>     "accountId": 4,
>     "accountBalance": 987475.2900000002,
>     "totalInvestedValue": 3818.2999999999997,
>     "totalCurrentValue": 578.1,
>     "investmentGainOrLoss": -3240.2,
>     "numberOfPositions": 2
> }



