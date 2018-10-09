# Schema

## `users`
column name              | data type | details
-------------------------|-----------|--------------------------------------
`id`                     | integer   | not null, primary key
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
`created_at`             | datetime  | not null
`updated_at`             | datetime  | not null

+ index on `:email, unique: true`
+ index on `:reset_password_token, unique: true`
+ index on `:confirmation_token, unique: true`

## `transactions`
column name              | data type | details
-------------------------|-----------|--------------------------------------
`id`                     | integer   | not null, primary key
`user_id`                | integer   | not null, indexed, foreign key
`symbol`                 | string    | not null, indexed
`shares`                 | integer   | not null
`time`                   | datetime  | not null, indexed
`created_at`             | datetime  | not null
`updated_at`             | datetime  | not null

+ `user_id` references `users`
+ index on `:user_id`
+ index on `[:symbol, :time]`
+ index on `:time`

## `watches`
column name              | data type | details
-------------------------|-----------|--------------------------------------
`id`                     | integer   | not null, primary key
`user_id`                | integer   | not null, indexed, foreign key
`symbol`                 | string    | not null, indexed
`created_at`             | datetime  | not null
`updated_at`             | datetime  | not null

+ `user_id` references `users`
+ index on `:user_id`
+ index on `:symbol`
