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
// I'm trying to decide how to associate reviews. Belongs to users/restaurants but can only be done after a reservation is completed, would it make sense to have reviews belong to reservations and they'd then tie to users/restaurants through reservations?

## `restaurants`


## `reservations`


## `reviews`

## `favorites`
| column name        | data type | details                        |
|--------------------|-----------|--------------------------------|
| `id`               | integer   | not null, primary key          |
| `user_id`          | integer   | not null, indexed, foreign key |
| `restaurant_id`    | string    | not null, indexed, foreign key |
| `created_at`       | datetime  | not null                       |
| `updated_at`       | datetime  | not null                       |
* index on `user_id` 
* index on `restaurant_id`
* `user_id` references `users`
* `restaurant_id` references `restaurants`

## `restaurant_categories`
| column name  | data type | details               |
|--------------|-----------|-----------------------|
| `id`         | integer   | not null, primary key |
| `name`       | string    | not null              |
| `created_at` | datetime  | not null              |
| `updated_at` | datetime  | not null              |

## `restaurant_category_joins`
| column name              | data type | details                        |
|--------------------------|-----------|--------------------------------|
| `id`                     | integer   | not null, primary key          |
| `restaurant_category_id` | integer   | not null, indexed, foreign key |
| `restaurant_id`          | integer   | not null, indexed, foreign key |
| `created_at`             | datetime  | not null                       |
| `updated_at`             | datetime  | not null                       |
* index on `restaurant_category_id`
* index on `restaurant_id`
* `restaurant_category_id` references `restaurant_categories`
* `restaurant_id` references `items`

## `menu`
| column name        | data type | details                   |
|--------------------|-----------|---------------------------|
| `id`               | integer   | not null, primary key     |
| `name`             | string    | not null                  |
| `restaurant_id`    | string    | not null, indexed         |
| `created_at`       | datetime  | not null                  |
| `updated_at`       | datetime  | not null                  |
* index on `restaurant_id`
* `restaurant_id` references `restaurants`
//dinner, lunch etc

## `menu_categories`
| column name        | data type | details                        |
|--------------------|-----------|--------------------------------|
| `id`               | integer   | not null, primary key          |
| `name`             | string    | not null                       |
| `menu_id`          | string    | not null, indexed, foreign key |
| `created_at`       | datetime  | not null                       |
| `updated_at`       | datetime  | not null                       |
* index on `menu_id`
* `menu_id` references `menu`
//desserts, starters, meats etc

## `items`
| column name   | data type | details               |
|---------------|-----------|-----------------------|
| `id`          | integer   | not null, primary key |
| `name`        | string    | not null              |
| `description` | string    | not null              |
| `price`       | integer   | not null              |
| `created_at`  | datetime  | not null              |
| `updated_at`  | datetime  | not null              |

## `menu_items_joins`
| column name        | data type | details                        |
|--------------------|-----------|--------------------------------|
| `id`               | integer   | not null, primary key          |
| `menu_category_id` | string    | not null, indexed, foreign key |
| `item_id`          | string    | not null, indexed, foreign key |
| `created_at`       | datetime  | not null                       |
| `updated_at`       | datetime  | not null                       |
* index on `menu_category_id`
* index on `item_id`
* `menu_category_id` references `menu_categories`
* `item_id` references `items`