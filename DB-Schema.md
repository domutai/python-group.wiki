Users ⇔ Products: One user can create many products.

Users ⇔ Reviews: One user can write many reviews, tied to specific products.

Users ⇔ Favorites: Many-to-many relationship between users and products (via Favorites).

Users ⇔ Shopping Cart: One user can have many products in their cart.

Users ⇔ Products via Favorites
1. Users can favorite many products.
2. Products can be favorited by many users.
3. The Favorites table facilitates this many-to-many relationship by storing a record for each user-product pair.

![Schema](https://github.com/user-attachments/assets/af75522f-9955-479a-a5ca-a9984141d7f6)
