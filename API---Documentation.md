# This site uses a Postgres database to store all of the sites information. All routes follow RESTful conventions.

* This app will use JWT tokens for session authentication

* All back end routes will start with '/api'

## All USER routes will start with '/users'

### GET '/:userId' -- route to serve a users profile

### GET '/:userId/messages' -- route to serve messages between logged in user and target user

### POST '/:userId/messages' -- route to message a target user 

### POST '/:userId/review' -- route to add a user review 

### PUT '/:userId' -- route to edit a profile

### PUT '/:userId/reviews/:reviewId' -- route to edit a user review

### DELETE '/:userId' -- route to delete a profile and all associated data

### DELETE '/:userId/reviews/:reviewId' -- route to delete a user review

## All POSTING routes will start with '/posts'

### GET '/' -- route to serve most popular posts 

### POST '/new' -- route to add new posting

### GET '/search/:params' -- route to serve posts by location/category

### GET '/:postId' -- route to serve specific post info

### GET '/:postId/bookings' -- route to get all of a posts bookings

### POST '/:postId/book' -- route to reserve a post

### POST '/booking/:bookingId/confirm' -- route to confirm a booking, also creates new message for guest

### POST '/:postId/review' -- route to add posting review

### PUT '/:postId' -- route to edit a post

### PUT '/:postId/reviews/:reviewId' -- route to edit a review

### PUT '/:postId/:bookingId' -- route to edit a booking, can only be done by owner of posting

### DELETE '/:postId' -- route to delete a posting and all associated data

### DELETE '/:postId/reviews/:reviewId' -- route to delete a review

### DELETE '/:postId/:bookingId' -- route to remove a booking

