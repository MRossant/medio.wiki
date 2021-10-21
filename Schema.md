### Postgresql Database Schema

# `users`
| column name       | data type | details                              |
|-------------------|-----------|--------------------------------------|
| `id`              | integer   | not null, primary key                |
| `email`           | string    | not null, indexed, unique            |
| `name`            | string    | not null, indexed                    |
| `handle`          | string    | not null, indexed, unique, limit: 15 |
| `bio`             | text      |                                      |
| `password_digest` | string    | not null                             |
| `session_token`   | string    | not null, indexed, unique            |
| `created_at`      | datetime  | not null                             |
| `updated_at`      | datetime  | not null                             |

+ index on `email, unique: true`
+ index on `name`
+ index on `handle, unique: true`
+ index on `session_token, unique: true`

