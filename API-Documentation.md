# API Documentation
## Register: Create a new user account.

URL: POST /register

Parameters: name, email, password

Response: User details with authentication token.

## Login: Authenticate a user and return a token.

URL: POST /login

Parameters: email, password

Response: User details with authentication token.

## Logout: Revoke the user's token.

URL: POST /logout

Middleware: auth:user/auth:admin

Response: Success message.

## Welcome

URL: GET /

## Learn More

URL: GET /learn-more

## Home Page
URL: GET /products

Middleware: auth:user/auth:admin

Response: List of products

## Detail Product

URL: GET /products/showdetail2/{id}/{category_id}

Middleware: auth:user/auth:admin

Response: Display the selected product and a list of products in the same category

## Order Confirm

URL: POST /products/{id}/buy

Parameters: address, phone

Middleware: auth:user/auth:admin

Response: Display order details, user information, and confirm some details.

## Order User

URL: GET /orders/user

Middleware: auth:user/auth:admin

Response: Display placed orders

## User Information

URL: /profile-user

Middleware: auth:user/auth:admin

Response: Display user information

## Filter Products

URL: GET /filter

Middleware: auth:user/auth:admin

Response: Display products by category or within a price range

## Home Page Admin

URL: GET /categories

Middleware: auth:admin

Response: Display available categories, user-placed orders, and functions to create, edit, delete categories, and manage products within them

## Create Category

URL: POST /categories/create

Parameters: name, image

Middleware: auth:admin

Response: Display a category information form

## Edit Category
URL: POST /categories/{categoryId}/edit

Parameters:name, image

Middleware: auth:admin

Response: Display a category information form 

## Show Products

URL: GET /categories/{categoryId}/showProducts

Middleware: auth:admin

Response: Display product information in the selected category

## Create Product

URL: POST /categories/{categoryId}/create/product

Parameters: name,detail,price,size,material,frame,condition,image

Middleware: auth:admin

Response: Display a product information form

## Edit Product
URL: POST /products/{productId}/edit

Parameters: name,detail,price,size,material,frame,condition,image

Middleware: auth:admin

Response: Display a product information form

## Search Order
URL: GET /categories?search=ts1%40gmail.com

Parameters: name(product) or email

Middleware: auth:admin

Response: Display the orders placed based on the information entered in the search bar

## Create Rate

URL: POST /rates/{product_id}/{email}/{order_id}

Parameters: product_id,email,order_id

Response: Save the user's review of the order.

## Show Rate By Product

URL: GET /rates/{product_id}

Parameters: product_id

Response: Display reviews for the specified product.

## Show Rate By Email

URL: GET /rates/email/{email}/{product_id}

Parameters: product_id,email

Response: Display all user reviews.













