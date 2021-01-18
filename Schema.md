# Postgres Database Schema

## `users`
| column name        | data type | details                   |
|--------------------|-----------|---------------------------|
| `id`               | integer   | not null, primary key     |
| `first_name`       | string    | not null                  |
| `last_name`        | string    | not null                  |
| `email`            | string    | not null, indexed, unique |
| `password_digest`  | string    | not null                  |
| `session_token`    | string    | not null, indexed, unique |
| `primary_location` | string    | not null                  |
| `created_at`       | datetime  | not null                  |
| `updated_at`       | datetime  | not null                  |
* index on `email, unique: true`
* index on `session_token, unique: true`
* `has_many` favorites
* `has_many` reservations
* `has_many` reviews
* `has_many` restaurants

## `restaurants`
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `name`        | string    | not null, indexed, unique      |
| `bio`         | text      | not null                       |
| `cuisine_type`| string    | not null                       |
| `price_rage`  | string    | not null                       |
| `lat`         | float     | not null                       |
| `lng`         | float     | not null                       |
| `address`     | string    | not null                       |
| `city`        | string    | not null                       |
| `state`       | string    | not null                       |
| `zip`         | string    | not null                       |
* index on `name, unique: true`
* index on `owner_id` referencing `users`
* `has_many` favorited_by
* `has_many` reservations
* `has_many` reviews
* `has_many` business_hours
* `has_many` categories
* `has_many` menus

## `favorites`
| column name        | data type | details                        |
|--------------------|-----------|--------------------------------|
| `id`               | integer   | not null, primary key          |
| `user_id`          | integer   | not null, indexed, foreign key |
| `restaurant_id`    | integer   | not null, indexed, foreign key |
| `created_at`       | datetime  | not null                       |
| `updated_at`       | datetime  | not null                       |
* index on `user_id` referencing `users`
* index on `restaurant_id` referencing `restaurants`

## `reviews`
| column name      | data type | details                        |
|------------------|-----------|--------------------------------|
| `id`             | integer   | not null, primary key          |
| `rating`         | integer   | not null                       |
| `review`         | text      | not null                       |
| `reservation_id` | integer   | not null, indexed, foreign key |
| `user_id`        | integer   | not null, indexed, foreign key |
| `restaurant_id`  | integer   | not null, indexed, foreign key |
| `created_at`     | datetime  | not null                       |
| `updated_at`     | datetime  | not null                       |
* index on `reservation_id` referencing `reservations`
* index on `user_id` referencing `users`
* index on `restaurant_id` referencing `restaurants`

## `business_hours`
| column name     | data type | details                        |
|-----------------|-----------|--------------------------------|
| `id`            | integer   | not null, primary key          |
| `day_of_week`   | date      | not null                       |
| `open_at`       | float     | not null                       |
| `close_at`      | float     | not null                       |
| `restaurant_id` | integer   | not null, indexed, foreign key |
| `created_at`    | datetime  | not null                       |
| `updated_at`    | datetime  | not null                       |
* index on `restaurant_id` referencing `restaurants`

## `reservations`
| column name    | data type | details                        |
|----------------|-----------|--------------------------------|
| `id`           | integer   | not null, primary key          |
| `date`         | date      | not null                       |
| `time`         | time      | not null                       |
| `party_size`   | integer   | not null                       |
| `user_id`      | integer   | not null, indexed, foreign key |
| `restaurant_id`| integer   | not null, indexed, foreign key |
| `created_at`   | datetime  | not null                       |
| `updated_at`   | datetime  | not null                       |
* index on `user_id` referencing `users`
* index on `restaurant_id` referencing `restaurants`

## `menus`
| column name        | data type | details                   |
|--------------------|-----------|---------------------------|
| `id`               | integer   | not null, primary key     |
| `name`             | string    | not null                  |
| `menu_category`    | string    | not null                  |
| `restaurant_id`    | integer   | not null, indexed         |
| `created_at`       | datetime  | not null                  |
| `updated_at`       | datetime  | not null                  |
* index on `restaurant_id` referencing `restaurants`
* `has_many` items
* `has_one` restaurant

//dinner, lunch etc

## `items`
| column name   | data type | details               |
|---------------|-----------|-----------------------|
| `id`          | integer   | not null, primary key |
| `name`        | string    | not null              |
| `description` | string    | not null              |
| `price`       | integer   | not null              |
| `created_at`  | datetime  | not null              |
| `updated_at`  | datetime  | not null              |
* `has_many` menus

## `menu_items_joins`
| column name        | data type | details                        |
|--------------------|-----------|--------------------------------|
| `id`               | integer   | not null, primary key          |
| `menu_id`          | integer   | not null, indexed, foreign key |
| `item_id`          | integer   | not null, indexed, foreign key |
| `created_at`       | datetime  | not null                       |
| `updated_at`       | datetime  | not null                       |
* index on `menu_id` referencing `menu_categories`
* index on `item_id` referencing `items`