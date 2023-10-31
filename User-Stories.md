> # User Stories

***
## Sign up
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
     * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
     * I would like the website to log me in upon successful completion of the sign-up form.
        * So that I can seamlessly access the site's functionality
  When I enter invalid data on the sign-up form:
     * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
        * So that I can try again without needing to refill forms I entered valid data into.
## Log in
* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
     * I would like to be able to enter my email and password on a clearly laid out form.
     * I would like the website to log me in upon successful completion of the log-in form.
        * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
     * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
        * So that I can try again without needing to refill forms I entered valid data into.
## Demo User
* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
     * I can click on a Demo User button to log me in and allow me access as a normal user.
        * So that I can test the site's features and functionality without needing to stop and enter credentials.
## Log Out
* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
     * I can log out of my account and be redirected to the home page.
        * So that I can easily log out to keep my information secure.
## Products
### Create Product
* As a logged in user, I want to be able to post new Products that a other users can look at
  * When I'm on the `/new-product` page:
     * I can fill out and submit a new Product
        * So that others can look at and buy my product to use
### Viewing Products
* As a logged in or logged out user, I want to be able to view a selection of Products that I may want to buy
  * When I'm on the `/products` page:
     * I can view sections/categories of products that I am interested in
        * So that I can look for the type of product that I want
### Updating Products 
* As a logged in user, I want to be able to edit my Products by clicking an Edit button associated with the Product
  * when I'm on the `manage-products` page:
     * I can click "Edit" to make changes to Products I have posted
        * So that I can fix any errors I make in my Products (or when I need to lower the price because no one will buy my Product)
### Deleting Products
* As a logged in user, I want to be able to delete my Products by clicking a "Delete" button associated with the Product
  * When I'm on the `manage-products` page:
     * I can click "Delete" to permanently delete a Product I have posted
        * So that users can't leave bad reviews once they buy my Product
##  Reviews
### Create Review
* As a logged in user, I want to be able to post new Reviews that a other users can look at
  * When I click on a "Create" review button a modal will open up:
     * I can fill out and submit a new Review for that Product
        * So that others can see how bad the Product is and shouldn't buy it
### Viewing Reviews
* As a logged in or logged out user, I want to be able to view a list of Reviews for a Product
  * When I'm on the `/categories/:categoryid/:id` page:
     * I can view a list of Reviews for that product
        * So that I can see how good a Product is before I buy it
### Updating Reviews
* As a logged in user, I want to be able to edit my Reviews by clicking an Edit button associated with the Review
  * when I'm on the `/categories/:categoryid/:id` page:
     * I can click "Edit" to make changes to Reviews I have posted
        * So that I can fix any errors I make in my Reviews 
### Deleting Reviews
* As a logged in user, I want to be able to delete my Reviews by clicking a "Delete" button associated with the Review
  * When I'm on the `/categories/:categoryid/:id` page:
     * I can click "Delete" to permanently delete a Review I have posted
        