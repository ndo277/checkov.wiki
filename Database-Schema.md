## `users`

| column name     | data type  | details                   |
|-----------------|------------|---------------------------|
| `id`              | integer    | not null, primary key, indexed     |
| `username`        | string     | not null, unique, indexed |
| `session_token`           | string     | not null, unique, indexed |
| `password_digest` | string     | not null                  |
| `created_at`      | datetime   | not null                  |
| `updated_at`      | datetime   | not null                  |

## `tasks`

| column name | data type  | details                        |
|-------------|------------|--------------------------------|
| `id`          | integer    | not null, indexed, primary key |
| `user_id`     | integer    | not null, indexed, foreign key |
| `body`     | text       | not null                                |
| `checked`  | boolean   | default: false                       |
| `created_at`  | datetime   | not null                       |
| `updated_at`  | datetime   | not null                       |

* `user_id` references `users`

## `steps`

| column name | data type  | details                        |
|-------------|------------|--------------------------------|
| `id`          | integer    | not null, indexed, primary key |
| `user_id`     | integer    | not null, indexed, foreign key |
| `task_id`     | integer    | not null, indexed, foreign key |
| `body`     | text       | not null                                |
| `checked`  | boolean   | default: false                       |
| `created_at`  | datetime   | not null                       |
| `updated_at`  | datetime   | not null                       |

* `user_id` references `users`
* `task_id` references `tasks`
