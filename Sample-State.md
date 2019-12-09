```
{
  entities: {
    channels: {
      1: {
        id: 1,
        title: "#javascript",
        authorId: 1
      },
      2: {
        id: 2,
        title: "#html",
        authorId: 3
      },
      3: {
        id: 3,
        title: "#css",
        authorId: 2
      }
    },
    users: {
      1: {
        id: 1,
        email: "frontend",
        authoredMessageIds: [3,4],        
      },
      2: {
        id: 2,
        email: "backend",
        authoredMessageIds: [1, 2],
      }
    },
    messages: {
      1: {
        body: "What does HTML stand for?",
        authorId: 2,
        channelId: 2
      },
      2: {
        body: "How are you?",
        authorId: 1,
        channelId: 1
      },
      3: {
        body: "It stands for Hyper Text Markup Language",
        authorId: 1,
        channelId: 3
      },
      4: {
        body: "Great!",
        authorId: 2,
        channelId: 3
      },
    }
  },
  ui: {
    loading: true/false,
    modals: true
  },
  errors: {
    login: ["Invalid username/password"],
    messageForm: ["Message body cannot be blank"],
  }
}
```