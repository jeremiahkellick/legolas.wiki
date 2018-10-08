# Schema

## `users`
column name              | data type | details
-------------------------|-----------|--------------------------------------
`email`                  | string    | not null, default "", indexed, unique
`first_name`             | string    | not null
`last_name`              | string    | not null
`balance_cents`          | integer   | not null, default 0
`balance_currency`       | string    | not null, default "USD"
`encrypted_password`     | string    | not null, default ""
`reset_password_token`   | string    | indexed, unique
`reset_password_sent_at` | datetime  |
`remember_created_at`    | datetime  |
`confirmation_token`     | string    | indexed, unique
`confirmed_at`           | datetime  |
`confirmation_sent_at`   | datetime  |
`unconfirmed_email`      | string    |

## `transactions`
column name              | data type | details
-------------------------|-----------|--------------------------------------
`user_id`                | integer   | not null, indexed, foreign key
`symbol`         | string    | not null, indexed
`shares`                 | integer   | not null
`time`                   | datetime  | not null, indexed

## `watches`
column name              | data type | details
-------------------------|-----------|--------------------------------------
`user_id`                | integer   | not null, indexed, foreign key
`symbol`         | string    | not null, indexed
