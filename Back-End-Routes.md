## HTML
  *  `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
  * `POST /api/users` - sign up

### `session`
  * `POST /api/session` - login
  * `DELETE /api/session` - logout

### `tasks`
  * `GET /api/users/:id/tasks` - fetch user's tasks
  * `GET /api/tasks/:id` - fetch task
  * `POST /api/users/:id/tasks` - create task
  * `PATCH /api/tasks/:id` - update task
  * `DELETE /api/tasks/:id` - destroy task

### `steps`
  * `GET /api/tasks/:id/steps` - fetch steps for a task
  * `GET /api/steps/:id` - fetch step
  * `POST /api/tasks/:id/steps` - create step for a task
  * `PATCH /api/steps/:id` - update step
  * `DELETE /api/steps/:id` - destroy step
