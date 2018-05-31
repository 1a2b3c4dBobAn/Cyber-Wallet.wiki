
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


## portfolios
| column name | data type | details |
| ------------- | ------------- |------------- |
| id          | integer   | not null, primary key  |
| user_id  | integer  | not null, foreign key (references users), indexed  |
| fills  | array  | not null, foreign key (references fills), indexed  |

## watchlists
| column name | data type | details |
| ------------- | ------------- |------------- |
| id          | integer   | not null, primary key  |
| user_id  | integer  | not null, foreign key (references users), indexed  |
| asset_id  | array  | not null, foreign key (references assets), indexed  |


## watchlists
| column name | data type | details |
| ------------- | ------------- |------------- |
| id          | integer   | not null, primary key  |
| user_id  | integer  | not null, foreign key (references users), indexed  |
| asset_id  | array  | not null, foreign key (references assets), indexed  |


## assets
| column name | data type | details |
| ------------- | ------------- |------------- |
| id          | integer   | not null, primary key  |
| symbol  | string  |not null, indexed, unique  |
| name  | string  |not null, unique  |
| description  | integer  | not_null  |
| ceo  | string  | not_null |
| latest_price  | string  | not_null, index, unique |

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