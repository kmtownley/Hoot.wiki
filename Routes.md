# Hoot Routes
## Frontend Routes 
* `/signup`
* `/login`
* `/search` - homepage
* `/reviews/new` - create a review
* `/reviews/reviewId` - show review
* `/businesses` - search bar for all businesses 
* `/businesses/:businessId`- show business

## API Endpoints 
## `users` 
* `POST /api/users` - user login 

## `businesses`
* `GET /api/businesses` - returns appropriate businesses filtered by `data`/`params`
* `GET api/businesses/:id` - returns select business

## `reviews`
* `GET /api/businessId/reviews` - returns appropriate reviews filtered by `business_id`
* `GET /api/reviews/:id` - returns a review 
* `POST /api/reviews` - creates a review 
* `PATCH /api/reviews/:id` - edits a review 
* `DELETE /api/reviews/:id` - deletes current user's review

