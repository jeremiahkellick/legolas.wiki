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

## `transactions`
column name              | data type | details
-------------------------|-----------|-------------------------------
`user_id`                | integer   | not null, indexed, foreign key
`company_symbol`         | string    | not null, indexed
`shares`                 | integer   | not null
`time`                   | datetime  | not null, indexed

## `watches`
column name              | data type | details
-------------------------|-----------|-------------------------------
`user_id`                | integer   | not null, indexed, foreign key
`company_symbol`         | string    | not null, indexed
