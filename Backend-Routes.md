# Backend Routes

## HTML

+ `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
+ `POST /api/users` - sign up

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `portfolios`
+ `GET /api/portfolios` - returns the portfolios for the current user
+ `POST /api/portfolios` - creates a portfolio for the current user

### `watches`
+ `POST /api/stocks/:symbol/watch` - watch a stock
+ `DELETE /api/stocks/:symbol/watch` - stop watching a stock

Note: does not include routes for stocks because it will use an external API
