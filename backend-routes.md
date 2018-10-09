## HTML
* `GET / StaticPagesController#root`

## API Endpoints
### `users` 
* `GET /api/users` - return all the users?
* `GET /api/users/:id` - user's profile page with their reviews (bonus)
* `POST /api/users` - sign up

### `session`
* `POST /api/session` - log in 
* `DELETE /api/session` - log out

### `business`
* `GET /api/businesses` - returns all business (filtered by tags) (for the search query?) or for front page
* `GET /api/businesses/:id` - returns a single business with a rating with all associated reviews
* `PATCH /api/businesses/:id` - update the business (bonus)
* `GET /api/businesses/:business_id/tags` return all the tags for a business
* `PATCH /api/businesses/:id` - update the business (bonus)


### `reviews`
* `POST /api/businesses/:business_id/reviews` - creates reviews belonging to a certain business
* `PATCH /api/reviews/:id` - user can edit their own review
* `DELETE /api/reviews/:id - user can remove their own review

### `tags`
* `GET /api/tags/:id` returns a tag with all associated businesses
