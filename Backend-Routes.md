# API Endpoints

### users
- GET api/users
  - returns all users
- Get api/users/:userId
  - returns user based on wildcard ID
- Post api/users
  - Sign-up for an account

### drinks
- GET api/drinks
  - returns all drinks
- GET api/drinks/user/:userId
  - returns drink log for a user based on wildcard ID
- GET api/drinks/:drinkId
  - returns drink log for a user based on wildcard ID
- PATCH api/drinks/:drinkId
  - edits a drink log
- DELETE api/drinks/:drinkId
  - deletes a drink log