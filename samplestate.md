# Sample State
```javascript
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "sherry",
        email: "sherry@adelphia.com",
        password_digest: notapassword,
        session_token: 123456789
      },
      2: {
        id: 2,
        username: "mochi",
        email: "mochi@gmail.com",
        password_digest: notapassword,
        session_token: 123456789
      },
      3: {
        id: 3,
        username: "pudding",
        email: "pudding@gmail.com",
        password_digest: notapassword,
        session_token: 123456789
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
        owner_id: 1
      },
      12: {
        id: 12,
        name: "Sam Wo Restaurant",
        address: "713 Clay St San Francisco, CA 94108",
        phone: "(415) 989-8898",
        url: "websitesamworestaurant.com",
        price: 9,
        owner_id: 2
      }
      14: {
        id: 14,
        name: "Beanstalk Cafe",
        address: "724 Bush St San Francisco, CA 94108",
        phone: "(415) 576-1966",
        url: "",
        price: 8,
        owner_id: 3
      }
    },
    reviews: {
      2: {
        id: 2,
        rating: 4,
        description: "I would eat here again, totally recommend it!",
        author_id: 1,
        business_id: 1

      },
      10: {
        id: 10,
        rating: 5,
        description: "Best pizza in town.",
        author_id: 3,
        business_id: 12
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