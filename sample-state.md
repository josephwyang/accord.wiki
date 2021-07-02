```javascript
{
  entities: {

    //different information stored whether or not the user is the logged in user
    users: {

      // the currently logged in user
      45: {
        id: 45,
        accordTag: "jo#0045",
        email: "example@email.com",
        phoneNumber: "12345678910",
        imageUrl: example.com/jo_smiling.img",
        status: "online"
      },

      // a user the current user can see through dm
      8: {
        id: 8,
        accordTag: "isaac#0008",
        imageUrl: "example.com/isaac_yawning.img",
        status: "idle"
      },

      // a user the current user can see through mutual servers
      16: {
        id: 16,
        accordTag: "eric#0016",
        imageUrl: "example.com/eric_sneezing.img",
        status: "offline"
      }
    },

    // the friendships that the current user has
    friendships: {
      106: {
        id: 106,
        userId: 45, // the user who initiated the request
        friendId: 8 // the user who accepted the request
      }
    },

    // the servers the current user is in
    servers: {
      11: {
        id: 11,
        owner_id: 45,
        name: "best server",
        imageUrl: "example.com/group_photo.img",
        public: true,
        genre: "entertainment"
      },

      // the mutual server with eric#0016
      29: {
        id: 29,
        owner_id: 16,
        name: "aA 04-19-21",
        imageUrl: "example.com/aA_logo.img",
        public: false
      }
    },

    // the channels for the servers the current user is in
    channels: {

      // the channels for the "best server" server
      39: {
        id: 39,
        serverId: 11,
        name: "general" // default channel name for all servers
      },
      40: {
        id: 40,
        serverId: 11,
        name: "memes"
      },

      // the channels for the "aA 04-19-21" server
      105: {
        id: 105,
        serverId: 29,
        name: "general"
      }
    },

    // the server memberships for the current users and the mutual members
    memberships: {

      // the memberships of the current user
      94: {
        id: 94,
        userId: 45,
        serverId: 11
      },
      201: {
        id: 201,
        userId: 45,
        serverId: 29
      },

      // the memberships for "aA 04-19-21"
      259: {
        id: 259,
        userId: 16,
        serverId: 29
      }
    },

    // the dms between the current user and other visible users
    dms: {
      110: {
        id: 110,
        userId: 45, // the user who sent the first direct message
        friendId: 8 // the user who received the first direct message
      },
      149: {
        id: 149,
        userId: 45, // the user who sent the first direct message
        friendId: 16 // the user who received the first direct message
      }
    },

    // the messages sent in dms or servers the current user is part of
    messages: {

      // conversation in a dm between current user and isaac#0008
      433: {
        id: 433,
        senderId: 45,
        repliedMessageId: null,
        chatId: 110,
        chatType: "DM",
        body: "hey i know you!",
        edited: false,
        createdAt: "2021-05-26T23:45:14.5543"
      },
      488: {
        id: 488,
        senderId: 8,
        repliedMessageId: null,
        chatId: 110,
        chatType: "DM",
        body: "woah, i know you too!",
        edited: false,
        createdAt: "2021-05-27T08:43:55.0328"
      },

      // conversation in the "aA 04-19-21" server general chat
      737: {
        id: 737,
        senderId: 16,
        repliedMessageId: null,
        chatId: 105,
        chatType: "Channel",
        body: "welcome to the launch of aA 04-19-21!",
        edited: false,
        createdAt: "2021-06-01T11:32:54.9105"
      },
      782: {
        id: 782,
        senderId: 45,
        repliedMessageId: 737, // replied to message with id: 737
        chatId: 105,
        chatType: "Channel",
        body: "thank you for the invite to the server!",
        edited: true, // the sender edited this message
        createdAt: "2021-06-01T12:22:55.0043"
      },
    },

    //the reactions for any messages visible to the current user
    reactions: {
      175: {
        id: 175,
        reactorId: 8,
        messageId: 737,
        emojiUrl: "website.com/heart_eyes.img"
      },
      336: {
        id: 336,
        reactorId: 45,
        messageId: 433,
        emojiUrl: "website.com/yellow_heart.img"
      }
    }
  },

  // holds information about the user interface
  ui: {
    loading: false,
    modal: "userInfo" // false if no modal is open
  },

  // holds information about the current session
  session: {
    currentUserId: 45
  },

  // holds information about any error messages
  errors: {
    login: ["invalid email or password"],
    messageSubmit: ["a message must have be under 2000 characters"]
  }
}
```