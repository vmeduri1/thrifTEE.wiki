# Session

### Login
#### `api/auth/login`
- **POST** - Creates an existing user's session (`/login`)

### Logout
#### `api/auth/logout`
- **DELETE** - Deletes the current user's session (`/login`)

### Sign-up
#### `api/auth/sign-up`
- **POST** - Creates a new user's session (`/sign-up`)





# Users

### `api/users`
- **POST** - Creates a user

### `api/users/:id`
- **GET** - Retrieves a user's profile
- **PATCH** - Updates a user's profile details
- **DELETE** - Deletes a user account

### `api/users/:id/wishlist`
- **GET** - Retrieves all items in a user's wishlist 

### `api/users/:id/wishlist/:id`
- **DELETE** - Deletes an item in a user's wishlist




# Products

#### `api/products/productId`
- **GET** - Retrieves a specific product
- **PATCH** - Updates a product's details, such as quantity and picture
- **DELETE** - Deletes a product




# Categories

#### `api/products/categories/:name`
- **GET** - Retrieves all items within a category



# Orders
#### `api/users/:id/orders`
- **GET** - Retrieves a user's orders
- **POST** - Creates a new order for a user
