# Welcome to the backend-project wiki! # 
# So proud of my first ever application! # 

## routes ## 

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
