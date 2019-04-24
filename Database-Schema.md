## `users`
| column name       | data type | details                  |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `created_at`      | date      | not null                  |
| `updated_at`      | date      | not null                  |
| `email`           | string    | not null, indexed         |
| `password_digest` | string    | not null                  |
| `session token`   | string    | not null, indexed, unique |
| `first name`      | string    | not null                  |
| `last name`       | string    | not null                  |
| `date of birth`   | date      | not null                  |
| `gender`          | string    | not null                  |
| `email lists`     | string    |                           |
* index on username, unique: true
* index on session_token, unique: true
## `users`