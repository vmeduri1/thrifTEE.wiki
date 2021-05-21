Remove everything between these two lines
________________________________________

# User-facing routes

* `GET /login` - remove ok?
* `POST /login` -remove ok?
* `POST /guest` -remove ok?

## `/user/logout` -remove ok?
* `POST /logout` -remove ok?

## `/user/sign-up` -remove all of this ok?
### Sign up page -remove ok?
This page displays a sign up form. - remove ok?
* `GET /sign-up`
* `POST /sign-up`
____________________________________________

Remove everything above because we use a modal and do not need seperate front end routes for user login, sign up or logout or guest



## `/`
This page displays the most recent apparel with their description, price, and image, as well as a scrolling feature to unveil new apparel (infinite scrolling).
* `GET /`

## `/about`
This page displays information about the creators, me (Vishaal), Natalie, Jonathan, and B. 

## `/categories/tops`

## `/categories/bottoms`

## `/categories/accessories`

## `/categories/shoes`

## `/products/:id`
This page displays the product, and information, clicked on by the user. It displays product information, as well as allows users to add the product to their cart.
* `GET /products/:id`
* `POST /products/:id` - don't think we need a post route

## `/wishlist`
This page displays all the products a customer has 'Hearted' and allows them to add these products to their cart with a '+' sign. The customer also has the option to delete products from their wishlist.
* `GET /wishlist`
* `PATCH /wishlist` - patch or put?

## `/checkout`
This page displays the checkout page with the credit card information form, pre-populated if it's a returning customer, an empty form if it's a guest user or a first-time customer. The customer can finalize their purchase here after filling in the required information, and the page refreshes to "Successful!"
This page also displays all the items in the cart that the customer has added from the homepage. The customer can see the quantity (1 or 0), name, and image of the product. They can also update it from 1 to 0, or vice-versa, in which case, the cart will update accordingly.
* `GET /checkout`
* `POST /checkout`

## `/thank-you`
Upon a successful checkout the user will be redirected to a thank you page confirming their order and their order number generated in the database.

## `/profile/MyAccount`
This page will display user's account details including email, password, name
* `GET /profile/MyAccount`
* `PUT /profile/MyAccount`