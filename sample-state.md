```js
{
  entities: {
    users: {
      11: {
        id: 11,
        username: "john_doe",
        email: "john@example.com",
        profilePicture: null,
        zipcode: "90210",
        stateResidence: "CA",
        worldID: "uniqueWorldID_12345", // null or unique identifier from WorldID system
        worldIDAuthenticated: true // true if signed up or logged in via WorldID
      },
      25: {
        id: 25,
        username: "jane_doe",
        email: "jane@example.com",
        profilePicture: "https://example.com/jane.jpg",
        zipcode: "10001",
        stateResidence: "NY",
        worldID: null,
        worldIDAuthenticated: false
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
    upvotes: {
      1: {
        id: 1,
        userId: 25,
        upvotableId: 1,
        upvotableType: "Remark"
      }
    },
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
    modal: false,
    worldIDAuthenticated: false // transient state property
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