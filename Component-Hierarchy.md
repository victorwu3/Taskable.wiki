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

## TutorsforHire
+ `TutorIndexContainer` + `TutorIndex`
  + Route: `/#/dashboard`
  + State: `tutors`, `user`
  + Components:
      + `TutorIndexItem`
        + State: `tutor[:id]`

+ `ProfileItemContainer` + `ProfileItem`
  + Route: `/#/users/:userId`
  + State: `users`
  + Components:
    + `ProfileItem`
      + State: `users[:id]`, `ui`

+ `TutorShowContainer` + `TutorShow`
  + Route: `/#/tutorsforhire/:id`
  + State: `tutors[:id]`, `tutorsforhire[:id]`, `ui`

+ `TutorFormContainer` + `TutorForm`
  + Route: `/#/tutors/:id/users`
  + State:`errors.tutorForm`

## Session
+ `SessionFormContainer` + `SessionForm`
  + Route: `/#/login` and `/#/signup`
  + State: `errors.login`
