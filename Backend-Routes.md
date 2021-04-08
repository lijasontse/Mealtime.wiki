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
* `POST /api/reviews` - create a review
* `PATCH /api/reviews/:reviewId` - edit a review
* `DELETE /api/reviews/:reviewId` - delete a review
### `businesses`
* `GET /api/businesses` - show list of businesses (index)
* `GET /api/businesses/:businessesId` - shows info for one business/when going into this, it'll display all of the business's reviews
* `POST /api/businesses` - users can create a business
* `DELETE /api/businesses/:businessesId` - users can delete their own business (making these optional) - revisit after doing entire proj
* `PATCH /api/businesses/:businessesId` - users can edit their own business (making these optional) - going to do other 3 doing entire proj
 