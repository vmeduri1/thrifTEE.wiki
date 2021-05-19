# Users

## Sign Up
* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
     * When I'm on the `/sign-up` page:
         * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
          * I would like the website to log me in upon successful completion of the sign-up form.
            * So that I can seamlessly access the site's functionality.
   * When I enter invalid data on the sign-up form:
      * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * I would like to attempt to sign up again without needing to refill the form fields I entered valid data into.

## Log In
* As a registered user, I want to be able to log in to the website via a log-in form.
   * When I'm on the `/login` page:
      * I would like to be able to enter my email and password on a clearly laid out form.
      * I would like the website to log me in upon successful completion of the login form. 
         * So that I can seamlessly access the site's functionality.
   * When I enter invalid data on the log-in form:
      * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
         * So that I can try again without needing to refill forms I entered valid data into.

## Guest User
* As an unregistered user, I would like a clear and easy to find button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
   * When I'm on either the `/sign-up` or `/login` page:
      * I can click on a Guest User button to log me in and allow me access as a normal user.
         * So that I can test the site's features and functionality without needing to stop and enter credentials.

## Log Out
* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
   * While on any page of the site:
      * I can log out of my account and be redirected to the homepage `/`.
          * So that I can easily log out to keep my information secure.


# Product Listing

## View items for sale
*  As a logged in _or_ unregistered user, I want the ability to view items for sale on the website
  * When I'm on the `/` page:
    * I can browse and click on the different categories to view the category and the items on that page.


# Searching for a(n) item(s)
*  As a logged in _or_ unregistered user, I want the ability to look for a specific / type / category of apparel
  * When I'm on any page:
    * I can use the nav bar or search bar to find a particular item.
      * When using the search bar I will be sent to a search page with results.

## Adding an item(s) to the cart
* As a logged in _or_ unregistered user, I want the ability to update a quantity of an item in my current cart
  * When I'm on the `/checkout` page:
    * I can use the + button to add a given item if I choose



# Checkout

## View checkout
* As a logged in _or_ guest user, I want the ability to view items in my cart
  * When I'm on the `/checkout` page:
    * I can view the contents of the cart showing item name, price, quantity, size, the color, sub total, total (inc'd shipping)
    * If I'm a signed in user that's already purchased something, the form can pre-populate with their name, credit card info, billing address, and shipping address.
    * If I'm a signed in user that's not purchased something or guest user, I can fill in my information in a form that asks me my name, credit card info, shipping address, and billing address.

## Thank You Page 
    * When I'm on the`/thank-you` page:
       * Upon successful purchase, the user will be redirected to a confirmation page. "Thank you for purchasing." 

## Removing Items (updating)
* As a logged in _or_ unregistered user, I want the ability to remove a(n) item(s) in my cart
  * When I'm on the `/checkout` page:
    * I can use the - button to remove a given item if I choose




## Checkout and pay
* As a logged in or Guest User, I want the ability to checkout my current cart and pay
 * When I'm on the `/checkout` page:
  * As a logged in user I can click checkout to pay which will 
   # Guest User



* As an unregistered user, I would like a clear and easy to find button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
   * When I'm on either the `/sign-up` or `/login` page:
      * I can click on a Guest User button to log me in and allow me access as a normal user.
         * So that I can test the site's features and functionality without needing to stop and enter credentials.
  * I can click the checkout button to finalize my order by proceeding to the payment and shipping forms

nat: being logged in isn't shouldn't be required to purchase


# Wishlist

## View wishlist
* As a logged in user, I want the ability to view my wishlist by clicking on the wishlist button
  * When I'm on the `/wishlist` page:
    * I can click on my items to view their own product page


## Add to wishlist
* As a logged in user, I want the ability to add a specific piece of apparel into my wishlist
  * When I'm on any product page:
    * I can click on the button to add an item to a wishlist
