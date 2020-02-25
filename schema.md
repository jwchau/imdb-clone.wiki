# Database Schema

## users
| column name     | datatype | details                   |
|-----------------|----------|---------------------------|
| id              | integer  | not null, primary key     |
| username        | string   | not null, indexed, unique |
| email           | string   | not null, indexed, unique |
| session_token   | string   | not null, indexed, unique |
| password_digest | string   | not null                  |
| created_at      | datetime | not null                  |
| updated_at      | datetime | not null                  |
* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: true

## movies
| column name | datatype | details               |
|-------------|----------|-----------------------|
| id          | integer  | not null, primary key |
| title       | string   | not null, indexed     |
| year        | integer  | not null, indexed     |
| runtime     | integer  | not null              |
| score       | integer  | not null              |
| created_at  | datetime | not null              |
| updated_at  | datetime | not null              |
* index on title, unique: true
* index on year, unique: true

## reviews
| column name | datatype | details                        |
|-------------|----------|--------------------------------|
| id          | integer  | not null, primary key          |
| movie_id    | integer  | not null, indexed, foreign key |
| user_id     | integer  | not null, indexed, foreign key |
| body        | text     | not null                       |
* index on [:movie_id, :user_id], unique: true

## ratings
| column name | datatype | details                        |
|-------------|----------|--------------------------------|
| id          | integer  | not null, primary key          |
| movie_id    | integer  | not null, indexed, foreign key |
| user_id     | integer  | not null, indexed, foreign key |
| score       | integer  | not null                       |
* index on [:movie_id, :user_id], unique: true

## tags
| column name   | datatype | details                   |
|---------------|----------|---------------------------|
| id            | integer  | not null, primary key     |
| name          | string   | not null, indexed, unique |
| taggable_id   | bigint   | not null                  |
| taggable_type | string   | not null                  |
* index on [:taggable_id, :taggable_type]

## castcrew 
| column name | datatype | details                   |
|-------------|----------|---------------------------|
| id          | integer  | not null, primary key     |
| name        | string   | not null, indexed, unique |
| role        | string   | not null, indexed         |
| birthdate   | datetime | not null                  |
* index on name, unique: true

## medias
| column name   | datatype | details               |
|---------------|----------|-----------------------|
| id            | integer  | not null, primary key |
| name          | string   | not null              |
| mediable_id   | bigint   | not null              |
| mediable_type | string   | not null              |
* index on medias, [:mediable_id, :mediable_type]

## details
| column name | datatype | details                   |
|-------------|----------|---------------------------|
| id          | integer  | not null, primary key     |
| movie_id    | integer  | not null, indexed, unique |
| summary     | string   |                           |
| storyline   | text     |                           |
| synopsis    | text     |                           |
| website     | string   |                           |
| box_office  | bigint   |                           |
| company     | string   |                           |
| technical   | string   |                           |
* index on movie_id