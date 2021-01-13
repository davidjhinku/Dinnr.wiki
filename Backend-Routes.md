# Backend Routes

## HTML
+ `GET /` `StaticPagesController#root`

## API Endpoints
### `users`
+ `POST /api/users` - sign up and log in
+ `GET /api/user` - returns information for one user
NOTE: `api/user/show.json.jbuilder` will also `GET`, `POST`, and `DELETE` `reservations, `favorites`, and `reviews

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `restaurants`
+ `GET /api/restaurants` - returns restaurants meeting a filtering criteria
+ `GET /api/restaurant` - returns information for one restaurant
NOTE: `api/restaurant/show.json.jbuilder` will also `GET` `reviews`, `business_hours`
NOTE: when logged in as the owner, `api/restaurant/show.json.jbuilder` will also `GET` `reservations` and `POST`/`DELETE` `business_hours`

NOTES