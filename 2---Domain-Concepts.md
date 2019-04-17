The application can be broken down into the below separate areas of functionality

# Instruments
We shall use 'instrument' to represent the generic name for a financial product such as a 'stock'.  Typically, a stock is traded (listed) on one (or more) exchanges who can provide data on that instrument as well as pricing information.

Information on stocks can typically be obtained from 3rd party market providers, but for the purpose of this project, we shall to keep things simple limit the universe of available stocks to a locally stored list.

# Market Pricing
We would need to display updated prices for each instrument (stock) shown to the user.... 

Although we would want to eventually retrieve real free market price feed from a provider like [Quandl](https://www.quandl.com/data/FSE-Frankfurt-Stock-Exchange) it may be faster to start with a simplistic approach of generate fake prices using an algorithm that can produce random (but realistic looking) prices for each stock using an algorithm such as [this one](https://stackoverflow.com/questions/8597731/are-there-known-techniques-to-generate-realistic-looking-fake-stock-data):

# Order Execution
A buy (or sell) action that the user initiates is referred to as an **Order**.   Typically this would contain the stock identifier (symbol), the quantity, and the price at which the person would like to buy or sell.  This order would then be submitted to the market for execution.  

There are many types of orders but in our case we shall support only MARKET ORDERS.   A MARKET ORDER refers to a request to trade at the current market price whatever that may be.   

In the real world, this would be an electronic exchange where the buy and sell orders from many customers get matched for execution in real-time.  In our project this will be a simplistic implementation simply confirms the trade after introducing a bit of time delay.  

Note: In reality orders would also pass through an intermediary broker, and would incur various execution and exchange fees which are being ignored in our demo project. 

# Trade Book
When an order is confirmed, it is put in a trade book which records it as a 'filled' (i.e. confirmed) order.  This entry will be the basis for a large number of accounting related reports which indicate to the portfolio manager, the current held position, any profit or loss realized etc.

# Portfolio
Each trade is typically allocated (assigned) to a particular portfolio (which is the 'bucket' that holds the investments).  The portfolio entity typically has a lot of meta data that describes any restrictions to various instruments, or limits on the positions that can be held etc.