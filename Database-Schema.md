
![Database Schema](https://media.discordapp.net/attachments/844746106016890891/845352696034492486/Screen_Shot_2021-05-21_at_12.28.12_PM.png)

## `users`
| column name   | data type | details                   |
|---------------|-----------|---------------------------|
| id            | int       | not null, primary key     |
| fname         | string    |                           |
| lname         | string    |                           |
| cc_card_no    | int.      |                           |
| cc_expir      | date      |                           |
| email         | string    | not null                  |
| address       | string    |                           |
| zip_code      | int       |                           |
| state         | string    |                           |
| address       | string    |                           |
| hashedPW      | string    |                           |
| created_at    | timestamp |                           |

## `products`
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| productId   | int       | primary key                    |
| sku         | string    | not null                       |
| name        | string    | not null                       |
| categories  | string    | not null                       |
| description | string    |                                |
| regular_price|numeric   |                                |
| discount_price|timestamp|                                |
| updated_at  | timestamp |                                |

## `orders`
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| orderId     | int       | primary key                    |
| user_id     | int       |                                |
| product_id  | int       |                                |
| status      | string    | not null                       |
| total       | numeric   | not null                       |
| created_at  | timestamp |                                |

* `user_id` references `users` table
* `product_id` references `products` table

## `wishlist`
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | int       | primary key                    |
| product_id  | int       | not null                       |
| user_id     | int       | not null                       |

* `product_id` references `products` table
* `user_id` references `users` table
