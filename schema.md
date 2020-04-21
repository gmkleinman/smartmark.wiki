# Database Schema

## users

| column name     | data type    | details                   |
| ------------    | -------------| -------------             |
| id              | integer      | not null, primary key     |
| username        | string       | not null, indexed, unique |
| email           | string       | not null, indexed, unique |
| password_digest | string       | not null                  |
| session_token   | string       | not null, indexed, unique |
| created_at      | datetime     | not null                  |
| updated_at      | datetime     | not null                  |

* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: true

## passages

| column name     | data type    | details                   |
| ------------    | -------------| -------------             |
| id              | integer      | not null, primary key     |
| title           | string       | not null, indexed         |
| author          | string       | not null, indexed         |
| body            | string       | not null, indexed         |
| created_at      | datetime     | not null                  |
| updated_at      | datetime     | not null                  |

* index on title
* index on author
* index on body

##annotations
| column name     | data type    | details                   |
| ------------    | -------------| -------------             |
| id              | integer      | not null, primary key     |
| body            | string       | not null, indexed         |
| passage_id      | integer      | not null, indexed         |
| author_id       | integer      | not null, indexed         |
| created_at      | datetime     | not null                  |
| updated_at      | datetime     | not null                  |

* index on title
* index on author
* index on body

##upvotes
