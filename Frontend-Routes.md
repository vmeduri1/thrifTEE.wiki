# User-facing routes

## Demo Login
* `POST /demo-login`
Dedicated route to login demo user as registered user


* `GET /login`
* `POST /login`
* `POST /guest`

## `/user/logout`
* `POST /logout`

## `/user/sign-up`
### Sign up page
This page displays a sign up form.
* `GET /sign-up`
* `POST /sign-up`

## '/'
This page displays the most recent apparel with their description, price, and image, as well as a scrolling feature to unveil new apparel (infinite scrolling).
* `GET /`

## '/about'
This page displays information about the creators, me (Vishaal), Natalie, Jonathan, and B. 

## '/tops'

## '/bottoms'

## '/accessories'

## '/shoes'

## '/products/:id'
This page displays the product, and information, clicked on by the user. It displays product information, as well as allows users to add the product to their cart.
* `GET /products/:id`
* `POST /products/:id`

## '/users/:id/wishlist'
This page displays all the products a customer has 'Hearted' and allows them to add these products to their cart with a '+' sign. The customer also has the option to delete products from their wishlist.
* `GET /wishlist`
* `PATCH /wishlist`

## '/checkout'
This page displays the checkout page with the credit card information form, pre-populated if it's a returning customer, an empty form if it's a guest user or a first-time customer. The customer can finalize their purchase here after filling in the required information, and the page refreshes to "Successful!"
This page also displays all the items in the cart that the customer has added from the homepage. The customer can see the quantity (1 or 0), name, and image of the product. They can also update it from 1 to 0, or vice-versa, in which case, the cart will update accordingly.
* `GET /checkout`
* `POST /checkout`