# Database Schema
## `users`
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
| `display_name`    | string    | not null, indexed         |
| `img_url`         |           | Active Storage            |

* index on `email, unique: true`
* index on `session_token, unique: true`
* index on `display_name`