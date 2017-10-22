## Functional Component Hierarchy
+ `Root`
  + `App`
    + `NavBar`
    + `Feed`
    + `SideBar`

## NavBar
  + `NavBar`
    + Components:
      + `LinksContainer`
      + State: `session`
      + `SearchBarContainer`
      + State: `session`
      + `QuestionModalContainer`
      + State: `session`

**Note:** All other components are rendered inside of `MainPage`

## Feed
+ `QuestionIndexContainer` + `QuestionIndex`
  + Route: `/#/dashboard`
  + State: `questions`, `users`
  + Components:
      + `QuestionIndexItem`
        + State: `questions[:id]`, `users[:id]`, `ui`

+ `ProfileIndexContainer` + `QuestionIndex`
  + Route: `/#/users/:userId`
  + State: `questions`, `users`
  + Components:
    + `QuestionIndexItem`
      + State: `questions[:id]`, `users[:id]`, `ui`

+ `QuestionShowContainer` + `QuestionShow`
  + Route: `/#/questions/:questionId`
  + State: `questions[:id]`, `users[:id]`, `ui`

+ `QuestionFormContainer` + `QuestionForm`
  + Route: `/#/questions/new`
  + State:`errors.questionForm`

## SideBar
+ `SideBarContainer`

## Session
+ `SessionFormContainer` + `SessionForm`
  + Route: `/#/login` and `/#/signup`
  + State: `errors.login`
