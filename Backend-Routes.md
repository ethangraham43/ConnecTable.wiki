## `HTML`

* `Get/ StaticPagesController#root`

## API Endpoints

## `Users`
* `GET /api/users/:id` - Show users profile
* `POST /api/users` - sign up

## `Session`
* `GET /api/session` - login
* `POST /api/session` - login
* `DELETE /api/session` - logout

## `Restaurants`
* `GET /api/restaurants` - Show all restaurants
* `GET /api/restaurants/:id` - Show a restaurant

## `Reservations`
* `GET /api/users/:id/reservations` - Show all users reservations
* `POST /api/restaurants/:id/reservations` - Create a reservation at a restaurant
* `PATCH /api/reservations/:id` - Edit a reservation
* `DELETE /api/reservations/:id` - Delete a reservation

## `Favorites`
* `GET /api/users/:id/favorites` - Show a users favorite restaurants
* `POST /api/favorites` - To favorite a restaurant
* `DELETE /api/favorites/:id` - Delete the favorite from a restaurant



