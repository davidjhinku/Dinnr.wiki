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
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| `id`        | integer   | not null, primary key          |
| `name`      | string    | not null, indexed, unique      |
| `owner_id`  | string    | not null, indexed, foreign key |
| `email`     | string    | not null                       |
| `address`   | string    | not null                       |
| `city`      | string    | not null                       |
| `state`     | string    | not null                       |
| `zip`       | string    | not null                       |
* index on `name, unique: true`
* index on `owner_id` referencing `users`
* `has_many` favorites
* `has_many` reservations
* `has_many` reviews
* `has_many` categories
* `has_many` attribute
* `has_many` menus

## `reservations`


## `reviews`

## something `timeslots` and `chairs`???

## `favorites`
| column name        | data type | details                        |
|--------------------|-----------|--------------------------------|
| `id`               | integer   | not null, primary key          |
| `user_id`          | integer   | not null, indexed, foreign key |
| `restaurant_id`    | string    | not null, indexed, foreign key |
| `created_at`       | datetime  | not null                       |
| `updated_at`       | datetime  | not null                       |
* index on `user_id` referencing `users`
* index on `restaurant_id` referencing `restaurants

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
* index on `restaurant_category_id` referencing `restaurant_categories`
* index on `restaurant_id` referencing `items`

## `menu`
| column name        | data type | details                   |
|--------------------|-----------|---------------------------|
| `id`               | integer   | not null, primary key     |
| `name`             | string    | not null                  |
| `restaurant_id`    | string    | not null, indexed         |
| `created_at`       | datetime  | not null                  |
| `updated_at`       | datetime  | not null                  |
* index on `restaurant_id` referencing `restaurants`
//dinner, lunch etc

## `menu_categories`
| column name        | data type | details                        |
|--------------------|-----------|--------------------------------|
| `id`               | integer   | not null, primary key          |
| `name`             | string    | not null                       |
| `menu_id`          | string    | not null, indexed, foreign key |
| `created_at`       | datetime  | not null                       |
| `updated_at`       | datetime  | not null                       |
* index on `menu_id` referencing `menu`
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
* index on `menu_category_id` referencing `menu_categories`
* index on `item_id` referencing `items`