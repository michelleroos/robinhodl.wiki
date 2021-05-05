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

### `portfolio`
* `GET` `/api/portfolio/:id` - display user-specific portfolio of owned stock based on currentUser.id

### `watchlist`
* `GET` `/api/watchlist` - review all user-specific watchlists to the current logged in user
* `POST` `/api/watchlist` - create a new user-specific watchlist of stocks
* `PATCH` `/api/watchlist/:id` - edit name of user-specific watchlist
* `DELETE` `/api/watchlist/:id` - delete user-specific watchlist of stock

### `coins`
* `GET` `/api/coins/:id` - return stock information on a specific company