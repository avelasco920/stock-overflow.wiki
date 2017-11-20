# Routes
## HTML 
* `GET /` `StaticPagesController#root`

## API Endpoints
### `users`
* `GET /api/users/:id` - returns user information
* `POST /api/users` - sign up

### `session`
* `POST /api/session` - log in
* `DELET /api/session` - log out

### `companies`
*  `GET /api/companies/:id` - returns company

## Frontend Routes
* `/login`
* `/signup`
* `/home` - stock feed
* `/companies/:id` - company profile
* `/account` - account profile