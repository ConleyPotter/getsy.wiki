### HTML
* `GET / StaticPagesController#root`


### API Endpoints

#### users 
* `GET / api/users` - returns the user's profile 
* `POST / api/` - sign up 


#### session
* `POST / api/` - login 
* `DELETE / api/` - logout 


#### products 
* `GET / api/products` - returns all products 
* `GET / api/products/:id` - returns a single product 
* `POST / api/products` - protected route to create a product listing
* `GET / api/products/:category` - returns all products in a category
* `DELETE / api/products/:id` - delete a product listing
* `PATCH / api/products/:id/edit` - edit a product listing

#### shopping cart
* `GET / api/cart/:id` - protected route to show all products in the cart
* `POST / api/cart/:id` - protected route to add to cart
* `DELETE / api/cart/:id` - protected route to empty a cart
* `PATCH / api/cart/:id/edit` - update a cart

#### Reviews 
* `GET / api/products/:product_id/reviews` - shows all reviews for a product
* `GET / api/reviews/:id` - shows a single review
* `POST / api/products/:product_id/reviews` - write a new review
* `PATCH / api/reviews/:id` - edit a review
* `DELETE / api/reviews/:id` - delete a review
