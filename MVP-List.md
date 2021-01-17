# MVP List

Dinnr is an OpenTable clone that allows users to create, search, and favorite local restaurants. Users can make a reservation then leave reviews and ratings after their visit which can be viewed by other users

### **1. Hosting on Heroku (01/19/21)**

### **2. New account creation, login, and guest/demo login (01/20/21, 2 days)**
* Users can sign up, sign in, and logout 
* Users can use a demo login to test the site
* Users can't access area's without login (reservations, favorites, creating reviews)
  * Viewing restaurants with user reviews will still be visible

### **3. Restaurants (01/23/21, 3 days)**
* Users will be able to view restaurants on the splash page, restaurant search and individual restaurant pages
* Splash page
  * Header (viewable on all pages) with logo, location, and sign-in/sign-out or profile
  * Banner to find a table with built in search
    * Must select date, time, party size
    * Optional entry for location, restaurant, or cuisine
  * Scrollable horizontal list of restaurants at location set in the banner (will need a default when not logged in)
    * Each restaurant component includes image, name, rating and location
  * Rotating restaurant list (see bonus 1 below)
  * Restaurant match quiz (see bonus 4 below)
  * Footer (viewable on all pages) containing social links

### **4. Reservations (01/25/21, 2 days)**
* Reservations can be made when logged in
  * If not logged in, a request for a reservation brings up login/signup popup
    * Successful login and reservation redirects to restaurant show page
* Users can view, edit and delete their reservations in their profile

### **5. Reviews/Ratings (01/27/21, 2 days)**
* Users can leave a review and rating on past reservations from their profile page
  * Rating from 1-5 stars and review length > 140 characters required to save
* Users can see a list of all reviews left by them through their profile
* Users can edit or delete their own reviews

### **6. Favorites (01/28/21, 1 days)**
* Users can favorite a restaurant before or after a visit
  * If not logged-in, redirect to login page then favorite upon successful login
* Favorites list can be managed from profile or through click on star icon from main view page

### **Bonus 1. Splash page containers**
* Rotating selection of 1 additional container chosen at random
  * Scrollable container of restaurants to visit again
    * Conditionally displayed if no review left or rated 4-5 stars
  * Scrollable container of favorite restaurants
  * Scrollable container of want-to-go restaurants (see bonus 2 below)

### **Bonus 2. Want-to-go**
* Users can add restaurants to a list to visit at a later time

### **Bonus 3. Notifications**
* Reminder to review most recent booking if review hasn't been left
* Reminder for upcoming reservations
* Option to dismiss reminder

### **Bonus 4. Discover/explore**
* Users filter through a simple quiz and are presented with matching restaurants
* Additional tags will be collected for each restaurant
  * Ex. date-night vs family-friendly, casual vs upscale, etc.
* Users still fill out date, party size, and location
* Submission generates list of matches with links to book 

### **Bonus 5. Helpful reviews**
* Users can mark other reviews as helpful
* Reviews will display a counter of thumbs
* Most helpful review will be displayed at top of reviews list

### **Bonus 6. Points for bookings**
* Rewards program for making reservations and leaving reviews
* User profiles will display badges indicating status in program (bronze, silver, and gold)
* Users can view their progress towards earning status in their account page

### **Bonus 7. Restaurant creation**
* User's can create a restaurant from the restaurant management page
* Toggle in header to jump straight to restaurant creation
* Restaurant management page will display menu creation/edit links
  * Menu pages will contain item creation/edit

### **7. Production README (01/29/21, 0.5 days)**