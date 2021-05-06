# HTML
* `GET /` `StaticPagesController#root`

# API Endpoints
### `users`
* `POST` `/api/users` - users can sign up for an account
* `PATCH` `/api/users/:id` - users can edit their account information
* `DELETE` `/api/users/:id` - users can delete their account

### `session`
* `POST` `/api/session` - users can log in
* `DELETE` `/api/session` - users can log out

### `coins`
* `GET` `/api/portfolio` - users can search for coins
* `GET` `/api/portfolio/:id` - users can view a specific coin

### `portfolio`
* `GET` `/api/portfolio/:id` - users can view their portfolio

### `watch`
* `POST` `api/watch` - users can add coins to watchlist
* `DELETE` `api/watch/:id` - users can remove coins from watchlist

### `watchlist`
* `GET` `/api/watchlist` - users can view their watchlist

### `order`
* `POST` `api/order` - users can buy coins

### `transfer`
* `POST` `/api/transfer` - users can transfer funds into their account