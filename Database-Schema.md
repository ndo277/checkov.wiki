## `users`

| column name     | data type  | details                   |
|-----------------|------------|---------------------------|
| `id`              | integer    | not null, primary key, indexed     |
| `username`        | string     | not null, unique, indexed |
| `session_token`           | string     | not null, unique, indexed |
| `password_digest` | string     | not null                  |
| `created_at`      | datetime   | not null                  |
| `updated_at`      | datetime   | not null                  |

## `goals`

| column name | data type  | details                        |
|-------------|------------|--------------------------------|
| `id`          | integer    | not null, indexed, primary key |
| `user_id`     | integer    | not null, indexed, foreign key |
| `body`     | text       | not null                                |
| `checked`  | boolean   | default: false                       |
| `created_at`  | datetime   | not null                       |
| `updated_at`  | datetime   | not null                       |

* `user_id` references `users`

## `tasks`

| column name | data type  | details                        |
|-------------|------------|--------------------------------|
| `id`          | integer    | not null, indexed, primary key |
| `user_id`     | integer    | not null, indexed, foreign key |
| `goal_id`     | integer    | not null, indexed, foreign key |
| `body`     | text       | not null                                |
| `checked`  | boolean   | default: false                       |
| `created_at`  | datetime   | not null                       |
| `updated_at`  | datetime   | not null                       |

* `user_id` references `users`
* `goal_id` references `goals`
