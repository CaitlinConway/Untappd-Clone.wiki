# API Endpoints

### users
- GET api/users
  - returns all users
- Get api/users/:userId
  - returns user based on wildcard ID
- Post api/users
  - Sign-up for an account

### Reviews
- GET api/reviews
  - returns all reviews
- GET api/reviews/user/:userId
  - returns drink log for a user based on wildcard ID
- GET api/reviews/beer/:beerId
  - returns drink log for a user based on wildcard ID
- POST api/reviews

### Beers
- Get api/beers
   - returns all beers

### Breweries 
- Get api/breweries
  - returns all breweries
  - creates new drink review
- PATCH api/reviews/:reviewId
  - edits a drink log
- DELETE api/reviews/:reviewId
  - deletes a drink log