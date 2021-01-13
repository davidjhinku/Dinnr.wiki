# Backend Routes

## HTML
+ `GET /` `StaticPagesController#root`

## API Endpoints
### `users`
+ `POST /api/users` - sign up and log in
+ `GET /api/users/:id` - returns information for one user

NOTE: `api/users/:id` will also `GET` `reservations`, `favorites`, and `reviews` associated with that `user

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `reservations`
+ `POST /api/reservations` - create a new reservation
+ `PATCH /api/reservations/:id` - update an existing reservation
+ `DELETE /api/reservations/:id` - delete an existing reservation

### `timeslots`
+ `GET /api/timeslots` - returns available slots around a reservation request
+ `POST /api/timeslots` - creates timeslot when a reservation is made
+ `DELETE /api/timeslots/:id` - removes a timeslot when a reservation is cancelled

### `restaurants`
+ `GET /api/restaurants` - returns restaurants meeting a filtering criteria
+ `GET /api/restaurants/:id` - returns information for one restaurant
+ `POST /api/restaurants` - creates a new restaurant
+ `PATCH /api/restaurants/:id` - updates a restaurant
+ `DELETE /api/restaurants/:id` - deletes a restaurant

NOTE: `api/restaurants/show.json.jbuilder` will also `GET` `reviews`, `business_hours`, `menu`, `menu_categories`, and `items`

NOTE: when logged in as the owner, `api/restaurant/:id` will also `GET`, `POST`, and `DELETE` `reservations`, `business_hours` and `menu`

### `business_hours`
+ `POST /api/business_hours` - create new business hours
+ `PATCH /api/business_hours/:id` - update existing business hours
+ `DELETE /api/business_hours/:id` - delete existing business hours

### `menu`
+ `GET /api/restaurants/:restaurant_id/menus` - returns all the menus for a given restaurant
+ `GET /api/restaurants/:restaurant_id/menus/:id` - returns one menu for a given restaurant
+ `POST /api/restaurants/:restaurant_id/menus` - creates a menu
+ `PATCH /api/restaurants/:restaurant_id/menus/:id` - creates a menu
+ `DELETE /api/restaurants/:restaurant_id/menus/:id` - deletes a menu

NOTE: `menu` will be a nested route under a restaurants and will only be accessible directly to restaurant owners

### `items`
+ `POST /api/restaurants/:restaurant_id/items` - create a new item
+ `PATCH /api/restaurants/:restaurant_id/items/:id` - update an existing item
+ `DELETE /api/restaurants/:restaurant_id/items/:id` - delete an existing item

NOTE: `items` will be a nested route under a restaurants and will only be accessible directly to restaurant owners