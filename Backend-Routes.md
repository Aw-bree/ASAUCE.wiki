# Backend Routes
## HTML
* `GET / StaticPagesController#root`
## API Endpoints
### `users`
* `GET /api/user - returns the user information for the Cart feature and homepage`
* `POST /api/users - sign up`
### `session`
* `POST /api/session - log in`
* `DELETE /api/session - log out`
### `products`
* `GET /api/products/:id - returns product`
### `product_items`
* `GET /api/product_items - returns relevant productItems`
* `GET /api/product_items/:id - returns productItem`
### `carts`
* `GET /api/carts/:id - returns relevant cart`
### `cartItems`
* `GET /api/:cart_id/cart_items - returns relevant cart items`
* `POST /api/carts/:cart_id/cart_items/new - adds a cart item`
* `PATCH /api/carts/:cart_id/cart_items/:id - edit a cart item`
* `DELETE /carts/:cart_id/cart_items/:id - remove a cart item`
### `filters`
* `GET /api/products - return all filters`
### `product_filters`
* `GET /api/products?{query_parameters}` - Returns products matching filter parameters
### `Search`
* `GET /api/products?{query_parameters}` - Returns products matching search parameters

