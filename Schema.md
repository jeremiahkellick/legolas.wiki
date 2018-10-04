# Schema

## `users`
column name              | data type | details
-------------------------|-----------|-------------------------------
`email`                  | string    | not null, indexed, unique
`first_name`             | string    | not null
`last_name`              | string    | not null
`balance_cents`          | integer   | not null
`encrypted_password`     | string    | not null
`reset_password_token`   | string    |
`reset_password_sent_at` | datetime  |

## `portfolios`
column name              | data type | details
-------------------------|-----------|-------------------------------
`user_id`                | integer   | not null, indexed, foreign key
`startTime`              | datetime  | not null, indexed

## `share_ownerships`
column name              | data type | details
-------------------------|-----------|-------------------------------
`portfolio_id`           | integer   | not null, indexed, foreign key
`company_symbol`         | string    | not null, indexed
`shares`                 | integer   | not null

## `watches`
column name              | data type | details
-------------------------|-----------|-------------------------------
`user_id`                | integer   | not null, indexed, foreign key
`company_symbol`         | string    | not null, indexed
