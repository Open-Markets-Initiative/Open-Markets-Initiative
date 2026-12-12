## BitnomialExchange Pricefeed: Bitnomial Btp Pricefeed

Bitnomial Exchange's binary market data over a Btp Tcp connection: incremental price level and trade updates as needed, block trades, market state updates, and a snapshot of the top 10 levels of each side of each book every 10 seconds. From protocol version 4 a session may narrow the products it receives with subscription requests and list the products available.

### Overview

The pricefeed sends incremental level and trade updates as needed and book snapshots every 10 seconds. A level update is the current quantity at a price, a cleared level a zero quantity; trade updates from a match are sent before the level updates they cause, and a customer mutates the book from the level updates alone.

Only the top 10 levels on each side are generated. No level update is sent for a level out of that scope, so a snapshot may omit an order still on the book; when the level comes back into scope its updates resume.

A market state Close destroys the book; Open and Halt do not alter it. A market state update alone is not enough to construct the book.

### Transport

A Btp connection logged in with a provisioned connection id; every session starts subscribed to all products. A customer connecting intra-day ignores level updates for a product until its next book snapshot.

### Key Characteristics

- **Price level market data** - Level updates and top 10 book snapshots per product
- **Trades and block trades** - Trades with the taker side, and block trades that do not interact with the book
- **Periodic snapshots** - Book snapshots every 10 seconds
- **Product subscriptions** - From version 4, per session product filtering and product listing

