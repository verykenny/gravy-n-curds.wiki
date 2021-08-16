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

* `GET /api/users/:userId/checkins`
Get all check-ins for a user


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

* `POST /api/stores`
Add a new store

* `PUT /api/stores/:storeId`
Update a store

* `DELETE /api/stores/:storeId`
Remove a store

* `GET /api/stores/:storeId/poutines`
Retrieve all poutine for a specific store

* `POST /api/stores/:storeId/poutines`
Add a new poutine dish


## Poutine
* `GET /api/poutine`
Retrieve list of all poutine

* `PUT /api/poutines/:poutineId`
Update a poutine dish

* `DELETE /api/poutines/:poutineId`
Remove a poutine dish

* `GET /api/poutines/:poutineId/checkins`
Get all checkins for a poutine dish

* `POST /api/poutines/:poutineId/checkins`
Create a check-in for a poutine dish


## Check-ins
* `GET /api/checkins`
Get all check-ins

* `PUT /api/checkins/:checkinId`
Update a check-in

* `DELETE /api/checkins/:checkinId`
Remove a check-in