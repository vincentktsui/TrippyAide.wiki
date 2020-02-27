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

## `attraction_reviews`
| column name       | data type | details                        |
|-------------------|-----------|--------------------------------|
| `id`              | integer   | not null, primary key          |
| `title`           | string    | not null                       |
| `body`            | text      | not null                       |
| `rating`          | integer   | not null                       |
| `visit_date`      | datetime  |                                |
| `author_id`       | integer   | not null, indexed, foreign key |
| `attraction_id`   | integer   | not null, indexed, foreign key |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |
* `author_id` references `users`
* `attraction_id` references `attractions`
* index on `author_id`
* index on `attraction_id`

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
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `name`       | string    | not null                       |
| `address`    | string    | not null                       |
| `location`   | geography | PostGIS, not null, indexed     |
| `hotel_info` | text      |                                |
| `owner_id`   | integer   | not null, indexed, foreign key |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |
* `owner_id` references `users`
* index on `owner_id, unique: true`
* index on `location`
* possibly additional columns and tables based on amount of hotel info to include

## `hotel_reviews`
| column name          | data type | details                        |
|----------------------|-----------|--------------------------------|
| `id`                 | integer   | not null, primary key          |
| `title`              | string    | not null                       |
| `body`               | text      | not null                       |
| `rating      `       | integer   | not null                       |
| `rating_value`       | integer   |                                |
| `rating_location`    | integer   |                                |
| `rating_service`     | integer   |                                |
| `rating_rooms`       | integer   |                                |
| `rating_cleanliness` | integer   |                                |
| `rating_sleep`       | integer   |                                |
| `visit_date`         | datetime  |                                |
| `author_id`          | integer   | not null, indexed, foreign key |
| `hotel_id`           | integer   | not null, indexed, foreign key |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |
* `author_id` references `users`
* `hotel_id` references `hotels`
* index on `author_id`
* index on `hotel_id`