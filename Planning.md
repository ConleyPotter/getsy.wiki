### User Auth:

Backend:

~1. Creating a Server - Lisa~ 

~2. Express / Node.js Routes - Conley~

~3. Database / Mongoose Models - David~

~4. User Login~

~5. Login Functionality - David~

~6. Passport setup - David~

~7. Validations - David~

Frontend:

1. React Setup -Lisa

2. Frontend Auth up to Session Forms - Lisa

3. Components (Session Forms) =>  - Lisa
      Styling 


~Test and Review - Conley~

Deploy to Heroku - Conley


### Product Listings
Backend:
1. Express/Node routes
2. Database/Mongoose Models 

schema: 
Name
Price
Img
Description
Owner_id

Frontend:
product index
product show 
product index for a user

MLabs setup

#### Tuesday night:
Product Frontend:

~1. product index - David~
2. product show - David

User_auth Frontend:

~1. navbar (shopping cart and logout dropdown menu) - Conley~
~2. navbar add in categories - Conley~
 3. index for product by category - Conley

Product backend:

~1. Find a product by user - Lisa~ 
~2. Route for find all products by category - Lisa~ 
 3. Add categories to the products db - Lisa
~4. Splash~

#### Wednesday night:

Product frontend: 
~1. product show styling - Lisa~
~2. product index styling - Lisa~

1. product index by category - Conley 

1. user profile frontend - David 
2. create/edit a listing form (for the profile page) - David

#### Thursday night:
1. product index by category - David
- create a grid for the category / index product pages
- redirect when hitting a different category link (redirects the first time, but needs to redirect when clicking a different category from that page)

***

1. user profile frontend styling - Conley 
2. create/edit a listing form (for the profile page) - Conley
3. Add and test in edit/create functionality and buttons - Conley

***

1. Upload images to s3 - Lisa
2. Clean up permissions / make it read only to public - Lisa
3. In the app, make sure each product will render with an image - Lisa


***

### Shopping Cart
Backend:
Shopping cart would be a sub-document on a User document.
Shopping cart would be it's own model with basic get/post/delete/patch routes
Model: owner_id, object_id, quantity

1. User model holds no reference to a shopping cart item at all.
2. The way we find a user's shopping cart items is by searching all ShoppingCartItems by user_id.
 * Update/create => if that search returns ShoppingCartItems, we check to see if any of them match the product_id
  * if they don't, we create one
  * if they do exist, we update
  * deleting should be done the same way.
3. Backend routes are not going to be nested, will just be /cart

Frontend:

#### Weekend?

shopping cart
* backend
  - Conley
* frontend + styling
  - David

aws config
- aws - David

create/edit product
- Lisa

delete product
* Lisa

aws 
 * image upload for both profile and product 

finish product 
 * deletion message? (json return message) / test create 

shopping cart 
 * frontend state/data from backend 