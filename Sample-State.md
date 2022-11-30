
```js

{
  entities: {
    users: {
      1: {
        id: 1,
        firstName: 'Ethan',
        lastName: 'Graham',
        username: 'ethangraham43',
        email: 'ethangraham43@gmail.com',
      }
    },
    restaurants: {
      5: {
        id: 5,
        name: 'Kame',
        cuisine: 'Japanese',
        address: '330 8th Ave, New York, NY 10001'
        phoneNumber: '(917) 391-8587',  
        openTime: 11am
        closeTime: 10pm     
      },
    },
    favorites: {
        1: {
           id: 1
           userId: 1, 
           restaurantId: 5
        }
    },
    reviews: {
        1: {
           id: 1
           userId: 1, 
           restaurantId: 5
           rating: 5
        }
    },
    reservations: {
        1: {
           id: 1
           userId: 1, 
           restaurantId: 5,
           date: '12/2/22',
           time: 8pm,
           seats: 6
        }
    }
  },
  ui: {
    loading: true/false,
    modal: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"]
  },
  session: { currentUserId: 25 }
}

```js
