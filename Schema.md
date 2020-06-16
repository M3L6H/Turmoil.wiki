# Even Chaos is Bound by Laws...

~~Really just an edgy postgres database schema.~~

###### For the Lazy

- [entities](#entities)
- [dimensions](#dimensions)
- [roles](#roles)
- [dimension_entities](#dimension_entities)
- [realms](#realms)
- [clusters](#clusters)
- [text permissions](#text_permissions)
- [voice permissions](#voice_permissions)
- [missives](#missives)
- [summonses](#summonses)
- [comrades](#comrades)
- [privacy_and_safeties](#privacy_and_safeties)
- [app_settings](#app_settings)

<a name="entities"/>

## **`entities`**

Sometimes called "users" by the less enlightened.

| **column name**   | **data type** | **details**                          |
|-------------------|:-------------:|--------------------------------------|
| `id`              |    integer    | not null, primary key                |
| `username`        |     string    | not null, indexed, unique, limit: 32 |
| `email`           |     string    | not null, indexed, unique            |
| `password_digest` |     string    | not null                             |
| `session_token`   |     string    | not null, indexed, unique            |
| `status`          |     string    | not null                             |
| `created_at`      |    datetime   | not null                             |
| `updated_at`      |    datetime   | not null                             |

### Extra Juicy Details

- index on `username, unique: true`
- index on `email, unique: true`
- index on `session_token, unique: true`

### Notes

[`ActiveStorage`]: Entities will also have a profile picture.

Status describes an entity's online status.

<a name="dimensions"/>

## **`dimensions`**

Also known as servers in circles that are less- _chaotic_.

| **column name** | **data type** | **details**                    |
|-----------------|:-------------:|--------------------------------|
| `id`            |    integer    | not null, primary key          |
| `name`          |     string    | not null, limit: 128           |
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
| `name`                |     string    | not null, limit: 128           |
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
| `role_id`       |     string    | indexed, foreign key           |
| `nickname`      |     string    | not null, limit: 32            |
| `temporary`     |    boolean    | not null, default: false       |
| `created_at`    |    datetime   | not null                       |
| `updated_at`    |    datetime   | not null                       |

### Extra Sneaky Details

- index on `[entity_id, dimension_id], unique: true`
- index on `role_id`

### Notes

[Roles](#roles) are defined during server set up and keep track of the [entity's](#entities) permissions/power within the [dimension](#dimensions).

If a dimension_entity is `temporary`, the [entity](#entities) is kicked when they disconnect (unless a role is assigned to them).

<a name="realms"/>

## **`realms`**

We _could_ call them channels, but that's hardly in keeping with the theme here, now is it?

| **column name** | **data type** | **details**                        |
|-----------------|:-------------:|------------------------------------|
| `id`            |    integer    | not null, primary key              |
| `name`          |     string    | not null, limit: 128               |
| `topic`         |      text     | not null, default: "", limit: 1024 |
| `slowmode`      |    integer    | not null, default: 0               |
| `entity_limit`  |    integer    | limit: 99                          |
| `nsfw`          |    boolean    | not null, default: false           |
| `cluster_id`    |    integer    | not null, indexed, foreign key     |
| `type`          |     string    | not null, default: "text"          |
| `created_at`    |    datetime   | not null                           |
| `updated_at`    |    datetime   | not null                           |

### Extra Slippery Details

- index on `cluster_id`

### Notes

`slowmode` is an integer representing a cooldown time in milliseconds between messages (applies to "text" channels only).

`entity_limit` is an integer representing how many [entities](#entities) are allowed in the channel at once (applies to "voice" channels only). `NULL` implies no limit. **[Entities](#entities) with `move_members` permission ignore this limit and can move other users into the channel.**

`type` distinguishes a channel between voice chat and text.

Realms belong to [clusters](#clusters) which in turn belong to [dimensions](dimensions).

<a name="clusters"/>

## **`clusters`**

Groups of [realms](#realms) are called clusters. They are the chief way of keeping a [dimension](dimensions) organized.

| **column name**   | **data type** | **details**                        |
|-------------------|:-------------:|------------------------------------|
| `id`              |    integer    | not null, primary key              |
| `name`            |     string    | not null, limit: 128               |
| `private`         |    boolean    | not null, default: false           |
| `permitted_roles` |    integer    | not null, array: true, default: [] |
| `dimension_id`    |    integer    | not null, indexed, foreign key     |
| `created_at`      |    datetime   | not null                           |
| `updated_at`      |    datetime   | not null                           |

### Extra Tasty Details

- index on `dimension_id`

### Notes

If a cluster is marked as `private`, all [realms](#realms) inside it will inherit the list of `permitted_roles` provided. If the cluster is not marked as `private`, `permitted_roles` is ignored.

<a name="text_permissions"/>

## **`text_permissions`**

To control those insane [entities](#entities) in your individual [realms](#realms).

| **column name**      | **data type** | **details**                    |
|----------------------|:-------------:|--------------------------------|
| `id`                 |    integer    | not null, primary key          |
| `channel_id`         |    integer    | not null, indexed, foreign key |
| `role_id`            |    integer    | indexed, foreign key           |
| `entity_id`          |    integer    | indexed, foreign key           |
| `create_invite`      |    boolean    |                                |
| `manage_channel`     |    boolean    |                                |
| `manage_permissions` |    boolean    |                                |
| `read_messages`      |    boolean    |                                |
| `send_messages`      |    boolean    |                                |
| `manage_messages`    |    boolean    |                                |
| `embed_links`        |    boolean    |                                |
| `attach_files`       |    boolean    |                                |
| `created_at`         |    datetime   | not null                       |
| `updated_at`         |    datetime   | not null                       |

### Extra Fishy Details

- index on `[channel_id, role_id, entity_id], unique: true`

<a name="text_permission_notes"/>

### Notes

One of `role_id` or `entity_id` should not be null. This describes whether these permissions are for all [entities](#entities) with a particular role or a particular [entity](#entities).

We use PostgreSQL's notion of ternary logic to manage our permissions. When any of the fields are `NULL`, we default to the [dimension](#dimensions)'s permissions.

<a name="voice_permissions"/>

## **`voice_permissions`**

Because _completely_ free speech is overrated...

| **column name**      | **data type** | **details**                    |
|----------------------|:-------------:|--------------------------------|
| `id`                 |    integer    | not null, primary key          |
| `channel_id`         |    integer    | not null, indexed, foreign key |
| `role_id`            |    integer    | indexed, foreign key           |
| `entity_id`          |    integer    | indexed, foreign key           |
| `create_invite`      |    boolean    |                                |
| `manage_channel`     |    boolean    |                                |
| `manage_permissions` |    boolean    |                                |
| `view_channel`       |    boolean    |                                |
| `connect`            |    boolean    |                                |
| `speak`              |    boolean    |                                |
| `video`              |    boolean    |                                |
| `mute_members`       |    boolean    |                                |
| `deafen_members`     |    boolean    |                                |
| `move_members`       |    boolean    |                                |
| `priority_speaker`   |    boolean    |                                |
| `created_at`         |    datetime   | not null                       |
| `updated_at`         |    datetime   | not null                       |

### Extra Sleazy Details

- index on `[channel_id, role_id, entity_id], unique: true`

### Notes

See [the notes on text_permissions](#text_permission_notes).

<a name="missives"/>

## **`missives`**

Also known as messages for those not _in the know_.

| **column name**    | **data type** | **details**                    |
|--------------------|:-------------:|--------------------------------|
| `id`               |    integer    | not null, primary key          |
| `entity_id`        |    integer    | not null, indexed, foreign key |
| `messageable_id`   |    integer    | not null, indexed, foreign key |
| `messageable_type` |     string    | not null                       |
| `body`             |      text     | not null                       |
| `created_at`       |    datetime   | not null                       |
| `updated_at`       |    datetime   | not null                       |

### Extra Wonky Details

- index on `entity_id`
- index on `messageable_id`

### Notes

`messageable_id` and `messageable_type` are used for polymorphic associations. This is because missives can be sent either in text [realms](#realms) or directly between [entities](#entities).

<a name="summonses"/>

## [**`summonses`**](https://www.merriam-webster.com/dictionary/summons)

In a less forceful world, people might call this an invite.

| **column name** | **data type** | **details**                    |
|-----------------|:-------------:|--------------------------------|
| `id`            |    integer    | not null, primary key          |
| `dimension_id`  |    integer    | not null, indexed, foreign key |
| `expire_after`  |     bigint    | default: 86400                 |
| `max_uses`      |    integer    |                                |
| `url`           |     string    | not null, indexed, unique      |
| `temporary`     |    boolean    | not null, default: false       |
| `created_at`    |    datetime   | not null                       |
| `updated_at`    |    datetime   | not null                       |

### Extra Feisty Details

- index on `dimension_id`
- index on `url, unique: true`

### Notes

While it is possible to have the summons url simply be the "show" action of the summonses controller, this is undesirable for several reasons. 

1. It is possible for users to randomly stumble on summonses they might not have been meant to see just by trying random numbers in their browser
2. It exposes more of the inner workings of the app to users than may be desirable
3. ~~It's not how our unnamed older cousin does it~~

A `temporary` summons will create temporary members which are automatically kicked when they disconnect unless a role has been assigned.

The default value of `expire_after` is one day in minutes. When null, it indicates that the summons does not expire until manually deleted.

When `max_uses` is null, it indicates that the summons can be used many times without limitation.

<a name="comrades"/>

## **`comrades`**

Friends? FRIENDS?? **THIS WORD DOES NOT EXIST IN THE MOTHERLAND!!!**

| **column name** | **data type** | **details**                    |
|-----------------|:-------------:|--------------------------------|
| `id`            |    integer    | not null, primary key          |
| `comrade_id`    |    integer    | not null, indexed, foreign key |
| `entity_id`     |    integer    | not null, indexed, foreign key |
| `blocked`       |    boolean    | not null, default: false       |
| `pending`       |    boolean    | not null, default: true        |
| `created_at`    |    datetime   | not null                       |
| `updated_at`    |    datetime   | not null                       |

### Extra Zany Details

- index on `[comrade_id, entity_id], unique: true`

### Notes

`comrade_id` represents the [entity](#entities) that `entity_id` is comrades with. Since comrades is clearly a two-way relationship, this means there will be "duplicated data" in the sense that we will have two entries in the comrades table for every relationship. However, because our comrades table keeps track of more than just relationship status (namely `blocked` and `pending`) which are one-way relationships, this ends up not being so redundant after all.

<a name="privacy_and_safeties"/>

## **`privacy_and_safeties`**

I got nothing on this one chief.

| **column name**                 | **data type** | **details**                            |
|---------------------------------|:-------------:|----------------------------------------|
| `id`                            |    integer    | not null, primary key                  |
| `entity_id`                     |    integer    | not null, indexed, unique, foreign key |
| `safe_direct_messaging`         |    boolean    |                                        |
| `direct_msgs_from_server_mmbrs` |    boolean    | not null, default: true                |
| `add_as_friend_everyone`        |    boolean    | not null, default: true                |
| `add_as_friend_f_of_f`          |    boolean    | not null, default: true                |
| `add_as_friend_server_mmbrs`    |    boolean    | not null, default: true                |
| `created_at`                    |    datetime   | not null                               |
| `updated_at`                    |    datetime   | not null                               |

### Extra Moldy Details

- index on `entity_id, unique: true`

### Notes

When `safe_direct_messaging` is `NULL`, it indicates that direct [missives](#missives) from [comrades](#comrades) do not need to be scanned. When true, all [missives](#missives) are scanned, and when false, no scanning is performed.

<a name="app_settings"/>

## **`app_settings`**

I'm getting tired... 😪

| **column name**          | **data type** | **details**                            |
|--------------------------|:-------------:|----------------------------------------|
| `id`                     |    integer    | not null, primary key                  |
| `entity_id`              |    integer    | not null, indexed, unique, foreign key |
| `voice_input_device`     |     string    | not null, default: "default"           |
| `voice_output_device`    |     string    | not null, default: "default"           |
| `input_volume`           |     float     | not null, default: 1.0                 |
| `output_volume`          |     float     | not null, default: 1.0                 |
| `push_to_talk`           |    boolean    | not null, default: true                |
| `auto_input_sensitivity` |    boolean    | not null, default: true                |
| `input_sensitivity`      |     float     | not null                               |
| `video_settings`         |     string    | not null                               |
| `no_mic_audio_warning`   |    boolean    | not null, default: true                |
| `browser_notifications`  |    boolean    | not null, default: false               |
| `unread_badge`           |    boolean    | not null, default: true                |
| `display_links`          |    boolean    | not null, default: true                |
| `display_uploads`        |    boolean    | not null, default: true                |
| `autoplay_gifs`          |    boolean    | not null, default: true                |
| `website_preview`        |    boolean    | not null, default: true                |
| `auto_convert_emojis`    |    boolean    | not null, default: true                |
| `show_spoiler_content`   |     string    | not null, default: "on_click"          |
| `theme`                  |     string    | not null, default: "dark"              |
| `created_at`             |    datetime   | not null                               |
| `updated_at`             |    datetime   | not null                               |

### Extra Crunchy Details

- index on `entity_id, unique: true`

### Notes

A ton of customization here. Most of these will not come into play until their corresponding features are implemented in the app.