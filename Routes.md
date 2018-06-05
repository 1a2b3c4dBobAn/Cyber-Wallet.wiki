# Cyber-Wallet Routes

## Frontend Routes

* /login
* /signup
* / -- homepage
* /assests/ :assetSymbol -- stock show

## Backend Routes

### users

* POST /api/users -- sign up

### sessions

* POST /api/session sign up or login
* DELETE /api/session

### assets
* GET /api/assets/:id -- returns a single asset
* GET /api/assets/search?&query=query_val -- searches assets

### watchlists
* GET /api/users/:id/watchlists -- returns the watchlist of a single user
* PATCH /api/users/:id/watchlists -- modifies the watchlist of a single user

### portfolios
* GET /api/users/:id/portfolios -- returns the portfolio of a single user
* PATCH /api/users/:id/portfolios -- modifies the portfolio of a single user

### fills
* GET /api/users/:id/fills - gets entire orderbook
* POST /api/users/:id/fills - add new fills