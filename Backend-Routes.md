### HTML
`GET /StaticPagesController#root`

***
### API Endpoints
### `users`
* `POST /api/users` - sign up
### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out
### `reviews`
* `GET /api/reviews` - shows all reviews under one business
* `POST /api/reviews` - create a review
* `PATCH /api/reviews/:reviewId` - edit a review
* `DELETE /api/reviews/:reviewId` - delete a review
### `businesses`
* `GET /api/businesses` - show list of businesses
* `GET /api/businesses/:businessesId` - shows info for one business
* `POST /api/businesses` - users can create a business
* `DELETE /api/businesses/:businessesId` - users can delete their own business
* `PATCH /api/businesses/:businessesId` - users can edit their own business
