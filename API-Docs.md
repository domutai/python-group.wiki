# **Features List / MVP**

Etsy

Products

Users should be able to view all Products.

Users should be able to create a Product.

Users should be able to update their Product(s).

Users should be able to delete their Product(s).

Reviews

Users should be able to view all reviews on a Product.

Users should be able to create a review for a Product.

Users should be able to update their review for a Product.

Users should be able to delete their review from a Product.

Shopping Cart

Users should be able to view all products added to their cart.

Users should be able to add products to their shopping cart.

Users should be able to remove products from their shopping cart.

Users should be able to preform a "transaction" to complete their purchase.

Favorites

Users should be able to view all of their favorite products.

Users should be able to favorite products.

Users should be able to delete products from their favorites.

***


# **ENDPOINTS**

Users:

GET /api/users – Get All Users

GET /api/users/:id – Get user details.

POST /api/users – Register a new user.

POST /api/users/login – Log in an existing user.

DELETE /api/users/:id - Delete user

Required API for Etsy Features:

Products

GET /api/products - Users should be able to view all Products

POST /api/products - Users should be able to create a Product.

PUT /api/products/:id - Users should be able to update their Product(s).

DELETE /api/products/:id - Users should be able to delete their Product(s).


Reviews

GET /api/products/:id/reviews - Users should be able to view all reviews on a Product.

POST /api/products/:id/reviews - Users should be able to create a review for a Product.

PUT /api/reviews/:id - Users should be able to update their review for a Product.

DELETE /api/reviews/:id - Users should be able to delete their review from a Product.


Shopping Cart

GET /api/cart - Users should be able to view all products added to their cart.

POST /api/cart - Users should be able to add products to their shopping cart.

DELETE /api/cart/:id - Users should be able to remove products from their shopping cart.

POST /api/checkout - Users should be able to perform a "transaction" to complete their purchase.


Favorites

GET /api/favorites - Users should be able to view all of their favorite products.

POST /api/favorites - Users should be able to favorite products.

DELETE /api/favorites/:id - Users should be able to delete products from their favorites. 


***


# **USER STORIES**

### **0. Users Api**

**0.1 GET /api/users – Get All Users**

Retrieve a list of all registered users.

REQ:

Headers:

Content-Type: application/json

No Body is required.

RES:

200 OK

json

[

  {

    "id": 1,

    "firstName": "John",

    "lastName": "Doe",

    "email": "john.doe@example.com",

    "createdAt": "12-17-2024"

  },

  {

    "id": 2,

    "firstName": "Jane",

    "lastName": "Smith",

    "email": "jane.smith@example.com",

    "createdAt": "12-17-2024"

  }

]

Error Handling:

500 Internal Server Error

json

{ "error": "An unexpected error occurred while fetching users." }

**0.2 GET /api/users/:id – Get User Details**

REQ:

Headers:

Authorization: Bearer <token>

RES:

200 OK

json

{

  "id": 1,

  "firstName": "John",

  "lastName": "Doe",

  "email": "john.doe@example.com"

}

404 Not Found

json

{ "error": "User not found." }

**0.3 POST /api/users – Register a New User**

REQ:

Headers:

Content-Type: application/json

Body:

json

{

  "firstName": "John",

  "lastName": "Doe",

  "email": "john.doe@example.com",

  "password": "password"

}

RES:

201 Created

json

{

  "id": 1,

  "firstName": "John",

  "lastName": "Doe",

  "email": "john.doe@example.com"

}

400 Bad Request

json

{ "error": "Email already in use." }


**0.4 POST /api/users/login – Login a User**

REQ:

Headers:

Content-Type: application/json

Body:

json

{

  "email": "john.doe@example.com",

  "password": "password"

}

RES:

200 OK

json

{

  "id": 1,

  "firstName": "John",

  "lastName": "Doe",

  "email": "john.doe@example.com",

}

401 Unauthorized

json

{ "error": "Invalid credentials." }


**0.5 DELETE /api/users/:id – Delete User**

REQ:

Headers:

Authorization: Bearer <token>

RES:

200 OK 

json

{ "message": "User deleted successfully." }

403 Forbidden

json

{ "error": "Unauthorized to delete this user." } 


## **4 MVP FEATURES:**
### **1. Products API**

**1.1 GET /api/products – View All Products**

REQ:

Headers:

RES:

200 OK

json

