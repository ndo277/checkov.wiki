``` javascript

{
  entities: {
    users: {
      1: {
        id: 1,
        username: "nhdo"
      }
    },
    tasks: {
      1: {
        id: 1,
        userId: 1,
        body: "Cook dinner."
      },
      2: {
        id: 2,
        userId: 1,
        caption: "Take out trash."
      }
    },
    steps: {
      1: {
        id: 1,
        taskId: 1,
        body: "Buy chicken."
      },
      2: {
        id: 2,
        taskId: 1,
        body: "Season chicken."
      }
    }
  },
  errors: {
    sessionErrors: ["Incorrect username/password combination."],
    taskErrors: ["Task cannot be blank."]
  },
  session: {
    currentUserId: 1
  }
};
```