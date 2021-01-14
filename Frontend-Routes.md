# Frontend Routes

### Component hierarchy 
* `Root`
  * `App`
    * `NavigationBar`
    * All components to be rendered between the `NavigationBar` and `Footer`
    * `Footer`
      * `SocialLinks`

### Components rendered by frontend routes
* `/`

* `/restaurants/signup`


//Note: User login and sign up are handled through an overlay from any page and don't have their own route

* `/restaurants`

* `/restaurants/:restaurantId`

* `/restaurants/:restaurantId/edit`

* `/restaurants/:restaurantId/edit/createMenu`

* `/restaurants/:restaurantId/edit/menu/:menuId`


//Note: Menu will never be viewed on it's own page. It will be rendered on the restaurant page and accessed through the restaurant edit page

* `/users/:userId`


