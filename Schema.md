# Even Chaos is Bound by Laws...

~~Really just an edgy postgres database schema.~~

###### For the Lazy

- [entities](#entities)
- [dimensions](#dimensions)
- [roles](#roles)
- [dimension_entities](#dimension_entities)

<a name="entities"/>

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

<a name="dimensions"/>

## **`dimensions`**

Also known as servers in circles that are less- _chaotic_.

| **column name** | **data type** | **details**                    |
|-----------------|:-------------:|--------------------------------|
| `id`            |    integer    | not null, primary key          |
| `name`          |     string    | not null                       |
| `entity_id`     |    integer    | not null, indexed, foreign key |
| `created_at`    |    datetime   | not null                       |
| `updated_at`    |    datetime   | not null                       |

### Extra Saucy Details

- index on `entity_id`
- foreign key `entity_id` references the [**ruler** (creator/owner)](#entities) of the dimension

### Notes

[`ActiveStorage`]: Dimensions will have an icon.

<a name="roles"/>

## **`roles`**

It's what it says on the tin. [Entities](#entities) have functions in [dimensions](#dimensions). They get assigned roles to make sure they stay in their place.

Think moderators vs simple users.

| **column name**       | **data type** | **details**                    |
|-----------------------|:-------------:|--------------------------------|
| `id`                  |    integer    | not null, primary key          |
| `name`                |     string    | not null                       |
| `dimension_id`        |    integer    | not null, indexed, foreign key |
| `administrator`       |    boolean    | not null, default: false       |
| `manage_dimension`    |    boolean    | not null, default: false       |
| `manage_roles`        |    boolean    | not null, default: false       |
| `manage_realms`       |    boolean    | not null, default: false       |
| `kick_members`        |    boolean    | not null, default: false       |
| `ban_members`         |    boolean    | not null, default: false       |
| `create_invite`       |    boolean    | not null, default: true        |
| `change_nickname`     |    boolean    | not null, default: true        |
| `manage_nickname`     |    boolean    | not null, default: false       |
| `read_see_text_voice` |    boolean    | not null, default: true        |
| `send_messages`       |    boolean    | not null, default: true        |
| `manage_messages`     |    boolean    | not null, default: false       |
| `embed_links`         |    boolean    | not null, default: true        |
| `attach_files`        |    boolean    | not null, default: true        |
| `voice_connect`       |    boolean    | not null, default: true        |
| `speak`               |    boolean    | not null, default: true        |
| `video`               |    boolean    | not null, default: true        |
| `mute_members`        |    boolean    | not null, default: false       |
| `deafen_members`      |    boolean    | not null, default: false       |
| `move_members`        |    boolean    | not null, default: false       |
| `priority_speaker`    |    boolean    | not null, default: false       |
| `can_be_deleted`      |    boolean    | not null, default: true        |
| `created_at`          |    datetime   | not null                       |
| `updated_at`          |    datetime   | not null                       |

### Extra Spicy Details

- index on `dimension_id`

### Notes

A whole lot of configuration in here. **Most of it won't have any bearing until the corresponding features are implemented.**

**IMPORTANT**: `can_be_deleted` references a role's ability to be deleted. All dimensions must have at least one role. This role is created automatically when the dimension is created with the default permissions. This role will have `can_be_deleted` set to false.

<a name="dimension_entities"/>

## **`dimension_entities`**

[Dimensional](#dimensions) fabric that anchors [entities](#entities) in place and shows them their place in the world.

Translation for peons \*eye roll\*: a joins table between users, servers, and [roles](#roles).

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

[Roles](#roles) are defined during server set up and keep track of the [entity's](#entities) permissions/power within the [dimension](#dimensions).