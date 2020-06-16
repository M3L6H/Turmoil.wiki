# Even Chaos is Bound by Laws...

Really just an edgy postgres database schema.

## **`entities`**

Sometimes called "users" by the less enlightened.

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

[`ActiveStorage`]: Users will also have a profile picture.

## **`dimensions`**

Also known as servers in circles that are less- _chaotic_.

| **column name** | **data type** | **details**                    |
|-----------------|:-------------:|--------------------------------|
| `id`            |    integer    | not null, primary key          |
| `name`          |     string    | not null                       |
| `user_id`       |    integer    | not null, indexed, foreign key |
| `created_at`    |    datetime   | not null                       |
| `updated_at`    |    datetime   | not null                       |

### Extra Saucy Details

- index on `user_id`
- foreign key `user_id` references the **ruler** (creator/owner) of the dimension

### Notes

[`ActiveStorage`]: Servers will have a server icon.