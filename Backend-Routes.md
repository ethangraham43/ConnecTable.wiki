## `HTML`

* `Get/ StaticPagesController#root`

# `API Endpoints`

## `Users`
* `GET /api/users/:id` - Show users profile
* `POST /api/users` - sign up

## `Session`
* `GET /api/session` - login
* `POST /api/session` - logout

## `Restaurants`
* `GET /api/restaurants` - Show all restaurants
* `GET /api/restaurants/:id` - Show a restaurant

## `Reservations`
* `GET /api/users/:id/reservations` - Show all users reservations
* `POST /api/restaurants/:id/reservations` - Create a reservation at a restaurant
* `PATCH /api/reservations/:id` - Edit a reservation
* `DELETE /api/reservations/:id` - Delete a reservation

## `Favorites`
* `GET /api/users/:id/favourites` - Show a users favorite restaurants
* `POST /api/favourites` - To favorite a restaurant
* `DELETE /api/favourites/:id` - Delete the favorite from a restaurant


## `Reviews`
* `GET /api/restaurants/:id/reviews` - Show reviews at a restaurant
* `POST /api/restaurants/:id/reviews` - Create a review at a restaurant
* `PATCH /api/reviews/:id` - Edit a review
* `DELETE /api/reviews/:id` - Delete a review


