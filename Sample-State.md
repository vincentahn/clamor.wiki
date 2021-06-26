# Sample State

```
{
  entities: {
    directMessageChannels: {
      1: {
        id: 1,
        name: "Secret Chat",
        user_ids: [2, 42]
      }
    },
    directMessages: {
      1: {
        id: 1,
        body: "I think discord is better...",
        channel_id: 1,
        author_id: 42
      }
    },
    servers: {
      1: {
        id: 1,
        name: "OG",
        founder_id: 2,
        server_pic: {hex varbinary image data}
      },
      17: {
        id: 17,
        name: "Galaxy Brain",
        founder_id: 42,
        server_pic: {hext varbinary image data}
      }
    },
    textChannels: {
      1: {
        id: 1,
        name: "general",
        server_id: 1
      },
      2: {
        id: 2,
        name: "memes",
        server_id: 1
      },
      3: {
        id: 3,
        name: "announcements",
        server_id: 1
      },
      51: {
        id: 51,
        name: "general",
        server_id: 17
      },
      52: {
        id: 52,
        name: "announcements",
        server_id: 17
      }
    },
    textChannelMessage: {
      1: {
        id: 1,
        body: "Getting copyright striked...",
        channel_id: 3,
        author_id: 2
      },
      2: {
        id: 2,
        body: "That really sucks bro...",
        channel_id: 3,
        author_id: 42
      }
    }
    users: {
      1: {
        id: 1,
        username: "demo",
        profile_pic: {default randomly picked hex varbinary image data}
      },
      2: {
        id: 2,
        username: "founder",
        profile_pic: {hex varbinary image data}
      },
      42: {
        id: 1,
        username: "answer",
        profile_pic: {hex varbinary image data}
      }      
    }
  },
  errors: {
    userErrors: ["Incorrect login"],
    serverErrors: ["Server cannot be found. Returning to main page"],
    textChannelErrors: ["Message could not be sent"],
    directMessageChannelErrors: ["Message could not be sent"],
    voiceOverChannelErrors: ["Could not join voice channel"],
  },
  session: {
    currentUserId: 42
  }
}
```

# Bonus
```
{
  entities: {
    ...,
    voiceOverChannels: {
      1: {
        id: 1,
        name: "gaming",
        server_id: 1,
        user_ids: [1, 42]
      }      
    }
  },
  ...
}
```