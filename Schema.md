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

# `stories`
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `title`      | string    | not null                       |
| `body`       | text      | not null                       |
| `author_id`  | integer   | not null, indexed, foreign key |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

+ index on `author_id`
+ `author_id` belongs to `users`

# `responses`
| column name          | data type | details                        |
|----------------------|-----------|--------------------------------|
| `id`                 | integer   | not null, primary key          |
| `body`               | text      | not null                       |
| `responder_id`       | integer   | not null, indexed, foreign key |
| `parent_story_id`    | integer   | not null, indexed, foreign key |
| `parent_response_id` | integer   | indexed, foreign key           |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ index on `responder_id`
+ index on `parent_story_id`
+ index on `parent_response_id`
+ `author_id` belongs to `users`
+ `parent_story_id` belongs to `stories`



