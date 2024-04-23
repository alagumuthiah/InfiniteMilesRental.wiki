The following are the endpoints exposed as part of the InfiniteMilesRental application for interacting with the database.

## Users

* `SignUp` - POST  `/users/signup`
* `Login` - POST `/users/login`
* `Logout` - DELETE `/users/logout`

## Cars

* Filter car results based on the type(location, category, supplier) - GET `/cars/type/<string:query>/<int:id>`
* Add new car to the inventory - POST `/cars`
* Remove car from inventory  - DELETE `/cars/:carId`
* Update car's supplier - PATCH `/cars/<int:car_id>/supplier`
* Update car's location - PATCH `/cars/<int:car_id>/location`

## Bookings

* View all bookings made by a user given the userId - GET `/bookings/user/<int:user_id>`
* Make a booking - POST `/bookings`
* Find booking by bookingId - GET `/bookings/<int:booking_id>`
* Update booking details by bookingId - PUT `/bookings/<int:booking_id>`
* Update booking status - PATCH `/bookings/<int:booking_id>`

## Search Cars

* List available cars based on location and timeframe - GET `/available_cars/<int:locationId>`
