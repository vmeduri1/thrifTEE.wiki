Remove everything between these two lines
________________________________________


____________________________________________

Remove everything above because we use a modal and do not need seperate front end routes for user login, sign up or logout or guest



## `/`
This page displays the most recent apparel with their description, price, and image, as well as a scrolling feature to unveil new apparel (infinite scrolling).
* `GET /`

## `/about`
This page displays information about the creators, Vishaal, Natalie, Jonathan, and B. 

## `/tops`
This page displays information for the "tops" category. Product details, pricing, wishlist icons, etc.

## `/bottoms`
This page displays information for the "bottoms" category. Product details, pricing, wishlist icons, etc.

## `/accessories`
This page displays information for the "accessories" category. Product details, pricing, wishlist icons, etc.

## `/shoes`
This page displays information for the "shoes" category. Product details, pricing, wishlist icons, etc.

## `/tops/:id`
This page displays the product, and information, clicked on by the user. It displays product information, as well as allows users to add the product to their cart, sets the quantity to zero ("Sold Out").
* `GET /tops/:id`
* `PUT /tops/:id`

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