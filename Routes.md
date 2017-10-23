# Routes

## HTML

+ `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
+ `GET /api/users` - returns the user information for the User Search feature
+ `POST /api/users` - sign up for website
+ `PATCH /api/users/id` - update user profile / add tasker information (bonus)

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `tasks`
+ `GET /api/chirps/:id/users` - returns all available users for a certain task
+ `POST /api/tasks` sign up to be a tasker - adds user to available taskers array for task
+ `PATCH /api/tasks` edit what tasks you are available for

### `payment`
+ bonus TODO

---

## Frontend Routes
+ `/login`
+ `/signup`
+ `/home` -  page when not signed in
+ `/dashboard` -  signed in - dashboard
+ `/show` -  account information
+ `/edit` -  account information form
+ `/find` -  a tasker form
+ `/show` -  available taskers

## bonus
+ `/further` - forms to sign up to become tasker
+ `/after` - choosing a tasker-redirect to payment form
