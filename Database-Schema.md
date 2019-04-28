## `users`
| column name       | data type | details                  |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `created_at`      | timestamp | not null                  |
| `updated_at`      | timestamp | not null                  |
| `email`           | string    | not null, indexed         |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `first_name`      | string    | not null                  |
| `last_name`       | string    | not null                  |
| `date_of_birth`   | date      |                   |
| `gender`          | string    | not null                  |
| `country`          | string    | not null                 |
| `email_lists`     | string    | array true, default: []                    |
* index on username, unique: true
* index on session_token, unique: true

## `products`
|  column name | data type | details |
| --- | --- | --- |
|  `id` | integer | not null, primary key |
|  `created_at` | timestamp | not null |
|  `updated_at` | timestamp | not null |
|  `product_code` | integer | not null |
|  `ships_to` | string |  |
|  `model_size` | string |  |
|  `model_height` | string |  |
|  `fabric_stretch` | string |  |
|  `fabric_material` | string |  |
|  `main_fiber_content` | string |  |
|  `care_advice` | string |  |
|  `care_instructions` | string |  |
|  `price` | decimal | not null, scale: 2 |
|  `markdown` | decimal | scale: 2 |

## `filters`
|  column name | data type | details |
| --- | --- | --- |
|  `id` | integer | not null, primary key |
|  `created_at` | timestamp | not null |
|  `updated_at` | timestamp | not null |
|  `filter_attribute` | string | not null |
|  `filter_option` | string | not null |

## `product_filters`
|  column name | data type | details |
| --- | --- | --- |
|  `id` | integer | not null, primary key |
|  `created_at` | timestamp | not null |
|  `updated_at` | timestamp | not null |
|  `filter_id` | integer | not_null, foreign key |
|  `product_id` | integer | not_null, foreign key |

## `tags`
|  column name | data type | details |
| :--- | :--- | :--- |
|  `id` | integer | not null, primary key |
|  `created_at` | timestamp | not null |
|  `updated_at` | timestamp | not null |
|  `tag_name` | string | not null, indexed, unique |
|  `product_id` | integer | not null, foreign key |
* index on tag_name, unique: true

## `products_tags`
|  column name | data type | details |
| :--- | :--- | :--- |
|  `id` | integer | not null, primary key |
|  `created_at` | timestamp | not null |
|  `updated_at` | timestamp | not null |
|  `product_id` | integer | not null, foreign key |
|  `tag_id` | integer | not null, foreign key |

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

