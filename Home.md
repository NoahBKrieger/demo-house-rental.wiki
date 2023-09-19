Welcome to my demo-house-rental wiki! So proud of my first ever application!

## REFLECTION

some of the difficulties I had on this was in error handling. we had an example using "check" from sequelize-validator which wouldn't throw multiple errors for me. I ended up using only model validations and custom errors. Currently my errors with no title assigned only shows "invalid csrf token".

Booking routes and validations was something to figure out. Using the Date class seemed to be the best way to compare dates together. In the future I want to try converting to milliseconds.

Spent too long with an incorrect schema name in my render environment variables. Also remember to order migrations properly.



## ROUTES ## 

### session ### 
* GET  /api/session
* POST /api/session
* POST /api/users
--------------------------------
### spots ### 
* GET    /api/spots
* GET    /api/spots/current
* GET    /api/spots/:spotId
* POST   /api/spots
* POST   /api/spots/:spotId/images
* PUT    /api/spots/:spotId
* DELETE /api/spots/:spotId
--------------------------------
### reviews ### 
* GET    /api/reviews/current
* GET    /api/spots/:spotId/reviews
* POST   /api/spots/:spotId/reviews
* POST   /api/reviews/:reviewId/images
* PUT    /api/reviews/:reviewId
* DELETE /api/reviews/:reviewId
----------------------------------
### bookings
* GET /api/bookings/current
* GET /api/spots/:spotId/bookings
* POST /api/spots/:spotId/bookings
* PUT /api/bookings/:bookingId
* DELETE /api/bookings/:bookingId
-------------------------------------
### images
* DELETE /api/spot-images/:imageId
* DELETE /api/review-images/:imageId

