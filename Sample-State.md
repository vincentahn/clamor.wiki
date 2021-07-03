# Sample State

```
{
  entities: {
    messages: {
      1: {
        id: 1,
        body: "Getting copyright striked...",
        author_id: 2,
        created_at: 2020-01-02 13:36:22.459149334 +0000, 
        updated_at: 2020-01-02 13:36:22.459149334 +0000
      },
      2: {
        id: 2,
        body: "That really sucks bro...",
        author_id: 42,
        created_at: 2020-01-02 15:53:22.459149334 +0000, 
        updated_at: 2020-01-02 15:53:22.459149334 +0000
      },
      3: {
        id: 3,
        body: "I think discord is better...",
        author_id: 42,
        created_at: 2020-02-28 13:36:22.459149334 +0000, 
        updated_at: 2020-02-28 13:36:22.459149334 +0000
      }
    },
    privateChannels: {
      1: {
        id: 1,
        name: "Secret Chat",
        profile_url: {some link},
        message_ids: [1],
        user_ids: [2, 42]
      }
    },
    servers: {
      1: {
        id: 1,
        name: "OG",
        profile_url: {some link},
        channel_ids: [1, 2, 3],
        user_ids: [2, 42]
      },
      17: {
        id: 17,
        name: "Galaxy Brain",
        profile_url: {some link},
        channel_ids: [51, 52],
        user_ids: [2, 42]
      }
    },
    textChannels: {
      1: {
        id: 1,
        name: "general",
        message_ids: []
      },
      2: {
        id: 2,
        name: "memes",
        message_ids: []
      },
      3: {
        id: 3,
        name: "announcements",
        message_ids: [1, 2]
      },
      51: {
        id: 51,
        name: "general",
        message_ids: []
      },
      52: {
        id: 52,
        name: "announcements",
        message_ids: []
      }
    },
    users: {
      1: {
        id: 1,
        username: "demo",
        email: {some email},
        birthday: {some birthday in date format},
        profile_url: {some link}
      },
      2: {
        id: 2,
        username: "founder",
        email: {some email},
        birthday: {some birthday in date format},
        profile_url: {some link}
      },
      42: {
        id: 42,
        username: "answer",
        email: {some email},
        birthday: {some birthday in date format},
        profile_url: {some link}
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
    servers: {
      1: {
        id: 1,
        name: "OG",
        profile_url: {some link},
        channel_ids: [1, 2, 3],
        voice_channel_ids: [1]
      },
      ...,
    },
    ...,
    voiceOverChannels: {
      1: {
        id: 1,
        name: "gaming",
        user_ids: [1, 42]
      }      
    }
  },
  ...
}
```