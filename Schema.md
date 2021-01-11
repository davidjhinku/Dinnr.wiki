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
| column name        | data type | details                   |
|--------------------|-----------|---------------------------|
| `id`               | integer   | not null, primary key     |
| `user_id`          | integer   | not null, indexed         |
| `restaurant_id`    | string    | not null, indexed         |

* index on `user_id`
* index on `restaurant_id`
* `user_id` references `users`
* `restaurant_id` references `restaurants`

## `restaurant_categories`


## `restaurant_category_joins`

## `menu`
| column name        | data type | details                   |
|--------------------|-----------|---------------------------|
| `id`               | integer   | not null, primary key     |
| `name`             | string    | not null                  |
| `restaurant_id`    | string    | not null, indexed         |

* index on `restaurant_id`
* `restaurant_id` references `restaurants`
//dinner, lunch etc

## `menu_categories`
| column name        | data type | details                   |
|--------------------|-----------|---------------------------|
| `id`               | integer   | not null, primary key     |
| `name`             | string    | not null                  |
| `menu_id`          | string    | not null, indexed         |

* index on `menu_id`
* `menu_id` references `menu`
//desserts, starters, meats etc

## `items`

## `menu_items_joins`
| column name        | data type | details                   |
|--------------------|-----------|---------------------------|
| `id`               | integer   | not null, primary key     |
| `menu_category_id` | string    | not null, indexed         |
| `item_id`          | string    | not null, indexed         |
* index on `menu_category_id`
* index on `item_id`
* `menu_category_id` references `menu categories`
* `item_id` references `items`