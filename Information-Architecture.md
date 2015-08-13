The web app is broken down into four components: the market engine, the Are.na CMS, the middleware, and the frontend.

## Market Engine
The Market Engine is the algorithmic kernel that determines market prices for each futures contract. It stores the entire order book–a list of all trades–and tracks the price of each contract and its current bid-ask spread. It's API inputs trades (buy and sell of a specific contract at a specific strike price) and outputs contract quotes and price histories.

## Are.na CMS
[Are.na](https://www.are.na) is used as a CMS to store the futures contracts, the information feed, and the connections between the two. Each contract will take the form of an Are.na channel; the information will be parceled into Are.na blocks. Advisers will create the information feed and connect them to the contracts to which they think they correspond as a prompt for investors to connect them to their trades in and out of the contract. Investors can also create information blocks specific to each transaction, or simply create connections between existing information blocks and their transactions.

## Middleware
The Middleware connects the Are.na CMS and the Market Engine to the frontend. It stores the user information, including the current portfolio holdings for each. It also provides the controllers for executing trades by connecting the information in the Are.na CMS with the Market Engine dynamics, and for producing the views for the frontend.

## Frontend
The Frontend provides a series of view modules that can be composed into displays for general public online viewers, logged in online users, and the Åzone Terminal installations.