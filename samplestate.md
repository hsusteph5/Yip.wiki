# Sample State
```javascript
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "sherry"
      },
      2: {
        id: 2,
        username: "mochi",
      },
      3: {
        id: 3,
        username: "pudding",
      }
    },
    businesses: {
      1: {
        id: 5,
        name: "Golden Boy Pizza",
        address: "542 Green St San Francisco, CA 94133",
        phone: "(415) 982-9738",
        url: "goldenboypizza.com",
        price: 4,
        ownerId: 1
      },
      12: {
        id: 12,
        name: "Sam Wo Restaurant",
        address: "713 Clay St San Francisco, CA 94108",
        phone: "(415) 989-8898",
        url: "websitesamworestaurant.com",
        price: 9,
        ownerId: 2
      }
      14: {
        id: 14,
        name: "Beanstalk Cafe",
        address: "724 Bush St San Francisco, CA 94108",
        phone: "(415) 576-1966",
        url: "",
        price: 8,
        ownerId: 3
      }
    },
    reviews: {
      2: {
        id: 2,
        rating: 4,
        description: "I would eat here again, totally recommend it!",
        authorId: 1,
        businessId: 1

      },
      10: {
        id: 10,
        rating: 5,
        description: "Best pizza in town.",
        authorId: 3,
        businessId: 12
      }
    },
    tags: {
      18: {
        id: 18,
        title: 'Restaurant'
      },
      20: {
        id: 18,
        title: 'Cafe'
      }
    },
    tagging: {
      1: {
        tag_id: 18,
        business_id: 1
      },
      3: {
        tag_id: 20,
        business_id: 14
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username OR password combination"],
    userForm: ["Username OR password cannot be blank"],
    reviewForm: ["rating must be picked"]
  },
  session: { currentUserId: 1 }
}






```