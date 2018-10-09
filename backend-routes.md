## HTML
* `GET / StaticPagesController#root`

## API Endpoints
### `users` 
* `GET /api/users/:id` - user's profile page with their reviews (bonus)
* `POST /api/users` - sign up

### `session`
* `POST /api/session` - log in 
* `DELETE /api/session` - log out

### `business`
* `GET /api/businesses` - returns a collection of businesses
* `GET /api/businesses/:id` - returns a single business with a rating with all associated reviews
* `GET /api/tags/:id/businesses` returns a tag with all associated businesses

### `reviews`
* `POST /api/businesses/:business_id/reviews` - creates reviews belonging to a certain business
* `PATCH /api/reviews/:id` - user can edit their own review
* `DELETE /api/reviews/:id - user can remove their own review

