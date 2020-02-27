# Backend Routes
## HTML
* `GET / StaticPagesController#root`

## API Endpoints
### `users`
* GET /api/users - returns the user information of displayed chirps and for the User Search feature
* POST /api/users - sign up
### `session`
* POST /api/session - log in
* DELETE /api/session - log out
### `attractions`
* GET /api/attractions - returns relevant attractions (filtered by data/params)
* GET /api/attractions/:id - returns attraction
### `hotels`
* GET /api/hotels - returns relevant hotels (filtered by data/params)
* GET /api/hotels/:id - returns hotel
### `reviews`
POST /api/hotels/:hotel_id/reviews - make a review
POST /api/attractions/:attraction_id/reviews - make a review
DELETE /api/hotels/:hotel_id/reviews - delete a review
DELETE /api/attractions/:attraction_id/reviews - delete a review
Note: reviews does not include a GET route because we will have these routes render the api/reviews/show.json.jbuilder view.