[Meteor Live](https://github.com/rjeriomenko/Meteor/wiki)

# Postgres Database Schema

## `users`

| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | bigint    | not null                  |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `username`        | string    | not null, indexed, unique |
| `full_name`       | string    | not null, indexed         |
| `session_token`   | string    | not null, indexed, unique |
| `site_settings`   | string    |                           |
| `profile_bio`     | string    | not null                  |
| `tagline`         | string    | not null                  |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

## `tales`

| column name     | data type | details                        |
|-----------------|-----------|--------------------------------|
| `id`            | bigint    | not null                       |
| `title`         | string    | not null                       |
| `content`       | string    | not null                       |
| `author_id`     | integer   | not null, indexed, foreign key |
| `publish_time`  | string    |                                |
| `created_at`    | datetime  | not null                       |
| `updated_at`    | datetime  | not null                       |

## `comets`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | bigint    | not null                       |
| `text`        | string    | not null                       |
| `user_id`     | integer   | not null, indexed, foreign key |
| `tale_id`     | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

## `stars` -- JOINS TABLE

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | bigint    | not null                       |
| `user_id`     | integer   | not null, indexed, foreign key |
| `tale_id`     | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

## `charts` -- JOINS TABLE

| column name             | data type | details                        |
|-------------------------|-----------|--------------------------------|
| `id`                    | bigint    | not null                       |
| `charter_user_id`       | integer   | not null, indexed, foreign key |
| `chartee_user_id`       | integer   | not null, indexed, foreign key |
| `created_at`            | datetime  | not null                       |
| `updated_at`            | datetime  | not null                       |

## `spaces` -- JOINS TABLE INC

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | bigint    | not null                       |
| `space_name`  | integer   | not null, indexed              |
| `tale_id`     | integer   | not null, indexed, foreign key |
| `user_id`     | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

## `constellations` -- JOINS TABLE INC

| column name           | data type | details                        |
|-----------------------|-----------|--------------------------------|
| `id`                  | bigint    | not null                       |
| `name`                | string    | not null, indexed, unique      |
| `constellation_name`  | integer   | not null, indexed              |
| `user_id`             | integer   | indexed, foreign key           |
| `tale_id`             | integer   | indexed, foreign key           |
| `created_at`          | datetime  | not null                       |
| `updated_at`          | datetime  | not null                       |