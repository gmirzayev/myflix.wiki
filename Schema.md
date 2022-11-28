## Postgres Database Schema

## `users`
| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

* `index on email, unique: true`
* `index on session_token, unique: true`
* has_many `profiles`

## `profiles`
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `name`        | string    | not null, indexed              |
| `picture`     | string    | not null                       |
| `user_id`     | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

* belongs to `user`
* has many `likes`
* has one `list`
* `user_id` references `user` table
* indexed on `[:user_id, :name], unique: true` (can't have two profiles with same name)

## `likes`
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `profile_id`  | integer   | not null, indexed, foreign key |
| `content_id`  | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

* belongs to `profile`
* belongs to `content`
* `profile_id` references `profiles` table
* `content_id` references `content` table

## `list`
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `profile_id`  | integer   | not null, indexed, foreign key |
| `content_id`  | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

* belongs to `profile`
* belongs to `content`
* `profile_id` references `profiles` table
* `content_id` references `content` table

## `content`
|   column name     | data type |        details        |
|-------------------|-----------|-----------------------|
| `id`              | integer   | not null, primary key |
| `title`           | string    | not null              |
| `description`     | string    | not null              |
| `year`            | integer   | not null              |
| `parental_rating` | string    | not null              |
| `runtime`         | integer   | not null              |
| `created_at`      | datetime  | not null              |
| `updated_at`      | datetime  | not null              |

* has many `likes`

## `video`
| column name   | data type |             details            |
|---------------|-----------|--------------------------------|
| `id`          | integer   |      not null, primary key     |
| `title`       | string    |            not null            |
| `description` | string    |            not null            |
| `runtime`     | integer   |            not null            |
| `season`      | integer   |            not null            |
| `content_id`  | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  |            not null            |
| `updated_at`  | datetime  |            not null            |

* `content_id` references `content` table
* belongs to `content`