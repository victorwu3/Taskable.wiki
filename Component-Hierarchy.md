# React Component Hierarchy

## Functional Component Hierarchy
+ `Root`
  + `App`
    + `NavBar`
    + `MainPage`
    + `Footer`

## NavBar
+ `NavBar`
  + Logo
  + Components:
    + `SessionButtonsContainer` + `SessionButtons`
      + State: `session`

## UsersforTasks
+ `TaskerIndexContainer` + `TaskerIndex`
  + Route: `/#/dashboard`
  + State: `taskers`, `user`
  + Components:
      + `TaskerIndexItem`
        + State: `tasker[:id]`

+ `ProfileItemContainer` + `ProfileItem`
  + Route: `/#/users/:userId`
  + State: `users`
  + Components:
    + `ProfileItem`
      + State: `users[:id]`, `ui`

+ `TaskShowContainer` + `TaskShow`
  + Route: `/#/tasks/:id`
  + State: `tasks[:id]`, `usersfortasks[:id]`, `ui`

+ `TaskFormContainer` + `TaskForm`
  + Route: `/#/tasks/:id/users`
  + State:`errors.taskForm`

## Session
+ `SessionFormContainer` + `SessionForm`
  + Route: `/#/login` and `/#/signup`
  + State: `errors.login`
