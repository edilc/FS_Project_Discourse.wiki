```js
{
  entities: {
    users: {
      1: {
        id: 1,
        username: 'user1',
        friends: [2, 5, 4],
        joinedServers: [3, 2],
        ownedServers: [3]
      },
      2: {
        id: 2,
        username: 'user2',
        friends: [1, 3, 4],
        joinedServers: [3, 2],
        ownedServers: [2]
      },
      3: {
        id: 3,
        username: 'user1',
        friends: [2, 4],
        joinedServers: [2],
        ownedServers: []
      },
      4: {
        id: 1,
        username: 'user1',
        friends: [3, 5, 1],
        joinedServers: [3],
        ownedServers: []
      },
      5: {
        id: 5,
        username: 'user1',
        friends: [1, 4],
        joinedServers: [],
        ownedServers: []
      }
    },
    servers: {
      3: {
        members: [1, 3, 2],
        owner: [1],
        channels: {
          1: {
            messages: {
              1: {
                writerId: 1,
                body: 'hello'
              }
            } 
          }
        },
      4: 
        members: [1, 4, 3],
        owner: [4]      
      }
   },
  ui: {
    modal: { logInPage },
    loader: {}
  },
   errors: {
      login: ["Incorrect username/password combination"]
      },
   session: { currentUserId: 1 }
  }
}

```