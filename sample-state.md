#Sample State

```json
entities: {
    questions: {
      1: {
        id: 1,
        question_author_id: 11,
        body: "Why do we breathe?",
        answer_id: 26,
        upvotes: 12,
        current_user_upvote: false,
      },
      2: {
        id: 2,
        question_author_id: 69,
        body: "Where does the sun rise?",
        answer_id: 13,
        upvotes: 1,
        current_user_upvote: true,
      }
    },
    users: {
      11: {
        id: 11,
        username: "michaelJordan23",
        img_url: "http://maxpixel.freegreatpicture.com/static/photo/1x/Wildlife-Tropical-Pet-Colorful-Macaw-Parrot-Bird-410144.jpg"
      },
      69: {
        id: 69,
        username: "scottyPeppen11",
        img_url: "https://cdn.pixabay.com/photo/2013/11/03/14/56/bird-204842_960_720.jpg"
      },
      72: {
        id: 72,
        username: "ronaldo9",
        img_url: "https://cdn.pixabay.com/photo/2013/11/03/14/56/bird-204842_960_720.jpg"
      },
      168: {
        username: "blue_parakeet",
        img_url: "https://cdn.pixabay.com/photo/2013/11/03/14/56/bird-204842_960_720.jpg"
      }
    }
    answer: {
      26: {
        body: "Because, we have to",
        author_id: 168
        comments: [1,2]
      },
      13: {
        body: "East",
        author_id: 72
        comments: [5]
      },
    },
    comments: {
      1 :{
        author_id: 168,
        question_id:1
        body: "Ohh man!"
      },
      2 :{
        author_id: 69,
        question_id:1
        body: "Noo man!"
      },
      5 :{
        author_id: 11,
        question_id:2
        body: "Noo man!"
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    questionForm: ["Question body cannot be blank"],
  },
  session: {
    id: 1998,
    username: "thefirsthi",
    img_url: "https://www.aheadofthyme.com/wp-content/uploads/2017/09/almond-cranberry-chocolate-granola-bars-7.jpg"
  }
}
```
