# Sample State
---
```js
{
  entities: {
      users: {
          1: {
            id: 1,
            username: 'carly_ann',
            profilePhoto: 'https://cdn.pixabay.com/photo/2015/10/01/16/43/toucan-967334_960_720.jpg',
            },
          2: {
            id: 2,
            username: 'nlw',
            profilePhoto: 'https://cdn.pixabay.com/photo/2015/10/01/16/43/toucan-967334_960_720.jpg',
            }
          },
      listings: {
          1: {
            id: 1,
            title: "Bright, Central Apt. in Heart of Downtown Berkeley",
            description: "Renting out my apartment while I'm away for the summer. The apartment is clean, has wood-flooring throughout, and is just a 10-minute walk to UC Berkeley.",
            location: "Berkeley, CA",
            price: 95,
            ownerId: 1,
            maxGuests: 4,
            photos: ['https://cdn.pixabay.com/photo/2015/10/01/16/43/toucan-967334_960_720.jpg', 'https://cdn.pixabay.com/photo/2015/10/01/16/43/toucan-967334_960_720.jpg', 'https://cdn.pixabay.com/photo/2015/10/01/16/43/toucan-967334_960_720.jpg'],
          }
        },
      bookings: {
          1: {
            id: 1,
            listingId: 1,
            guestId: 2,
            arrivalDate: 2018/08/01,
            departureDate: 2018/08/30,
            numGuests: 1,
          }
        },
      reviews: {
          1: {
            id: 1,
            body: "Super clean. Carly was a fantastic host! But she didn't peel bananas before eating them. Kinda weirded me out.",
            listingId: 1,
            authorId: 2,
            accuracy: 4,
            communication: 5,
            cleanliness: 5,
            location: 4,
            check-in: 4,
            value: 4
          }
        },
      ui: {
         loading: true/false
        },
      errors: {
         login: ["Incorrect username/password combination"],
         listingForm: ["Listing title cannot be blank"],
        },
      session: { currentUserId: 1 }
}
```
