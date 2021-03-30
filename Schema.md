# Postgres Database Schema

### `users`
| **column name**   | **data type** | **details**               |
|-------------------|---------------|---------------------------|
| `id`              | integer       | not null, primary key     |
| `first_name`      | string        | not null                  |
| `last_name`       | string        | not null                  |
| `username`        | string        | not null, indexed, unique |
| `email`           | string        | not null, indexed, unique |
| `password_digest` | string        | not null                  |
| `session_token`   | string        | not null, indexed, unique |
| `created_at`      | datetime      | not null                  |
| `updated_at`      | datetime      | not null                  |
* index on `username`, `unique: true`
* index on `email`, `unique: true`
* index on `session_token`, `unique: true`

### `reviews`
| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | not null, primary key          |
| `user_id`       | string        | not null, indexed, foreign_key |
| `business_id`   | string        | not null, indexed, foreign_key |
| `body`          | text          | not null                       |
| `rating`        | integer       | not null                       |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |
* `user_id` references 'users'
* `business_id` references 'businesses'
* index on `user_id`, `unique: true`
* index on `business_id`, `unique: true`

