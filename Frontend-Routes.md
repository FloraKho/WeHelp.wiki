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
> * businesses/:businessId

## Business Posting Page '/businesses/new'
This page displays a business posting form and allows user to post a business.\
**API:**
> * POST /businesses

## User Business Detail Page '/businesses/:id'
This page displays a business's details. 
**API:**
> * PUT businesses/:businessId
> * DELETE businesses/:businessId
> * POST /reviews

## User Review '/businesses/:id'
This page displays all the reviews.
**Link:**
> * /reviews/:reviewId
**API:**
> * PUT /reviews/:reviewId
> * DELETE /reviews/:reviewId

## User Review Detail Page '/reviews/:reviewId'
This page displays a review's detail.
**Link:**
> * /user/reviews
**API:**
> * PUT /reviews/:reviewId
> * DELETE /reviews/:reviewId

