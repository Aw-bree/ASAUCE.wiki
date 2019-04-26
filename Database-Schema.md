## `users`
| column name       | data type | details                  |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `created_at`      | timestamp | not null                  |
| `updated_at`      | timestamp | not null                  |
| `email`           | string    | not null, indexed         |
| `password_digest` | string    | not null                  |
| `session token`   | string    | not null, indexed, unique |
| `first name`      | string    | not null                  |
| `last name`       | string    | not null                  |
| `date of birth`   | date      | not null                  |
| `gender`          | string    | not null                  |
| `country`          | string    | not null                 |
| `email lists`     | string    | not null, array true, default: []                       |
* index on username, unique: true
* index on session_token, unique: true

## `products`
|  column name | data type | details |
| --- | --- | --- |
|  `id` | integer | not null, primary key |
|  `created_at` | timestamp | not null |
|  `updated_at` | timestamp | not null |
|  `product_code` | integer | not null |
|  `business` | string | not null |
|  `range` | string | not null |
|  `category` | string | not null |
|  `sub_category` | string | not null |
|  `brand` | string | not null |
|  `title` | string | not null |
|  `color` | string | not null |
|  `ships_to` | string | not null |
|  `model_size` | string | not null |
|  `model_height` | string | not null |
|  `fabric_stretch` | string | not null |
|  `fabric_material` | string | not null |
|  `main_fiber_content` | string | not null |
|  `care_advice` | string | not null |
|  `care_instructions` | string | not null |
|  `price` | decimal | not null, scale: 2 |
|  `markdown` | decimal | scale: 2 |
|  `search_tags` | string | not null, array true, default: [] | 

## `products_items`
|  column name | data type | details |
| :--- | :--- | :--- |
|  `id` | integer | not null, primary key |
|  `created_at` | timestamp | not null |
|  `updated_at` | timestamp | not null |
|  `product_id` | integer | not null, foreign key |
|  `size` | string | not null |
|  `state` | string | not null |

## `orders`
|  column name | data type | details |
| :--- | :--- | :--- |
|  `id` | integer | not null, primary key |
|  `created_at` | timestamp | not null |
|  `updated_at` | timestamp | not null |
|  `user_id` | integer | not null, foreign key |
|  `delivery_type` | string | not null |
|  `shipping_state` | string | not null |

## `order_items`
|  column name | data type | details |
| --- | --- | --- |
|  `id` | integer | not null, primary key |
|  `created_at` | timestamp | not null |
|  `updated_at` | timestamp | not null |
|  `order_id` | integer | not_null, foreign key |
|  `product_item_id` | integer | not_null, foreign key |

## `filters`
|  column name | data type | details |
| --- | --- | --- |
|  `id` | integer | not null, primary key |
|  `created_at` | timestamp | not null |
|  `updated_at` | timestamp | not null |
|  `filter_attribute` | string | not null |
|  `filter_option` | string | not null |