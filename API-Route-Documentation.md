# API Routes
## User Session Routes
* `GET /api/session`
Restore the user session

* `POST /api/session`
User log in

* `DELETE /api/session`
User log out

## Users Routes
* `POST /api/users`
User sign up


## XSRF-TOKEN
### Development
* `GET /api/csrf/restore`
Add XSRF-TOKEN in development


### Production
* `GET /api`
Add XSRF-TOKEN in production and serve front-end asset (index.html)

## Stores
* `GET /api/stores` 
Retrieve list of all stores

* `GET /api/stores/:storeId` 
Retrieve list of all stores

* `POST /api/stores`
Add a new store

* `PUT /api/stores/:storeId`
Update a store

* `DELETE /api/stores/:storeId`
Remove a store

## Poutine
* `GET /api/poutine`
Retrieve list of all poutine

* `GET /api/poutine/:poutineId`
Retrieve a specific poutine

* `GET /api/stores/:storeId/poutine`
Retrieve all poutine for a specific store

* `POST /api/poutine`
Add a new poutine dish

* `PUT /api/poutine/:poutineId`
Update a poutine dish

* `DELETE /api/poutine/:poutineId`
Remove a poutine dish

## Check-ins
* `GET /api/users/:userId/check-in`
Get check-ins for a user

* `GET /api/checkins/:checkinId`
Get a specific checkin

* `GET /api/poutines/:poutineId/checkins`
Get a checkins for a poutine dish

* `POST /api/poutines/:poutineId/users/:userId/checkins`
Create a check-in for a poutine dish

* `PUT /api/checkins/:checkinId`
Update a check-in

* `DELETE /api/checkins/:checkinId`
Remove a check-in