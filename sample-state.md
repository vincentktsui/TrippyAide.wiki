```js
{
  entities: {
    attractions: {
      74: {
        id: 74,
        name: "La Jolla Shores Park",
        address: "8300 Camino del Oro, La Jolla, San Diego, CA 92037",
        location: (32.859220 -117.253490),
        about: "Mile-long beach features gentle waves during the summer months, making this spot a prime spot 
               for novice scuba divers."
      }
    },
    users: {
      4: {
        id: 4,
        email: "iwanttotravel@gmail.com",
        display_name: "Across the Globe",
        business: false
      },
      23: {
        id: 23,
        email: "info@hikebikekayak.com",
        display_name: "Hike Bike Kayak",
        business: true
      }
    },
    hotels: {
      523: {
        id: 523,
        name: "Scripps Inn",
        address: "555 Coast Blvd S, La Jolla, San Diego, CA 92037-4641",
        location: (32.842180 -117.280460),
        about: "Nestled along the shores of Southern California's pristine beaches, Scripps Inn is a charming 14 
                room inn that offers up one of La Jolla's best kept secrets. A favorite hideaway for both 
                relaxation and romance, we provide stunning ocean views, gentle sea breezes and the relaxing 
                sounds of the rolling surf."
      }
    },
    categories: {
      5: {
        id: 5,
        name: "beaches"
      },
      10: {
        id: 10,
        name: "nature & parks"
      }
    },
    attractionCategories: {
      6: {
        id: 6,
        attraction_id: 74,
        category_id: 5
      }, 
      9: {
        id: 9,
        attraction_id: 74,
        category_id: 10
      }
    },
    attractionReviews: {
      63: {
        id: 63,
        title: "Beautiful",
        body: "This is a wonderful park, and a great place to spend time and enjoy the beauty of La Jolla. Great 
               place!",
        rating: 5,
        author_id: 674,
        attraction_id: 74
      }
    },

    hotelReviews: {
      100: {
        id: 100,
        title: "Perfect location",
        rating: 5,
        visit_date: January 2019,
        author_id: 96,
        hotel_id: 523
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    session: ["Incorrect username/password combination"],
    attractions: ["Must have an address"],
    hotels: ["Must have an address"],
    hotelReviews: ["Must have a rating"],
    attractionReviews: ["Must have a rating"]
  },
  session: { currentUserId: 4 }
}
```