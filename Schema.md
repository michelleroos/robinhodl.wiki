## `users`
**column name**|**data type**|**details**
:-----:|:-----:|:-----:
id|integer|not null, primary key
email|string|not null, unique, indexed
first\_name|string|not null
last\_name|string|not null
password\_digest|string|not null
session\_token|string|not null, unique, indexed
dob|datetime|not null
created\_at|datetime|not null
updated\_at|datetime|not null
* `user` `has_one` `portfolio`
* `user` `has_one` `cash`
* `user` `has_many` `watchlists`
* `user` `has_many` `fund_transactions`
* `user` `has_many` `token_transactions`

## `cash`
**column name**|**data type**|**details**
:-----:|:-----:|:-----:
id|integer|not null, primary key
user\_id|integer|not null, foreign\_key, indexed
cash|integer|not null
created\_at|datetime|not null
updated\_at|datetime|not null
* `watchlist` `belongs_to` `user`

## `tokens`
**column name**|**data type**|**details**
:-----:|:-----:|:-----:
id|integer|not null, primary key
token|string|not null
token\_symbol|string|not null
market_price|integer|not null
created\_at|datetime|not null
updated\_at|datetime|not null

## `watchlist`
**column name**|**data type**|**details**
:-----:|:-----:|:-----:
id|integer|not null, primary key
user\_id|integer|not null, foreign\_key, indexed
created\_at|datetime|not null
updated\_at|datetime|not null
* `watchlist` `belongs_to` `user`
* `watchlist` `has_many` `watchlisted_stocks`

## `watch`
**column name**|**data type**|**details**
:-----:|:-----:|:-----:
id|integer|not null, primary key
token\_id|integer|not null, foreign\_key, indexed
watchlist\_id|integer|not null, foreign\_key, indexed
created\_at|datetime|not null
updated\_at|datetime|not null
* `watch` `belongs_to` `watchlist`

## `portfolio`
**column name**|**data type**|**details**
:-----:|:-----:|:-----:
id|integer|not null, primary key
user\_id|integer|not null, foreign\_key, indexed
token\_id|integer|not null, foreign\_key, indexed
num\_tokens|integer|not null
market\_value|integer|not null
created\_at|datetime|not null
updated\_at|datetime|not null
* `portfolio` `belongs_to` `user`

## `order`
**column name**|**data type**|**details**
:-----:|:-----:|:-----:
id|integer|not null, primary key
token\_id|integer|not null, foreign\_key, indexed
user\_id|integer|not null, foreign\_key, indexed
num\_tokens|integer|not null
market\_price|integer|not null
created\_at|datetime|not null
updated\_at|datetime|not null
* `token_transaction` `belongs_to` `user`

## `transfer`
**column name**|**data type**|**details**
:-----:|:-----:|:-----:
id|integer|not null, primary key
user\_id|integer|not null, foreign\_key, indexed
wallet\_id|integer|not null, foreign\_key, indexed
transaction\_type|string|not null
amount|integer|not null
created\_at|datetime|not null
updated\_at|datetime|not null
* validates `:transaction_type`, `inclusions: {in: %w(withdraw deposit)}`
* `fund_transaction` `belongs_to` `user`