# Backend Routes
## HTML
* `GET / StaticPagesController#root`

## API Endpoints
### `users`
* `GET /api/users/:id` - returns the user information
* `POST /api/users` - sign up
### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out
### `attractions`
* `GET /api/attractions` - returns relevant attractions (filtered by data/params)
* `GET /api/attractions/:id` - returns attraction and its reviews
### `hotels`
* `GET /api/hotels` - returns relevant hotels (filtered by data/params)
* `GET /api/hotels/:id` - returns hotel and its reviews
### `reviews`
* `POST /api/hotels/:hotel_id/reviews` - make a review
* `POST /api/attractions/:attraction_id/reviews` - make a review
Note: reviews does not include a GET route because we will be getting them from hotels and attractions