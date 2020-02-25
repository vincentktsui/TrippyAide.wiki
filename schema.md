# Database Schema
## `users`
| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
| `display_name`    | string    | not null, indexed         |
| `business`        | boolean   | not null                  |
| `img_url`         |           | Active Storage            |
* index on `email, unique: true`
* index on `session_token, unique: true`
* index on `display_name`

## `categories`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| `id`        | integer   | not null, primary key |
| `category`  | string    | not null              |

## `attractions`
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `name`       | string    | not null                       |
| `address`    | string    | not null                       |
| `location`   | geography | PostGIS, not null, indexed     |
| `overview`   | text      |                                |
| `highlights` | text      |                                |
| `owner_id`   | integer   | not null, indexed, foreign key |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |
* `owner_id` references `users`
* index on `owner_id, unique: true`
* index on `location`

## `reviews`
| column name       | data type | details                                              |
|-------------------|-----------|------------------------------------------------------|
| `id`              | integer   | not null, primary key                                |
| `title`           | string    | not null                                             |
| `body`            | text      | not null                                             |
| `rating`          | integer   | not null                                             |
| `visit_date`      | datetime  |                                                      |
| `author_id`       | integer   | not null, indexed, foreign key                       |
| `reviewable_id`   | integer   | not null, indexed, foreign key, polymorphic          |
| `reviewable_type` | string    | not null, indexed, foreign key, polymorphic          |
| `created_at`      | datetime  | not null                                             |
| `updated_at`      | datetime  | not null                                             |
* `author_id` references `users`
* reviewable references `attractions, hotels`
* index on `author_id`

## `attraction_categories`
| column name     | data type | details                        |
|-----------------|-----------|--------------------------------|
| `id`            | integer   | not null, primary key          |
| `attraction_id` | integer   | not null, indexed, foreign key |
| `category_id`   | integer   | not null, foreign key          |
* `attraction_id` references `attractions`
* `category_id` references `categories`

## `pictures`
| column name      | data type | details                                     |
|------------------|-----------|---------------------------------------------|
| `id`             | integer   | not null, primary key                       |
| `img_url`        |           | Active Storage                              |
| `imageable_id`   | integer   | not null, indexed, foreign key, polymorphic |
| `imageable_type` | string    | not null, indexed, foreign key, polymorphic |
* imageable references `attractions, reviews`

## `hotels`