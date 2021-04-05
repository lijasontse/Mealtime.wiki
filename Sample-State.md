``` javascript
{
    entities: {
        users: {
            1: {
              id: 1,
              firstName: 'Jason',
              lastName: 'Li',
              email: 'li.jasontse@gmail.com',
            },
            2: {
              id: 2,
              firstName: 'Teddy',
              lastName: 'Pornprinya',
              email: 'tporn@gmail.com',
            },
            3: { 
              id: 3,
              firstName: 'Mart',
              lastName: 'Deng',
              email: 'martmartmart@gmail.com',
            },
        },
      
        reviews: {
            1: {
              id: 1,
              userId: 2,
              businessId: 1,
              body: 'Best Chinese Restaurant in Oakland Chinatown, must try their dumplings!',
              rating: 5,
            },
            2: {
              id: 2,
              userId: 3,
              businessId: 2,
              body: 'Fancy Thai food, would come the next time I visit Miami',
              rating: 4,
            },
        },
        
        businesses: {
            1: {
              id: 1,
              ownerId: 1,
              reviewIds: [1] - not foreign key,
              name: "ShanDong Restaurant",
              category: "Chinese",
              address: "328 10th St Ste 101",
              city: "Oakland",
              state: "CA",
              zipCode: 94607,
              phoneNumber: 510-839-2299,
              url: "shandongoakland.com",
            },

            2: {
              id: 2,
              ownerId: 2,
              reviewId: [2]
              name: "Ricky Thai Bistro",
              category: "Thai",
              address: "1617 NE 123rd Street",
              city: "North Miami",  
              state: "FL",
              zipCode: 33181,
              phoneNumber: 305-891-9292,
              url: "",
            }
        }
    },

    ui: {
      onShowPage: false,
      loading: true/false,
    },

    session: {
      currentUser: 1,
    },

    errors: {
      sessionErrors: ['Invalid credentials'],
      signUp: ["Must have email and password"],
    }
}
```