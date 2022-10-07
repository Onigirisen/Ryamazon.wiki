# Backend Routes
## HTML
- ```GET /``` - ```StaticPagesController#root```
## API Endpoints
### ```users```
   - ```GET /api/users``` - returns the current user information 
   - ```POST /api/users``` - sign up

### ```session```
   - ```POST /api/session``` - Sign in
   - ```DELETE /api/session``` - Sign out

### ```cart```
   - ```GET /api/cart/:id``` - returns users cart
   - ```POST /api/cart``` - creates an item to cart
   - ```PATCH /api/cart/:id``` - edit an item in cart
   - ```DELETE /api/cart/:id``` - remove an in cart

### ```category```
   - ```GET /api/category/:id``` - returns a specific category

### ```products```
   - ```GET /api/products``` - returns all products
   - ```GET /api/products/:id``` - returns a specific product

### ```reviews```
   - ```POST /api/reviews``` - create a review
   - ```PATCH /api/reviews/:id``` - update a review
   - ```DELETE /api/reviews/:id``` - delete a review

