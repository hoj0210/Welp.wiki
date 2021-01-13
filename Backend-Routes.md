## HTML
* `GET / StaticPagesController#root`

## API Endpoints
### `Users`
* `GET /api/users` - gets the information of the users who wrote the reviews on the business page
* `GET /api/users/:id` - gets the information of a particular user on the business page
* `POST /api/users` - user sign up

### `Session`
* `POST /api/session` - logs in the user
* `DELETE /api/session` - logs out the user

### `Businesses`
* `GET /api/businesses` - gets the index of the businesses according to the result
* `GET /api/businesses/:id` - gets the specific business, its profile page

### `Reviews`
* `GET /api/reviews` - gets the index of all reviews for a particular business (filtered out)
* `GET /api/reviews/:id` - gets the specific review for the user to either update or delete their own review
* `POST /api/reviews` - creates a new review, saves to the database
* `PATCH /api/reviews/:id` - updates/edits the review, only accessible to the user who created it
* `DELETE /api/reviews/:id` - deletes the review, only accessible to the user who created it 

 
[note to PM: I'm not quite sure if I am setting these routes correctly, because for example, when a review gets rendered on the business page, I feel like the routing needs to be nested or some sort to indicate that it is being rendered on the business page..]