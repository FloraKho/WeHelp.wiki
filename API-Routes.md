# User
* `POST /api/users` - sign up a new user
* `GET /api/users/:userId` - display user's profile (including businesses and saved)

# Session
* `POST /api/session` - log in to user's account
* `DELETE /api/session` - log out to user's account
* `GET /api/session` - restore session user
* `Get /api/demouser` - log in as demo user

# Business
* `GET /api/businesses` - read a list of businesses based on the search
* `GET /api/businesses/:businessId` - read a specific business information
* `POST /api/businesses` - create a new business
* `PUT /api/businesses/:businessId` - update business information
* `DELETE /api/businesses/:businessId` - delete business


# Review

