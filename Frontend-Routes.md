# User-facing routes
## `/user/login`
### Log in Page
This page displays a log in form.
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

## '/cart'
This page displays all the items in the cart that the customer has added from the homepage. The customer can see the quantity (1 or 0), name, and image of the product. They can also update it from 1 to 0, or vice-versa, in which case, the cart will update accordingly.
* `GET /cart`
* `POST /cart`

## '/checkout'
This page displays the checkout page with the credit card information form, pre-populated if it's a returning customer, an empty form if it's a guest user or a first-time customer.
* `GET /checkout`
* `POST /checkout`