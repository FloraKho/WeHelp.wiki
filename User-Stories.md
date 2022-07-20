# Users

## Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
* When I enter invalid data on the sign-up form:
  * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
  * So that I can try again without needing to refill forms I entered valid data into.

## Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the log-up form.
      * So that I can seamlessly access the site's functionality
* When I enter invalid data on the log-up form:
  * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

## Demo User

* As an unregistered and unauthorized user, I would like an easy-to-find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

## Log Out

* As a logged-in user, I want to log out via an easy-to-find log-out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to `/`.
      * So that I can easily log out to keep my information secure.
  * User will be logged out after one week

# Business

## Create New Business

* As a logged-in user, I want to be able to:
  * When I'm on `/businesses/new`
    * Create a new business
      * So that I can list a new business on WeHelp (i.e. restaurants and boba milk tea shops)
    * Display the customers the map around the business
* A logged-out user cannot create a new business

## View Business

* As a logged-in/logged-out user, I want to be able to:
  * When I'm on `/businesses/:businessId`
    * View the individual businesses detailed information
    * View map of the businesses
      
## Updating Business

* As a logged-in user, I want to be able to:
  * When I'm on `/businesses/:businessId`
    * I can edit my business name, description and etc
      * So I can keep my business up-to-date

## Deleting Business

* As a logged-in user, I want to be able to:
  * When I'm on `/businesses/:businessId`
    * Delete my business, if it is no longer operating

# Reviews

## Create Reviews

- As a logged-in user, When I'm on `/businesses/:businessId`
    * I want to add a review to a business
      * So that I can share my opinion on a specific store

## View Reviews
- As a logged-in/logged-out user, When I'm on `/businesses/:businessId`
    * I want to view a specific business's reviews
      - So I can view other users' opinions on the store

## Update Reviews

* As a logged-in user, When I'm on `/businesses/:businessId`
    * Edit my reviews
      * So I can fix issues with my original review OR change my opinion about the store

## Delete Reviews

 * As a logged-in user, When I'm on `/businesses/:businessId`
    * Delete my review(s)
      * So I can rescind my opinion about a store

# Search

* As a logged-in/logged-out user, when I'm on the home page
  * Search according to the restaurant name, and get the related results back

# Map

* As a logged-in/logged-out user, when I'm on the individual business page `/businesses/:businessId`
  * I will see the map displayed on the page.
