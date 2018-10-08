## HTML
* `GET / StaticPagesController#root`

## API Endpoints
### `users` 
* `GET /api/users` - return user information and their ratings
* `POST /api/users` - sign up

### `session`
* `POST /api/session` - log in 
* `DELETE /api/session` - log out

### `business`
* `GET /api/businesses` - returns all relevant business (filtered by tags)
* `GET /api/businesses/:id` - returns a single business

### `reviews`
* `GET /api/businesses/:id/reviews` - returns all relevant reviews (filtered by business)
* `GET /api/reviews/:id` - returns a single relevant review (for the main page)
* `POST /api/reviews/:id` - creates a review
* `PATCH /api/reviews/:id` - edit a review
* `DELETE /api/reviews/:id` - remove a review

### `tags`
* `POST /api/businesses/:business_id/:tags` - creates a tag
* `DELETE /api/businesses/:business_id/:tags` - deletes a tag

### `tagging`
