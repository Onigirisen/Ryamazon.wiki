## Sample State
``` javascript
{
  entities:{
    users:{
            1:{
                id: 1,
                email: '',
                name: ''
              },
            2:{
                id: 2,
                email: '',
                name: ''
              },
            3:{
                id: 3,
                email: '',
                name: ''
              }
          },
    products:{
                1:{
                  id: 1,
                  name: '',
                  description: '',
                  category: '',
                  price: 15.95
                },
                2:{
                  id: 2,
                  name: '',
                  description: '',
                  category: '',
                  price: 1099.99
                },
                3:{
                  id: 3,
                  name: '',
                  description: '',
                  category: '',
                  price: 10.99
                }
            },
    reviews:{
                1: {
                  id: 1,
                  author_id: 2,
                  product_id: 1,
                  body: '',
                  rating: 2
                },
                2: {
                  id: 2,
                  authorId: 3,
                  productId: 2,
                  body: '',
                  rating: 3
                },
                3: {
                  id: 3,
                  authorId: 1,
                  productId: 3,
                  body: '',
                  rating: 4
                }
            },
    cart:{
                1: {
                  id: 1,
                  userId: 2,
                  productId: 3,
                  numberOfItems: 5
                },
                2: {
                  id: 2,
                  userId: 3,
                  productId: 3,
                  numberOfItems: 10
                },
                3: {
                   id: 3,
                   userId: 5,
                   productId: 3,
                   numberOfItems: 15
                }
         }
    },
    ui: {
      loading: true,
      modal: false
    },
    errors: {
      login: ["Incorrect Login Credentials"],
      reviewForm: ["Review field cannot be empty"],
    },
    session: { currentUserId: 1 }
}
```