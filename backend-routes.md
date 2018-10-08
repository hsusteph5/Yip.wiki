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
* `GET /api/businesses/:id` - returns a single business with all associated reviews

### `reviews`
* `POST /api/businesses/:business_id/reviews` - creates reviews belonging to a certain business
* `PATCH /api/reviews/:id` - users can edit their own review
* `DELETE /api/reviews/:id` - remove a review

### `tags`
* `GET /api/tags/:id` fetches one tag with all associated businesses
* `GET /api/businesses/:business_id/tags` fetches all the tags for a business
