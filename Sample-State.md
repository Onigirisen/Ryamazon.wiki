## Sample State
``` javascript
{
  entities:{
    users:{
      1:{
        id: 1,
        email: 'johsnow@northofthewall.com',
        name: 'John Snow'
      },
      2:{
        id: 2,
        email: 'thedragonqueen626@ironthrone.io',
        name: 'Daenarys Targaryon'
      },
      3:{
        id: 3,
        email: 'thefaceless@noface.com',
        name: 'Aria Stark'
      }
   },
   products:{
      1:{
        id: 1,
        name: 'Mythril Dagger',
        description: 'A very sturdy, strong, and sharp dagger',
        category: 'Weapons',
        price: 1500.99
      },
      2:{
        id: 2,
        name: 'Valyrian Steel Sword',
        description: 'Helps you collect the tears of your enemies',
        category: 'Mythic Armaments',
        price: 3509.95
      },
      3:{
        id: 3,
        name: "Bran's Wheelchair",
        description: 'The three eyed crow sat on this',
        category: 'Wheelie',
        price: 24000.99
      }
   },
   reviews:{
      1: {
        id: 1,
        authorId: 2,
        productId: 1,
        body: 'It is very sharp. Beware!',
        rating: 2
      },
      2: {
        id: 2,
        authorId: 3,
        productId: 2,
        body: 'Not only does it help with the tears it also helps with the whole enemy problem',
        rating: 3
      },
      3: {
        id: 3,
        authorId: 1,
        productId: 3,
        body: 'It is just a wheelchair made of wood...',
        rating: 4
      }
   },
   carts:{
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
  session: { 
    currentUserId: 1 
  }
}
```