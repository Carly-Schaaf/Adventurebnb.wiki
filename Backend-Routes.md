### HTML
* `GET /` `StaticPagesController#root`

### API Endpoints
## `users`
* `GET /api/users/:user_id` - returns a user's profile page
* `POST /api/users` - sign up

## `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

## `listings`
* `GET /api/listings` - returns relevant listings (filtered by location and date-range in `data`/`params`)
* `GET /api/listings/:id` - returns a listing
* `POST /api/listings` - creates a listing
* `PATCH /api/listings/:id` - edits a listing
* `DELETE /api/listings/:id` - removes a listing

## `bookings`
* `GET /api/bookings` - returns relevant bookings (filtered by `data`/`params`)
  * Since all of a user's bookings will only be rendered by the `ProfileComponent`, do I need this `GET` route for bookings?
* `GET /api/bookings/:id` - returns a booking
* `POST /api/listings/:id/bookings` - creates a booking
* `PATCH /api/bookings/:id` - edits a booking
* `DELETE /api/bookings/:id` - removes a booking

## `reviews`
* `GET /api/reviews` - returns relevant reviews (filtered by `data`/`params`)
   * Since reviews will only be rendered by `ListingShow` and the `ProfileComponent` (i.e. only on a listing page and user profile page), do I need this `GET` route for reviews?
* `POST /api/listings/:listing_id/reviews` - creates a review
