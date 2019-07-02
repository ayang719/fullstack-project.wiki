```javascript
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "ayang719",
        first_name: "Alex",
        last_name: "Yang",
        email: "alexy@gmail.com"
      },

      2: {
        id: 2,
        username: "MelonBall",
        first_name: "Paul",
        last_name: "Cho",
        email: "pcho@gmail.com"
      },

      3: {
      id: 2,
      username: "bestyelper",
      first_name: "John",
      last_name: "Smith",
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
        author_id: 1,
        business_id: 1,
        body: "Great Chicken Nuggets!!",
        rating: "4"
      },

      2: {
        id: 2,,
        author_id: 2,
        business_id: 2,
        body: "Great food for its price! Would recommend the curry special",
        rating: "5"
      }
    },
    pictures: {
      1: {
        id: 1,
        business_id: 1,
        poster_id: 1,
        caption: "meh burger good fries"
      }
    }
    tags: {
        1: {
            id: 1,
            label: "Japanese",
            business_id: "2"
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