## `users`
**column name**|**data type**|**details**
:-----:|:-----:|:-----:
id|integer|not null, primary key
email|string|not null, unique, indexed
first\_name|string|not null
last\_name|string|not null
password\_digest|string|not null
session\_token|string|not null, unique, indexed
birthday|datetime|not null
created\_at|datetime|not null
updated\_at|datetime|not null

## `coins`
**column name**|**data type**|**details**
:-----:|:-----:|:-----:
id|integer|not null, primary key
coin\_symbol|string|not null
created\_at|datetime|not null
updated\_at|datetime|not null

## `price`
**column name**|**data type**|**details**
:-----:|:-----:|:-----:
id|integer|not null, primary key
coin\_id|integer|not null
hourly\_rate|integer|not null
created\_at|datetime|not null
updated\_at|datetime|not null

## `watchlist`
**column name**|**data type**|**details**
:-----:|:-----:|:-----:
id|integer|not null, primary key
user\_id|integer|not null, foreign\_key, indexed
title|string|not null, default => "Watchlist"
created\_at|datetime|not null
updated\_at|datetime|not null

## `watch`
**column name**|**data type**|**details**
:-----:|:-----:|:-----:
id|integer|not null, primary key
coin\_id|integer|not null, foreign\_key, indexed
user\_id|integer|not null, foreign\_key, indexed
watchlist\_id|integer|not null, foreign\_key, indexed
created\_at|datetime|not null
updated\_at|datetime|not null

## `portfolio`
**column name**|**data type**|**details**
:-----:|:-----:|:-----:
id|integer|not null, primary key
user\_id|integer|not null, foreign\_key, indexed
coin\_id|integer|not null, foreign\_key, indexed
num\_coins|integer|not null
created\_at|datetime|not null
updated\_at|datetime|not null

## `transaction_coins`
**column name**|**data type**|**details**
:-----:|:-----:|:-----:
id|integer|not null, primary key
coin\_id|integer|not null, foreign\_key, indexed
user\_id|integer|not null, foreign\_key, indexed
num\_coins|integer|not null
created\_at|datetime|not null
updated\_at|datetime|not null

## `transaction_funds`
**column name**|**data type**|**details**
:-----:|:-----:|:-----:
id|integer|not null, primary key
user\_id|integer|not null, foreign\_key, indexed
transaction\_type|string|not null
created\_at|datetime|not null
updated\_at|datetime|not null