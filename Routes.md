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
* GET /api/assets/search?query=query_val -- searches assets

### portfolio
* GET /api/portfolio - add new fill

### watchlist
* GET /api/watchlist_items - add new fill

### fills
* POST /api/fills - add new fill