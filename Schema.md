[Meteor Live](https://github.com/rjeriomenko/Meteor/wiki)

# Postgres Database Schema

## `users`

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | bigint    | not null                  |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| username        | string    | not null, indexed, unique |
| session_token   | string    | not null, indexed, unique |
| site_settings   | string    | not null                  |
| membership      | string    | not null                  |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

## `profile`

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | bigint    | not null                       |
| content     | string    | not null                       |
| user_id     | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

## `tails`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | bigint    | not null                       |
| content       | string    | not null                       |
| author_id     | integer   | not null, indexed, foreign key |
| publish_time  | string    | not null                       |
| created_at    | datetime  | not null                       |
| updated_at    | datetime  | not null                       |

## `comets`

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | bigint    | not null                       |
| content     | string    | not null                       |
| user_id     | integer   | not null, indexed, foreign key |
| tail_id     | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

## `stars` -- JOINS TABLE

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | bigint    | not null                       |
| user_id     | integer   | not null, indexed, foreign key |
| tail_id     | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

## `follows` -- JOINS TABLE INC

| column name           | data type | details                        |
|-----------------------|-----------|--------------------------------|
| id                    | bigint    | not null                       |
| follower_user_id      | integer   | not null, indexed, foreign key |
| following_user_id     | integer   | not null, indexed, foreign key |
| created_at            | datetime  | not null                       |
| updated_at            | datetime  | not null                       |

## `spaces`

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | bigint    | not null                       |
| user_id     | integer   | not null, indexed, foreign key |
| name        | integer   | not null, indexed              |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |


## `space_members` -- JOINS TABLE INC

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | bigint    | not null                       |
| space_id    | integer   | not null, indexed, foreign key |
| tail_id     | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

## `constellations`

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | bigint    | not null                       |
| name        | string    | not null, indexed, unique      |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

## `constellation_members` -- JOINS TABLE INC

| column name       | data type | details                        |
|-------------------|-----------|--------------------------------|
| id                | bigint    | not null                       |
| name              | string    | not null, indexed, unique      |
| constellation_id  | integer   | not null, indexed, foreign key |
| user_id           | integer   | indexed, foreign key           |
| tail_id           | integer   | indexed, foreign key           |
| created_at        | datetime  | not null                       |
| updated_at        | datetime  | not null                       |

## `template`

| column name | data type | details  |
|-------------|-----------|----------|
| id          | bigint    | not null |
|             | string    | not null |
|             | string    | not null |
|             | string    | not null |
|             | string    | not null |
|             | string    | not null |
|             | string    | not null |
| created_at  | datetime  | not null |
| updated_at  | datetime  | not null |