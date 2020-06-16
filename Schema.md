# Even Chaos is Bound by Laws...

~~Really just an edgy postgres database schema.~~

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
| `entity_id`       |    integer    | not null, indexed, foreign key |
| `created_at`    |    datetime   | not null                       |
| `updated_at`    |    datetime   | not null                       |

### Extra Saucy Details

- index on `entity_id`
- foreign key `entity_id` references the **ruler** (creator/owner) of the dimension

### Notes

[`ActiveStorage`]: Servers will have a server icon.

## **`dimension_entities`**

Dimensional fabric that anchors entities in place and shows them their place in the world.

Translation for peons \*eye roll\*: a joins table between users, servers, and roles.

| **column name** | **data type** | **details**                    |
|-----------------|:-------------:|--------------------------------|
| `id`            |    integer    | not null, primary key          |
| `dimension_id`  |    integer    | not null, indexed, foreign key |
| `entity_id`     |    integer    | not null, indexed, foreign key |
| `role_id`       |     string    | not null, indexed, foreign key |
| `created_at`    |    datetime   | not null                       |
| `updated_at`    |    datetime   | not null                       |

### Extra Sneaky Details

- index on `[entity_id, dimension_id], unique: true`
- index on `role_id`

### Notes

Roles are defined at server creation and keep track of the entity's permissions/power within the dimension.