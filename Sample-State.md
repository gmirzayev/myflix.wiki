```js
{
  entities: {
    users: {
      1: {
        id: 10,
        email: "user1@gmail.com",
        profileIds: [1, 2]
      }
    },
    profiles: {
      1: {
        id: 1,
        name: "Profile1",   
        picture: "Picture1",
        userId: 10,
        selected: true
      },
      2: {
        id: 2,
        name: "Profile2",
        picture: "Picture2",
        userId: 10,
        selected: false
      }
    },
    likes: {
        1: {
           id: 1, 
           profileId: 2,
           contentId: 10
        }
    },
    list: {
        1: {
           id: 1,
           profileId: 2,
           contentId: 10
        }
    },
    content: {
        1: {
           id: 10,
           title: "Content Title",
           description: "Content description",
           parentalRating: "G",
           year: "2022"
        }
    },
    video: {
        1: {
           id: 4,
           title: "Video Title",
           description: "Video description",
           runtime: "30"
        }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"]
  },
  session: {
     currentUserId: 10,
     currentProfileId: 2
  }
}
```