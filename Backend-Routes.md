# Backend Routes
##HTML
* `GET / StaticPagesController#root`
## API Endpoints
### `users`
* `GET /api/user - returns the user information for the Cart feature and homepage`
* `POST /api/users - sign up`
### `session`
* `POST /api/session - log in`
* `DELETE /api/session - log out`
### `products`
* `GET /api/products - returns relevant products (filtered by data/params)`
* `GET /api/products/:id - returns product`
### `product_items`
* `GET /api/product_items - returns relevant productItems (filtered by data/params)`
* `GET /api/product_items/:id - returns productItem`
### `carts`
* `GET /api/carts/:id - returns relevant cart (filtered by data/params)`
### `cartItems`
* `GET /api/cart_items - returns relevant cart items (filtered by data/params)`
* `POST /api/carts/:cart_id/cart_items - adds a cart item`
* `PATCH /api/carts/:cart_id/cart_items/:id - edit a cart item`
* `DELETE /carts/:cart_id/cart_items - remove a cart item`