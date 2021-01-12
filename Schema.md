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

## `restaurants`
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| `id`        | integer   | not null, primary key          |
| `name`      | string    | not null, indexed, unique      |
| `owner_id`  | integer   | not null, indexed, foreign key |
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

//Need some form of login to manage who can create a restaurant and view it's reservations. Was deciding between linking this to an existing user or having restaurant inherit from user to have auth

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
| `date`          | date      | not null                       |
| `open_at`       | time      | not null                       |
| `close_at`      | time      | not null                       |
| `restaurant_id` | integer   | not null, indexed, foreign key |
| `created_at`    | datetime  | not null                       |
| `updated_at`    | datetime  | not null                       |
* index on `restaurant_id` referencing `restaurants`

## `timeslots`
| column name         | data type | details                        |
|---------------------|-----------|--------------------------------|
| `id`                | integer   | not null, primary key          |
| `date`              | date      | not null, indexed              |
| `duration`          | integer   | not null                       |
| `available`         | boolean   | not null                       |
| `business_hours_id` | integer   | not null, indexed, foreign key |
| `created_at`        | datetime  | not null                       |
| `updated_at`        | datetime  | not null                       |
* index on `business_hours_id` referencing `business_hours`
* `has_one` reservation

//The thought is to have a method generate available slots for a date when users request an appointment by checking for what reservations are made on the date and collecting available spaces based on the duration around that time - potential bonus add in tables so we can have multiple bookings in a spot, would need joins between reservation/timeslots and tables table?

## `reservations`
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `date`        | date      | not null                       |
| `time`        | time      | not null                       |
| `party_size`  | integer   | not null                       |
| `timeslot_id` | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |
* index on `timeslot_id` referencing `timeslot`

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
| `restaurant_id`    | integer   | not null, indexed         |
| `created_at`       | datetime  | not null                  |
| `updated_at`       | datetime  | not null                  |
* index on `restaurant_id` referencing `restaurants`

//dinner, lunch etc

## `menu_categories`
| column name        | data type | details                        |
|--------------------|-----------|--------------------------------|
| `id`               | integer   | not null, primary key          |
| `name`             | string    | not null                       |
| `menu_id`          | integer   | not null, indexed, foreign key |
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
| `menu_category_id` | integer   | not null, indexed, foreign key |
| `item_id`          | integer   | not null, indexed, foreign key |
| `created_at`       | datetime  | not null                       |
| `updated_at`       | datetime  | not null                       |
* index on `menu_category_id` referencing `menu_categories`
* index on `item_id` referencing `items`