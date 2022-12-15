
```js

{
  entities: {
    users: {
      1: {
        id: 1,
        firstName: 'Ethan',
        lastName: 'Graham',
        phoneNumber: '0000000000',
        email: 'ethangraham43@gmail.com',
      }
    },
    restaurants: {
      5: {
        id: 5,
            name: 'STK - NYC - Midtown',
            address: '1114 6th Ave, New York, NY 10036',
            priceRange: '$31 to $50',
            phoneNumber: '(646) 624-2455',
            openTime: '11am',
            closeTime: '12am',
            avgRating: 4.0,
            cuisine: 'American',
            numReviews: 7342,
            description: "STK artfully blends two concepts into one—the modern steakhouse and a chic lounge. A large central lounge area is furnished with creamy leather banquettes and textured crocodile tiles, and is surrounded by an elevated dining room for more formal dining. Theatrical lights illuminate each table, while a DJ creates an energetic vibe throughout the entire space. STK Midtown is located in Midtown Manhattan, just steps from the bustling Theatre District. STK Midtown includes an outdoor patio and separate bar during summer months. As anticipated, steak is the main attraction. With a chic and modern mindset, STK offers small, medium and large cuts of meat, as well as naturally raised options and market fresh fish entrees. Aside from steak, signature items include Parmesan Truffle Fries; Lil’ BRGs; Crispy Lobster Tail; Sweet Corn Pudding; and Jumbo Lump Crab Salad.

            STK follows all local guides for Health and Safety procedures.",
            file: 'https://connectable-seeds.s3.us-east-2.amazonaws.com/47150903.jpg',
            fileName: '47150903.jpg'
      },
    },
    favorites: {
        1: {
           id: 1
           userId: 1, 
           restaurantId: 5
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
