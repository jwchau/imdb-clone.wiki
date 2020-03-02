# Database Schema

## **`users`**
| column name       | datatype | details                   |
|-------------------|----------|---------------------------|
| `id`              | integer  | not null, primary key     |
| `username`        | string   | not null, indexed, unique |
| `email`           | string   | not null, indexed, unique |
| `session_token`   | string   | not null, indexed, unique |
| `password_digest` | string   | not null                  |
| `created_at`      | datetime | not null                  |
| `updated_at`      | datetime | not null                  |
* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: true

## **`movies`**
| column name   | datatype | details               |
|---------------|----------|-----------------------|
| `id`          | integer  | not null, primary key |
| `title`       | string   | not null, indexed     |
| `year`        | integer  | not null, indexed     |
| `score`       | float    | not null              |
| `created_at`  | datetime | not null              |
| `updated_at`  | datetime | not null              |
* index on `title`, unique: true
* index on `year`, unique: true

## **`reviews`**
| column name   | datatype | details                        |
|---------------|----------|--------------------------------|
| `id`          | integer  | not null, primary key          |
| `movie_id`    | integer  | not null, indexed, foreign key |
| `user_id`     | integer  | not null, indexed, foreign key |
| `body`        | text     | not null                       |
* index on `[:movie_id, :user_id]`, unique: true
* `movie_id` is a foreign key to movies table
* `person_id` is a foreign key to people table


## **`ratings`**
| column name   | datatype | details                        |
|---------------|----------|--------------------------------|
| `id`          | integer  | not null, primary key          |
| `movie_id`    | integer  | not null, indexed, foreign key |
| `user_id`     | integer  | not null, indexed, foreign key |
| `score`       | integer  | not null                       |
* index on `[:movie_id, :user_id]`, unique: true

> _Using Gutentag library_
## **`taggings`**
| column name       | datatype | details                                |
|-------------------|----------|----------------------------------------|
| `id`              | integer  | not null, primary key                  |
| `tag_id`          | integer  | not null, indexed, foreign key         |
| `taggable_id`     | integer  | not null, foreign key                  |
| `taggable_type`   | string   | not null, foreign key                  |
* index on `[:tag_id, :taggable_id, :taggable_type]` :polymorphic association 
* `tag_id` is a foreign key to tags table

## **`tags`**
| column name      | data type | details                       |
|------------------|-----------|-------------------------------|
| `id`             | integer   | not null, primary key         |
| `name`           | string    | not null, indexed, unique     |
| `taggings_count` | string    | not null, indexed, default: 0 |
* index on `name`
* index on `taggings_count`

## **`people`**
| column name   | datatype | details                   |
|---------------|----------|---------------------------|
| `id`          | integer  | not null, primary key     |
| `name`        | string   | not null, indexed         |
| `birthdate`   | datetime | not null                  |
* index on `name`

## **`castcrew`**
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `movie_id`    | integer   | not null, indexed, foreign key |
| `person_id`   | integer   | not null, indexed, foreign key |
| `role`        | string    | not null, indexed              |
* index on `role`
* `movie_id` is a foreign key to movies table
* `person_id` is a foreign key to people table

## **`medias`**
| column name     | datatype | details               |
|-----------------|----------|-----------------------|
| `id`            | integer  | not null, primary key |
| `link`          | string   | not null              |
| `mediable_id`   | integer  | not null              |
| `mediable_type` | string   | not null              |
* index on `[:mediable_id, :mediable_type]`

## **`details`**
| column name   | datatype | details                   |
|---------------|----------|---------------------------|
| `id`          | integer  | not null, primary key     |
| `movie_id`    | integer  | not null, indexed, unique |
| `runtime`     | integer  |                           |
| `summary`     | string   |                           |
| `storyline`   | text     |                           |
| `synopsis`    | text     |                           |
| `website`     | string   |                           |
| `box_office`  | bigint   |                           |
| `company`     | string   |                           |
| `technical`   | string   |                           |
* index on `movie_id`
* `movie_id` is a foreign key to movies table