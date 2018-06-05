
# Cyber-Wallet Schema Information

## users
| column name | data type | details |
| ------------- | ------------- |------------- |
| id          | integer   | not null, primary key  |
| username  | string  |not null, indexed, unique  |
| email  | string  |not null, unique  |
| buying_power  | integer  | not_null  |
| password_digest  | string  | not_null |
| session_token  | string  | not_null, index, unique |

## watchlists
| column name | data type | details |
| ------------- | ------------- |------------- |
| id          | integer   | not null, primary key  |
| user_id  | integer  | not null, foreign key (references users), indexed  |

## watchlistItems
| column name | data type | details |
| ------------- | ------------- |------------- |
| id          | integer   | not null, primary key  |
| asset_id  | integer  | not null, foreign key (references assets), indexed  |
| watchlist_id  | integer  | not null, foreign key (references watchlists), indexed  |


## portfolios
| column name | data type | details |
| ------------- | ------------- |------------- |
| id          | integer   | not null, primary key  |
| user_id  | integer  | not null, foreign key (references users), indexed  |


## fills
| column name | data type | details |
| ------------- | ------------- |------------- |
| id          | integer   | not null, primary key  |
| user_id  | integer  | not null, foreign key (references users), indexed  |
| portfolio_id  | integer  | not null, foreign key (references portfolios), indexed  |
| price  | float  | not null |
| size  | integer | not null |
| side  | string  | not null |
| timestamp  | timestamp  | not null |

## assets
| column name | data type | details |
| ------------- | ------------- |------------- |
| id          | integer   | not null, primary key  |
| symbol  | string  |not null, indexed, unique  |
| name  | string  |not null, indexed, unique  |
| description  | integer  | not_null  |
| ceo  | string  | not_null |

## tags
| column name | data type | details |
| ------------- | ------------- |------------- |
| id          | integer   | not null, primary key  |
| tagtext  | string  |not null  |

## taggings
| column name | data type | details |
| ------------- | ------------- |------------- |
| id          | integer   | not null, primary key  |
| tagtext  | string  |not null  |