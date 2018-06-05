# Cyber-Wallet Routes

## Frontend Routes

* /login
* /signup
* / - homepage
* / users/:userId - user dashboard
* /stocks/ :stockSymbol - stock show

## Frontend Routes

### users

* POST /api/users - sign up

### sessions

* POST /api/session sign up or login
* DELETE /api/session

### assests
* GET /api/assets/:id -- returns a single asset
* GET /api/assets/search?&query=query_val -- searches assets

### watchlists

* GET /api/watchlists/:watchlist_id - gets a user's watchlist
* DELETE /api/watchlists/:watchlist_id - removes an asset from watchlist
* POST /api/watchlists/:watchlist_id - adds an asset to watchlist

### portfolios
* GET /api/portfolios/:portfolio_id - gets a user's portfolio
* PATCH /api/portfolios/:portfolio_id - updates a user's portfolio

### fills

* GET /api/fills - gets entire orderbook
* GET /api/fills/:fill_id - gets a single order
* POST /api/fills - places a new order
