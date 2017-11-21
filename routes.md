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

### `shares`
* `GET /api/users/:id/shares` - returns all shares current user owns
* `POST /api/shares` - user buys shares in a company they currently do not own any shares in
* `GET /api/shares/:id` - returns current user's ownership information of a company (company name and quantity of shares)
* `PATCH /api/shares/:id` -  user updates quantity of shares they own of a specific company (buys or sells, but does not sell all shares)
* `DELETE /api/shares/:id` - user wants to sell all shares of a specific company

### `watchlistitems`
// follow company
// unfollow company
* `GET /api/watchlistitems` - returns list of all items on watchlist
* `POST /api/watchlistitems` - user adds company to watchlist
* `DELETE /api/watchlistitems/:id` - user removes company from watchlist

## Frontend Routes
* `/login`
* `/signup`
* `/home` - stock feed
* `/companies/:id` - company profile
* `/account` - account profile