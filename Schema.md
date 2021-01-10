## `users`

| column name     | data type | details                   | description                 |
|-----------------|-----------|---------------------------|-----------------------------|
| id              | integer   | not null, primary key     | User's unique id            |
| first_name      | string    | not null                  | User's first name           |
| last_name       | string    | not null                  | User's last name            |
| username        | string    | not null, indexed, unique | User's username             |
| email           | string    | not null, indexed, unique | User's email                |
| password_digest | string    | not null                  | User's encrypted password   |
| session_token   | string    | not null, indexed, unique | User's unique session token |
| balance         | float     | not null                  | User's current balance      |
| created_at      | datetime  | not null                  | Automatic timestamp         |
| updated_at      | datetime  | not null                  | Automatic timestamp         |

* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`

## `stocks`
