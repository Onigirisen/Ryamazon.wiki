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
                  price: float#
                },
                2:{
                  id: 2,
                  name: '',
                  description: '',
                  category: '',
                  price: float#
                },
                3:{
                  id: 3,
                  name: '',
                  description: '',
                  category: '',
                  price: float#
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
                  author_id: 3,
                  product_id: 2,
                  body: '',
                  rating: 3
                },
                3: {
                  id: 3,
                  author_id: 1,
                  product_id: 3,
                  body: '',
                  rating: 4
                }
            },
    cart:{
                1: {
                  id: 1,
                  user_id: 2,
                  product_id: 3,
                  number_of_items: 5
                },
                2: {
                  id: 2,
                  user_id: 3,
                  product_id: 3,
                  number_of_items: 10
                },
                3: {
                   id: 3,
                   user_id: 5,
                   product_id: 3,
                   number_of_items: 15
                }
         }
    },
    ui: {
      loading: [true, false],
      modal: [true, false]
    },
    errors: {
      login: ["Incorrect Login Credentials"],
      reviewForm: ["Review field cannot be empty"],
    },
    session: { currentUserId: 1 }
}
```