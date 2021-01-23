# Frontend Routes

### Component hierarchy 
* `Root`
  * `App`
    * `NavigationBar`
    * _All components to be rendered between the `NavigationBar` and `Footer`_
    * `Footer`
      * `SocialLinks`

### Components rendered by frontend routes
* `/`
  * `SearchComponent`
    * `Photo`
    * `RestaurantSearch`
  * `RestaurantCarousel`
    * `RestaurantDetail`

* `/users/:userId`
  * `ProfileComponent`
    * `ProfileLinks`
    * `UserDetail`
      * `UserDetailItems`

//Note: User login and sign up are handled through an overlay from any page and don't have their own route

* `/users/:userId/reservations`
  * `ReservationIndex`
    * `ReservationItem`
      * `Photo`
      * `RestaurantDetail`
      * `ReservationDetail`

* `/users/:userId/favorites`
  * `FavoritesIndex`
    * `FavoriteItem`
      * `Photo`
      * `RestaurantDetail`
      * `ReservationDetail`

* `/restaurants` [NOTE: might change to `/search` as it's a search page with a restaurant index component]
  * `RestaurantComponent`
    * `SearchComponent`
    * `RestaurantFilter`
    * `RestaurantIndex`
      * `RestaurantDetail`
        * `Photo`
        * `ReviewRating`
        * `RestaurantDetailItems`
        * `ReservationComponent`

* `/restaurants/:restaurantId`
  * `RestaurantComponent`
    * `RestaurantDetail`
      * `Photo`
      * `ReviewRating`
    * `MenuComponent`
      * `MenuCategory`
      * `MenuItems`
        * `MenuItemsDetail`
    * `Photos`
    * `ReviewsIndex`
      * `ReviewItem`
  * `ReservationForm`
    * `ReservationComponent

### Bonus routes for [restaurant management](https://github.com/davidjhinku/Dinnr/wiki/MVP-List#bonus-7-restaurant-creation)

* `/restaurants/signup`
  * `RestaurantForm`

* `/restaurants/:restaurantId/edit`
  * `EditRestaurantForm`
  * `EditMenuComponent`

* `/restaurants/:restaurantId/edit/createMenu`
  * `NewMenuForm`

* `/restaurants/:restaurantId/edit/menu/:menuId`
  * `EditMenuForm`

//Note: Menu will never be viewed on it's own page. It will be rendered on the restaurant page and accessed through the restaurant edit page