# Sample State

    {
      entities: {
        boards: {
          1: {
            id: 1,
            title: "Team Full Stack Project",
            starred: true
            user_ids: [1, 2],
            list_ids: [1, 2, 4],
          },
          2: {
            id: 2,
            title: "Job Search",
            starred: false
            user_ids: [2],
            list_ids: [3, 5, 6],
          },
        },
        lists: {
          1: {
            id: 1,
            position: 1,
            title: "Development",
            card_ids: [5, 8],
          },
          2: {
            id: 2,
            position: 2,
            title: "Testing",
            card_ids: [3],
          },
          3: {
            id: 3,
            position: 1,
            title: "Applied",
            card_ids: [6, 9],
          },
          4: {
            id: 4,
            position: 3,
            title: "Complete",
            card_ids: [1],
          },
          5: {
            id: 5,
            position: 2,
            title: "Interview",
            card_ids: [4, 7],
          },
          6: {
            id: 6,
            position: 3,
            title: "Offers",
            card_ids: [2],
          },
        },
        cards: {
          1: {
            id: 1,
            position: 1,
            title: "....",
            description: "...",
            due_date: "2019-01-08T01:59:02.432Z",
          },
          2: {
            id: 2,
            position: 1,
            title: "....",
            description: "",
            due_date: "2018-12-14T05:00:00.000Z",
          },
          3: {
            id: 3,
            position: 1,
            title: "....",
            description: "",
            due_date: "",
          },
          4: {
            id: 4,
            position: 1,
            title: "....",
            description: "...",
            due_date: "2018-12-02T17:00:32.000Z",
          },
          5: {
            id: 5,
            position: 1,
            title: "....",
            description: "",
            due_date: "",
          },
          6: {
            id: 6,
            position: 1,
            title: "....",
            description: "...",
            due_date: "",
          },
          7: {
            id: 7,
            position: 2,
            title: "....",
            description: "",
            due_date: "",
          },
          8: {
            id: 8,
            position: 2,
            title: "....",
            description: "...",
            due_date: "2019-02-10T16:25:00.000Z",
          },
          9: {
            id: 9,
            position: 2,
            title: "....",
            description: "",
            due_date: "",
          },
        },
        users: {
          1: {
            id: 1,
            email: "purabshah8@example.com",
            username: "purabshah8",
            name: "Purab Shah",
            initials: "PS"
            bio: "",
            avatar_url: ""
            board_ids: [1],
          },
          2: {
            id: 2,
            email: "aA_student@appacademy.io",
            username: "aA_student",
            name: "App Academy Student",
            initials: "AAS"
            bio: "Student attending App Academy",
            avatar_url: "http://appacademy.io/images/default.jpg"
            board_ids: [1, 2],
          },
        },
      },
      errors: {
        login: [],
        board: [],
        list: ["Title cannot be blank"],
        card: [],
      },
      session: { current_user_id: 2 },
    }