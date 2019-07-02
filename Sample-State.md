```javascript
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "ayang719",
        name: "Alex Yang",
        email: "alexy@gmail.com"
      },

      2: {
        id: 2,
        username: "MelonBall",
        name: "Paul Cho",
        email: "pcho@gmail.com"
      },

      3: {
      id: 2,
      username: "bestyelper",
      name: "John Smith",
      email: "johnsmith123412@yahoo.com"
      },
    },
    businesses: {
      1: {
        id: 1,
        name: "McDonald's",
        tagIds: []
      },

      2: {
        id: 2,
        name: "YoYo's",
        tagIds: [1]
      },

      3: {
        id: 3,
        name: "Safeway",
        tagIds: []
      }
    },
    reviews: {
      1: {
        id: 1,
        authorId: 1,
        businessId: 1,
        body: "Great Chicken Nuggets!!",
        rating: "4"
      },

      2: {
        id: 2,,
        authorId: 2,
        businessId: 2,
        body: "Great food for its price! Would recommend the curry special",
        rating: "5"
      }
    },
    pictures: {
      1: {
        id: 1,
        businessId: 1,
        posterId: 1,
        caption: "meh burger good fries"
      }
    }
    tags: {
        1: {
            id: 1,
            label: "Japanese",
            businessId: "2"
        }
    }
  }
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username or password"],
    reviewForm: ["Rating cannot be blank"],
  }
  session: { currentUserID: 2 }