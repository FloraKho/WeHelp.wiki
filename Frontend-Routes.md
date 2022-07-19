## Navigation Bar
> * Logo
> * Search/Filter
> * About-us
> * Demo user
> * Login/Signup (for logged out user)
> * Logout (for logged in user)



## Home Page '/'
This page displays the splash page.\
**Link:**
> * /login
> * /signup
> * /businesses

## Businesses Page '/businesses' 
This page displays all the businesses based on research.\
**Link:**
> * /businesses/:id

## Business Posting Page '/businesses/new'
This page displays a business posting form and allows user to post a business.\
**API:**
> * POST /businesses

## User Business Detail Page '/businesses/:id'
This page displays a business's details that was posted by the logged in user.\
**API:**
> * PUT /businesses/:id
> * DELETE /businesses/:id
> * POST /reviews

## User Review Page '/users/reviews'
This page displays all the reviews that were posted by the logged in user.\
**Link:**
> * /reviews/:id
**API:**
> * PUT /reviews/:id
> * DELETE /reviews/:id

## User Review Detail Page '/reviews/:id'
This page displays a review's detail that was posted by the logged in user.\
**Link:**
> * /user/reviews
**API:**
> * PUT /reviews/:id
> * DELETE /reviews/:id


## Map