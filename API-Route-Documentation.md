# User Routes
## Session Routes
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