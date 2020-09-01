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
  - returns drink log for a beer based on wildcard ID
- POST api/reviews
  - creates a review
- PATCH api/reviews/:reviewId
  - edits a review based on wildcard ID
- DELETE api/reviews/:reviewId
  - deletes a review based on wildcard ID
 
### Beers
- GET api/beers
   - returns all beers
- GET api/beers/:beerId
   - returns beer based on wildcard ID

### Breweries 
- GET api/breweries
  - returns all breweries
- GET api/breweries/:breweryId
  - returns brewery based on wildcard ID
