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

* index on `user_id, unique: true`
* index on `restaurant_id, unique: true`
* `user_id` references `users`
* `restaurant_id` references `restaurants`

## `categories`

## `category_restaurant_joins`

## `menu`



