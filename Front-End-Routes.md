# Front End Routes

* `/`
Home page

## User Auth
* `/signup`
* `/login`


## Main Pages
* `/profile`
View user profile with list of checkins

* `/recent`
View recent check-ins

* `/top-rated`
View top rated poutine

## Poutine
* `/poutines/:poutineId`
View a poutine dish with associated check-ins
* `/stores/:storeId/poutines/create`
Form to add a poutine dish
* `/poutines/poutineId/edit`
Form to edit a poutine dish

## Stores/Restaurants
* `/stores/:storeId`
View a store with poutine dishes
* `/users/:userId/stores/create`
Form to add your store
* `/stores/:storeId/edit`
Form to edit your store

## Check-ins/Reviews
* `/poutine/:poutineId/checkins/create`
Form to create a check-in for a poutine dish
* `/checkins/:checkinId`
View a specific check-in
* `/checkins/:checkinId/edit`
Edit a check-in