[

  {

    "id": 1,

    "owner_id": 1

    "name": "Handmade Mug",

    "description": "A beautiful ceramic mug.",

    "price": 25,

    "previewImage": "url-to-image",

  }

]

**1.2 POST /api/products – Create a New Product**

REQ:

Headers:

Content-Type: application/json

Authorization: Bearer <token>

Body:

json

{

  "name": "Handmade Mug",

  "description": "A beautiful ceramic mug.",

  "price": 25,

  "previewImage": "url-to-image"

}

RES:

201 Created

json

{

  "id": 1,

  "owner_id": 1

  "name": "Handmade Mug",

  "description": "A beautiful ceramic mug.",

  "price": 25,

  "previewImage": "url-to-image",

}

**1.3 PUT /api/products/:id – Update a Product**

REQ:

Headers:

Content-Type: application/json

Authorization: Bearer <token>

Body:

json

{

  "name": "Updated Handmade Mug",

  "price": 30

}

RES:

200 OK

json

{

  "id": 1,

  "name": "Updated Handmade Mug",

  "description": "A beautiful ceramic mug.",

  "price": 30,

  "previewImage": "url-to-image"

}

**1.4 DELETE /api/products/:id – Delete a Product**

REQ:

Headers:

Authorization: Bearer <token>

RES:

200 OK

json

{ "message": "Product deleted successfully." }

### **2. Reviews API**

**2.1 GET /api/products/:id/reviews – View Reviews for a Product**

REQ:

No body

RES:

200 OK

json

[

  {

    "id": 1,

    "userId": 1,

    "stars": 5,

    "reviewText": "Great product!"

  }

]

**2.2 POST /api/products/:id/reviews – Add a Review**

REQ:

Headers:

Content-Type: application/json

Authorization: Bearer <token>

Body:

json

{

  "stars": 5,

  "reviewText": "Great product!"

}

RES:

201 Created

json

{

  "id": 1,

  "userId": 1,

  "stars": 5,

  "reviewText": "Great product!"

}

**2.3 PUT /api/reviews/:id – Update a Review**

REQ:

Headers:

Authorization: Bearer <token>

Body:

json

{

  "stars": 4,

  "reviewText": "Amazing product!"

}

RES:

200 OK

json

{

  "id": 1,

  "userId": 2,

  "stars": 4,

  "reviewText": "Amazing product!"

}

**2.4 DELETE /api/reviews/:id – Delete a Review**

REQ:

Headers:

Authorization: Bearer <token>

RES:

200 OK

json

{ "message": "Review deleted successfully." } 


### **3. Shopping Cart API**

**3.1 GET /api/cart – View All Items in Cart**

RES:

200 OK

json

[

  {

    "id": 1,

    "productId": 1,

    "quantity": 2,

    "userId": 1,
  }

]

**3.2 POST /api/cart – Add Product to Cart**

REQ:

Headers:

Authorization: Bearer <token>

Body:

json

{

  "productId": 1,

  "quantity": 2

}

RES:

201 Created

json

{

  "message": "Item added to cart successfully"

}

**3.3 PUT /api/cart/int:cart_id - Update Item Quantity 
REQ:

Headers:

Authorization: Bearer <token>

Body:

json

{

  "quantity": 2

}

RES:

200 

json

{
    "item": {
        "id": 10,
        "productId": 1,
        "quantity": 1,
        "userId": 1
    }
}

**3.4 DELETE /api/cart/<int:cart_id> – Remove Item from Cart**

REQ:

Headers:

Authorization: Bearer <token>

RES:

200 OK

json

{ "message": "Item removed from cart." }

**3.5. POST /api/cart/checkout – Perform Transaction**

REQ:

Headers:

Authorization: Bearer <token>

RES:

200 OK

json

{ "message": "Transaction completed successfully." } 


### **4. Favorites API**

**4.1 GET /api/favorites – View Favorite Products**

RES:

200 OK

json

[

  {

    "id": 1,

    "productId": 3

  }

]

**4.2 POST /api/favorites – Add Product to Favorites**

REQ:

Headers:

Authorization: Bearer <token>

Body:

json

{

  "productId": 3

}

RES:

201 Created

json

{

  "id": 1,

  "productId": 3

}

**4.3 DELETE /api/favorites/:id – Remove Product from Favorites**

REQ:

Headers:

Authorization: Bearer <token>

RES:

200 OK

json

{ "message": "Product removed from favorites." }
