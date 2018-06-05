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
* GET /api/users/:userId/watchlists -- returns the watchlists of a single user

### portfolios
* GET /api/users/:userId/portfolios -- returns the watchlists of a single user

### fills
* GET /api/fills - gets entire orderbook