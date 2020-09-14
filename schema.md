# Database Schema

## `users`

| column name     | data type    | details                   |
| ------------    | -------------| -------------             |
| `id`              | integer      | not null, primary key     |
| `username`        | string       | not null, indexed, unique |
| `email`           | string       | not null, indexed, unique |
| `password_digest` | string       | not null                  |
| `session_token`   | string       | not null, indexed, unique |
| `created_at`      | datetime     | not null                  |
| `updated_at`      | datetime     | not null                  |

* index on `username`, unique: true
* index on `email`, unique: true
* index on `session_token`, unique: true

## `passages`

| column name     | data type    | details                   |
| ------------    | -------------| -------------             |
| `id`.             | integer      | not null, primary key     |
| `title`           | string       | not null                  |
| `author`          | string       | not null                  |
| `body`            | array         | not null                  |
| `created_at`      | datetime     | not null                  |
| `updated_at`      | datetime     | not null                  |

## `annotations`

| column name     | data type    | details                                |
| ------------    | -------------| -------------                          |
| `id`              | integer      | not null, primary key                  |
| `body`            | text         | not null                               |
| `start_idx`      | integer      | not null, indexed, foreign key         |
| `end_idx`    | integer      | not null, indexed, foreign key         |
| `passage_id`      | integer      | not null, indexed, foreign key         |
| `annotator_id`    | integer      | not null, indexed, foreign key         |
| `created_at`      | datetime     | not null                               |
| `updated_at`      | datetime     | not null                               |

* `passage_id` references `passages`
* `annotator_id` references `users`

## `comments`

| column name     | data type    | details                                  |
| ------------    | -------------| -------------                            |
| `id`              | integer      | not null, primary key                    |
| `body`            | text         | not null                                 |
| `passage_id`      | integer      | not null, indexed, foreign key           |
| `commenter_id`    | integer      | not null, indexed, foreign key           |
| `created_at`      | datetime     | not null                                 |
| `updated_at`      | datetime     | not null                                 |

* `passage_id` references `passages`
* `commenter_id` references `users`

## `upvotes`

| column name     | data type    | details                                  |
| ------------    | -------------| -------------                            |
| `id`              | integer      | not null, primary key                    |
| `annotation_id`   | integer      | not null, indexed, foreign key           |
| `upvoter_id`      | integer      | not null, indexed, foreign key           |
| `created_at`      | datetime     | not null                                 |
| `updated_at`      | datetime     | not null                                 |

* `annotation_id` references `annotations`
* `upvoter_id` references `users`
* index on `[:upvoter_id, :annotation_id], unique: true`