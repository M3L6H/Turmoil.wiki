# Even Chaos is Bound by Laws...

Really just an edgy postgres database schema.

## **`users`**

| **column name**   | **data type** | **details**               |
|-------------------|:-------------:|---------------------------|
| `id`              |    integer    | not null, primary key     |
| `username`        |     string    | not null, indexed, unique |
| `email`           |     string    | not null, indexed, unique |
| `password_digest` |     string    | not null                  |
| `session_token`   |     string    | not null, indexed, unique |
| `created_at`      |    datetime   | not null                  |
| `updated_at`      |    datetime   | not null                  |

### Extra Juicy Details

- index on `username, unique: true`
- index on `email, unique: true`
- index on `session_token, unique: true`

### Notes

Users will also have a profile picture.