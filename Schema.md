### Postgresql Database Schema

# `users`
| column name       | data type | details                              |
|-------------------|-----------|--------------------------------------|
| `id`              | integer   | not null, primary key                |
| `email`           | string    | not null, indexed, unique            |
| `full_name`            | string    | not null, indexed                    |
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
+ `responder_id` belongs to `users`
+ `parent_story_id` belongs to `stories`
+ `parent_reponse_id` belongs to `responses`

# `claps`
| column name         | data type | details                        |
|---------------------|-----------|--------------------------------|
| `id`                | integer   | not null, primary key          |
| `clapper_id`        | integer   | not null, indexed, foreign key |
| `clapped_item_id`   | integer   | not null, indexed, foreign key |
| `clapped_item_type` | string    | not null, indexed              |
| `created_at`        | datetime  | not null                       |
| `updated_at`        | datetime  | not null                       |

+ index on `clapper_id`
+ index on `clapper_item_id`
+ index on `clapped_item_type`
+ `clapper_id` belongs to `users`
+ `clapped_item_id` belongs to either `stories` or `responses`
+ `clapped_item_type` can be either "response" or "story"

# `bookmarks`
| column name           | data type | details                        |
|-----------------------|-----------|--------------------------------|
| `id`                  | integer   | not null, primary key          |
| `bookmarker_id`       | integer   | not null, indexed, foreign key |
| `bookmarked_story_id` | integer   | not null, indexed, foreign key |
| `created_at`          | datetime  | not null                       |
| `updated_at`          | datetime  | not null                       |

+ index on `bookmarker_id`
+ index on `bookmarked_story_id`
+ `bookmarker_id` belongs to `users`
+ `bookmarked_story_id` belongs to `stories`

# `follows`
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `follower_id` | integer   | not null, indexed, foreign key |
| `followed_id` | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

+ index on `follower_id`
+ index on `followed_id`
+ `follower_id` belongs to `users`
+ `followed_id` belongs to `users`





