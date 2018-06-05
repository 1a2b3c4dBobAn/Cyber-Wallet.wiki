# Cyber-Wallet Routes

## Frontend Routes

* /login
* /signup
* / - homepage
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

### fills

* GET /api/fills - gets entire orderbook
* GET /api/fills/:fill_id - gets a single order
* POST /api/fills - places a new order
