# Schema

## `users`
column name              | data type | details
-------------------------|-----------|--------------------------------------
`id`                     | integer   | not null, primary key
`email`                  | string    | not null, indexed, unique
`first_name`             | string    | not null
`last_name`              | string    | not null
`balance_cents`          | integer   | not null, default 0
`balance_currency`       | string    | not null, default "USD"
`password_digest`        | string    | not null
`session_token`          | string    | not null, indexed, unique
`created_at`             | datetime  | not null
`updated_at`             | datetime  | not null

+ index on `:email, unique: true`
+ index on `:session_token, unique: true`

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
