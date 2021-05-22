## Users

#### `api/users`
 * POST- Create an user

#### `api/users/:id`
 * GET - user profile
 * PATCH - update user details
 * DELETE - deletes a user

#### `api/users/:id/wishlist`
 * GET - views users items in the wishlist

#### `api/users/:id/wishlist/:id`
 * DELETE - deletes a item in wishlist



## Login
#### `api/auth/login`
* `POST /login` 



## Logout
#### `api/auth/logout`
* `DELETE /login` 



## Sign-up
#### `api/auth/sign-up`
* `POST /sign-up` 

## Categories
#### `api/products/categories/:name`
* GET - to show the items within that category type

## Products
#### `api/products/productId`
* GET - to show the specific item
* PATCH - to update the product regarding qty and picture update
* DELETE - to delete the product if needed

## Orders
#### `api/users/:id/orders`
* GET - to show the specific order
* POST - to create a new order for a user
