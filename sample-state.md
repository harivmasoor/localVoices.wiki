```js
{
  entities: {
    users: {
      11: {
        id: 11,
        username: "john_doe",
        email: "john@example.com",
        zipcode: "90210",
        stateResidence: "CA"
      },
      25: {
        id: 25,
        username: "jane_doe",
        email: "jane@example.com",
        zipcode: "10001",
        stateResidence: "NY"
      }
    },
    remarks: {
      1: {
        id: 1,
        body: "This bill is essential for our state's growth.",
        authorId: 11
      },
      2: {
        id: 2,
        body: "I disagree with the above statement because...",
        authorId: 25
      }
    },
    comments: {
      1: {
        id: 1,
        body: "Thanks for sharing your opinion!",
        authorId: 25,
        remarkId: 1
      }
    },
    likes: {
      1: {
        id: 1,
        userId: 25,
        likeableId: 1,
        likeableType: "Remark"
      }
      // ... additional likes ...
    },
    reactions: {
      1: {
        id: 1,
        userId: 25,
        reactionType: "love",
        reactableId: 1,
        reactableType: "Remark"
      }
      // ... additional reactions ...
    },
    connections: {
      1: {
        id: 1,
        requesterId: 11,
        requestedId: 25,
        status: "connected"
      }
      // ... additional connections ...
    },

    // BONUS FEATURES
    bills: {
      1: {
        id: 1,
        title: "Environmental Protection Act",
        summary: "This bill aims to protect the environment by...",
        recentActions: "Passed by the Senate on 01/01/2023.",
        state: "CA"
      }
    },
    sharedBills: {
      1: {
        id: 1,
        userId: 11,
        billId: 1,
        commentary: "This is a crucial bill for our environment!"
      }
    },
    officials: {
      1: {
        id: 1,
        name: "Mayor John Smith",
        bio: "John Smith has been serving as the mayor since...",
        contactInfo: "Email: mayor@example.com, Phone: (123) 456-7890",
        state: "CA"
      }
    },
    polls: {
      1: {
        id: 1,
        billId: 1,
        yesVotes: 120,
        noVotes: 45
      }
    },
    pollVotes: {
      1: {
        id: 1,
        userId: 11,
        pollId: 1,
        voteChoice: "Yes"
      }
    }
  },

  ui: {
    loading: false,
    modal: false
  },

  errors: {
    login: ["Incorrect username/password combination"],
    remarkForm: ["Remark body cannot be blank"]
  },

  session: {
    currentUserId: 25
  }
}

```