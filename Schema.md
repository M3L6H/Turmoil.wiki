# Even Turmoil is Bound by Laws...

~~Really just an edgy postgres database schema.~~

###### For the Lazy

- [beings](#beings)
- [dimensions](#dimensions)
- [roles](#roles)
- [dimension_beings](#dimension_beings)
- [realms](#realms)
- [clusters](#clusters)
- [text permissions](#text_permissions)
- [voice permissions](#voice_permissions)
- [missives](#missives)
- [summonses](#summonses)
- [comrades](#comrades)
- [privacy_and_safeties](#privacy_and_safeties)
- [app_settings](#app_settings)
- [conversations](#conversations)
- [being_conversations](#being_conversations)
- [dimension_settings](#dimension_settings)
- [dimension_being_settings](#dimension_being_settings)
- [realm_being_settings](#realm_being_settings)
- [reactions](#reactions)

<a name="beings"/>

## **`beings`**

###### [link to controller](https://github.com/M3L6H/Turmoil/wiki/Controllers#beings_controller)

###### [link to model](https://github.com/M3L6H/Turmoil/wiki/Models#being)

Sometimes called "users" by the less enlightened.

| **column name**     | **data type** | **details**                          |
|---------------------|:-------------:|--------------------------------------|
| `id`                |    integer    | not null, primary key                |
| `username`          |     string    | not null, indexed, unique, limit: 32 |
| `email`             |     string    | not null, indexed, unique            |
| `password_digest`   |     string    | not null                             |
| `session_token`     |     string    | not null, indexed, unique            |
| `status`            |     string    | not null, default: "online"          |
| `custom_status`     |     string    | limit: 128                           |
| `voiceable_id`      |    integer    | indexed, foreign key                 |
| `voiceable_type`    |     string    |                                      |
| `textable_id`       |    integer    | indexed, foreign key                 |
| `textable_type`     |     string    |                                      |
| `created_at`        |    datetime   | not null                             |
| `updated_at`        |    datetime   | not null                             |

### Extra Juicy Details

- index on `username, unique: true`
- index on `email, unique: true`
- index on `session_token, unique: true`
- index on `joined_voice_id`
- index on `focused_text_id`
- foreign key `voiceable_id` references a voice [realm](#realms) or a voice [conversation](#conversations)
- foreign key `textable_id` references a text [realm](#realms) or a text [conversation](#conversations)

### Notes

[`ActiveStorage`]: Beings will also have a profile picture.

Status describes an being's online status.

<a name="dimensions"/>

## **`dimensions`**

###### [link to controller](https://github.com/M3L6H/Turmoil/wiki/Controllers#dimensions_controller)

###### [link to model](https://github.com/M3L6H/Turmoil/wiki/Models#dimension)

Also known as servers in circles that are less- _chaotic_.

| **column name** | **data type** | **details**                    |
|-----------------|:-------------:|--------------------------------|
| `id`            |    integer    | not null, primary key          |
| `name`          |     string    | not null, limit: 128           |
| `being_id`     |    integer    | not null, indexed, foreign key |
| `public`        |    boolean    | not null, default: false       |
| `created_at`    |    datetime   | not null                       |
| `updated_at`    |    datetime   | not null                       |

### Extra Saucy Details

- index on `being_id`
- foreign key `being_id` references the [**ruler** (creator/owner)](#beings) of the dimension

### Notes

[`ActiveStorage`]: Dimensions will have an icon.

<a name="roles"/>

## **`roles`**

###### [link to controller](https://github.com/M3L6H/Turmoil/wiki/Controllers#roles_controller)

###### [link to model](https://github.com/M3L6H/Turmoil/wiki/Models#role)

It's what it says on the tin. [Beings](#beings) have functions in [dimensions](#dimensions). They get assigned roles to make sure they stay in their place.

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
| `create_summons`      |    boolean    | not null, default: true        |
| `change_nickname`     |    boolean    | not null, default: true        |
| `manage_nickname`     |    boolean    | not null, default: false       |
| `read_see_text_voice` |    boolean    | not null, default: true        |
| `send_missives`       |    boolean    | not null, default: true        |
| `manage_missives`     |    boolean    | not null, default: false       |
| `embed_links`         |    boolean    | not null, default: true        |
| `attach_files`        |    boolean    | not null, default: true        |
| `all_mentions`        |    boolean    | not null, default: true        |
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
- foreign key `dimension_id` references the [dimension](#dimensions) of the role

### Notes

A whole lot of configuration in here. **Most of it won't have any bearing until the corresponding features are implemented.**

**IMPORTANT**: `can_be_deleted` references a role's ability to be deleted. All dimensions must have at least one role. This role is created automatically when the dimension is created with the default permissions. This role will have `can_be_deleted` set to false.

If a user does not have permissions for `all_mentions`, they will not be allowed to send [missives](#missives) that contain @everyone, or @here mentions.

<a name="dimension_beings"/>

## **`dimension_beings`**

###### [link to controller](https://github.com/M3L6H/Turmoil/wiki/Controllers#dimension_beings_controller)

###### [link to model](https://github.com/M3L6H/Turmoil/wiki/Models#dimension_being)

[Dimensional](#dimensions) fabric that anchors [beings](#beings) in place and shows them their place in the world.

Translation for peons \*eye roll\*: a joins table between users, servers, and [roles](#roles).

| **column name** | **data type** | **details**                    |
|-----------------|:-------------:|--------------------------------|
| `id`            |    integer    | not null, primary key          |
| `dimension_id`  |    integer    | not null, indexed, foreign key |
| `being_id`      |    integer    | not null, indexed, foreign key |
| `role_id`       |    integer    | indexed, foreign key           |
| `nickname`      |     string    | not null, limit: 32            |
| `temporary`     |    boolean    | not null, default: false       |
| `banned`        |    boolean    | not null, default: false       |
| `created_at`    |    datetime   | not null                       |
| `updated_at`    |    datetime   | not null                       |

### Extra Sneaky Details

- index on `[being_id, dimension_id], unique: true`
- index on `role_id`
- foreign key `dimension_id` references the [dimension](#dimensions) of the dimension_being
- foreign key `being_id` references the [being](#beings) of the dimension_being
- foreign key `role_id` references the [role](#roles) of the dimension_being

### Notes

[Roles](#roles) are defined during server set up and keep track of the [being's](#beings) permissions/power within the [dimension](#dimensions).

If a dimension_being is `temporary`, the [being](#beings) is kicked when they disconnect (unless a role is assigned to them).

<a name="realms"/>

## **`realms`**

###### [link to controller](https://github.com/M3L6H/Turmoil/wiki/Controllers#realms_controller)

###### [link to model](https://github.com/M3L6H/Turmoil/wiki/Models#realm)

We _could_ call them channels, but that's hardly in keeping with the theme here, now is it?

| **column name** | **data type** | **details**                        |
|-----------------|:-------------:|------------------------------------|
| `id`            |    integer    | not null, primary key              |
| `name`          |     string    | not null, limit: 128               |
| `topic`         |      text     | not null, default: "", limit: 1024 |
| `slowmode`      |    integer    | not null, default: 0               |
| `being_limit`   |    integer    |                                    |
| `nsfw`          |    boolean    | not null, default: false           |
| `cluster_id`    |    integer    | indexed, foreign key               |
| `dimension_id`  |    integer    | not null, indexed, foreign key     |
| `realm_type`    |     string    | not null, default: "text"          |
| `next_orderable_id` | integer   | indexed, foreign key               |
| `next_orderable_type` | string  | indexed                            |
| `prev_orderable_id` | integer   | indexed, foreign key               |
| `prev_orderable_type` | string  | indexed                            |
| `created_at`    |    datetime   | not null                           |
| `updated_at`    |    datetime   | not null                           |

### Extra Slippery Details

- index on `cluster_id`
- index on `dimension_id`
- index on `[next_orderable_id, next_orderable_type]`
- index on `[prev_orderable_id, prev_orderable_type]`
- foreign key `cluster_id` references the [cluster](#clusters) the `realm` belongs to
- foreign key `dimension_id` references the [dimension](#dimensions) the `realm` belongs to
- foreign key `next_orderable_id` polymorphically references the [cluster](#clusters) or realm that comes after this one
- foreign key `prev_orderable_id` polymorphically references the [cluster](#clusters) or realm that comes before this one

### Notes

`slowmode` is an integer representing a cooldown time in milliseconds between messages (applies to "text" channels only).

`being_limit` is an integer representing how many [beings](#beings) are allowed in the channel at once (applies to "voice" channels only). `NULL` implies no limit. **[Beings](#beings) with `move_members` permission ignore this limit and can move other users into the channel.**

`type` distinguishes a channel between voice chat and text.

Realms belong to [clusters](#clusters) which in turn belong to [dimensions](dimensions); however, realms don't have to be in a cluster, thus cluster_id is nullable.

<a name="clusters"/>

## **`clusters`**

###### [link to controller](https://github.com/M3L6H/Turmoil/wiki/Controllers#clusters_controller)

###### [link to model](https://github.com/M3L6H/Turmoil/wiki/Models#cluster)

Groups of [realms](#realms) are called clusters. They are the chief way of keeping a [dimension](dimensions) organized.

| **column name**   | **data type** | **details**                        |
|-------------------|:-------------:|------------------------------------|
| `id`              |    integer    | not null, primary key              |
| `name`            |     string    | not null, limit: 128               |
| `private`         |    boolean    | not null, default: false           |
| `permitted_roles` |    integer    | not null, array: true, default: [] |
| `dimension_id`    |    integer    | not null, indexed, foreign key     |
| `next_orderable_id` | integer     | indexed, foreign key               |
| `next_orderable_type` | string    | indexed                            |
| `created_at`      |    datetime   | not null                           |
| `updated_at`      |    datetime   | not null                           |

### Extra Tasty Details

- index on `dimension_id`
- index on `[next_orderable_id, next_orderable_type]`
- index on `[prev_orderable_id, prev_orderable_type]`
- foreign key `dimension_id` references the [dimension](#dimensions) the cluster belongs to
- foreign key `next_orderable_id` polymorphically references the cluster or [realm](#realms) that comes after this one
- foreign key `prev_orderable_id` polymorphically references the cluster or [realm](#realms) that comes before this one

### Notes

If a cluster is marked as `private`, all [realms](#realms) inside it will inherit the list of `permitted_roles` provided. If the cluster is not marked as `private`, `permitted_roles` is ignored.

<a name="text_permissions"/>

## **`text_permissions`**

###### [link to controller](https://github.com/M3L6H/Turmoil/wiki/Controllers#text_permissions_controller)

###### [link to model](https://github.com/M3L6H/Turmoil/wiki/Models#text_permission)

To control those insane [beings](#beings) in your individual [realms](#realms).

| **column name**      | **data type** | **details**                    |
|----------------------|:-------------:|--------------------------------|
| `id`                 |    integer    | not null, primary key          |
| `realm_id`           |    integer    | not null, indexed, foreign key |
| `permissible_id`     |    integer    | not null, indexed, foreign key |
| `permissible_type`   |     string    | not null                       |
| `create_invite`      |    boolean    |                                |
| `manage_channel`     |    boolean    |                                |
| `manage_permissions` |    boolean    |                                |
| `read_messages`      |    boolean    |                                |
| `send_messages`      |    boolean    |                                |
| `manage_messages`    |    boolean    |                                |
| `embed_links`        |    boolean    |                                |
| `attach_files`       |    boolean    |                                |
| `all_mentions`       |    boolean    |                                |
| `created_at`         |    datetime   | not null                       |
| `updated_at`         |    datetime   | not null                       |

### Extra Fishy Details

- index on `[realm_id, permissible_id, permissible_type], unique: true`
- foreign key `realm_id` references the [realm](#realms) the text_permission belongs to
- foreign key `permissible_id` references the permissible model ([role](#roles), [being](#beings)) the text_permission belongs to

<a name="text_permission_notes"/>

### Notes

`permissible_id` and `permissible_type` describe whether these permissions are for all [beings](#beings) with a particular [role](#roles) or a particular [being](#beings).

We use PostgreSQL's notion of ternary logic to manage our permissions. When any of the fields are `NULL`, we default to the [dimension](#dimensions)'s permissions.

<a name="voice_permissions"/>

## **`voice_permissions`**

###### [link to controller](https://github.com/M3L6H/Turmoil/wiki/Controllers#voice_permissions_controller)

###### [link to model](https://github.com/M3L6H/Turmoil/wiki/Models#voice_permission)

Because _completely_ free speech is overrated...

| **column name**      | **data type** | **details**                    |
|----------------------|:-------------:|--------------------------------|
| `id`                 |    integer    | not null, primary key          |
| `realm_id`           |    integer    | not null, indexed, foreign key |
| `permissible_id`     |    integer    | not null, indexed, foreign key |
| `permissible_type`   |     string    | not null                       |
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

- index on `[realm_id, permissible_id, permissible_type], unique: true`
- foreign key `realm_id` references the [realm](#realms) the voice_permission belongs to
- foreign key `permissible_id` references the permissible model ([role](#roles), [being](#beings)) the voice_permission belongs to

### Notes

See [the notes on text_permissions](#text_permission_notes).

<a name="missives"/>

## **`missives`**

###### [link to controller](https://github.com/M3L6H/Turmoil/wiki/Controllers#missives_controller)

###### [link to model](https://github.com/M3L6H/Turmoil/wiki/Models#missive)

Also known as messages for those not _in the know_.

| **column name**    | **data type** | **details**                    |
|--------------------|:-------------:|--------------------------------|
| `id`               |    integer    | not null, primary key          |
| `being_id`        |    integer    | not null, indexed, foreign key |
| `messageable_id`   |    integer    | not null, indexed, foreign key |
| `messageable_type` |     string    | not null                       |
| `body`             |      text     | not null                       |
| `pinned`           |    boolean    | not null, default: false       |
| `created_at`       |    datetime   | not null                       |
| `updated_at`       |    datetime   | not null                       |

### Extra Wonky Details

- index on `being_id`
- index on `messageable_id`
- foreign key `being_id` references the [being](#beings) who authored the missive
- foreign key `messageable_id` references the messageable model ([realm](#realms), [conversation](#conversations)) the missive was directed to

### Notes

[`ActiveStorage`]: missives could potentially have a file upload in them

`messageable_id` and `messageable_type` are used for polymorphic associations. This is because missives can be sent either in text [realms](#realms) or directly between [beings](#beings) through [conversations](#conversations).

<a name="summonses"/>

## [**`summonses`**](https://www.merriam-webster.com/dictionary/summons)

###### [link to controller](https://github.com/M3L6H/Turmoil/wiki/Controllers#summonses_controller)

###### [link to model](https://github.com/M3L6H/Turmoil/wiki/Models#summons)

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
- foreign key `dimension_id` references the [dimension](#dimensions) that the invite is for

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

###### [link to controller](https://github.com/M3L6H/Turmoil/wiki/Controllers#comrades_controller)

###### [link to model](https://github.com/M3L6H/Turmoil/wiki/Models#comrade)

Friends? FRIENDS?? **THIS WORD DOES NOT EXIST IN THE MOTHERLAND!!!**

| **column name** | **data type** | **details**                    |
|-----------------|:-------------:|--------------------------------|
| `id`            |    integer    | not null, primary key          |
| `comrade_id`    |    integer    | not null, indexed, foreign key |
| `being_id`     |    integer    | not null, indexed, foreign key |
| `blocked`       |    boolean    | not null, default: false       |
| `pending`       |    boolean    | not null, default: true        |
| `created_at`    |    datetime   | not null                       |
| `updated_at`    |    datetime   | not null                       |

### Extra Zany Details

- index on `[comrade_id, being_id], unique: true`
- foreign key `comrade_id` references the [being](#beings) the being has a relationship with
- foreign key `being_id` references the [being](#beings) that "owns" this relationship

### Notes

`comrade_id` represents the [being](#beings) that `being_id` is comrades with. Since comrades is clearly a two-way relationship, this means there will be "duplicated data" in the sense that we will have two entries in the comrades table for every relationship. However, because our comrades table keeps track of more than just relationship status (namely `blocked` and `pending`) which are one-way relationships, this ends up not being so redundant after all.

<a name="privacy_and_safeties"/>

## **`privacy_and_safeties`**

###### [link to controller](https://github.com/M3L6H/Turmoil/wiki/Controllers#privacy_and_safeties_controller)

###### [link to model](https://github.com/M3L6H/Turmoil/wiki/Models#privacy_and_safety)

I got nothing on this one chief.

| **column name**                    | **data type** | **details**                            |
|------------------------------------|:-------------:|----------------------------------------|
| `id`                               |    integer    | not null, primary key                  |
| `being_id`                        |    integer    | not null, indexed, unique, foreign key |
| `safe_direct_messaging`            |    boolean    |                                        |
| `direct_msgs_from_dimension_mmbrs` |    boolean    | not null, default: true                |
| `add_as_friend_everyone`           |    boolean    | not null, default: true                |
| `add_as_friend_f_of_f`             |    boolean    | not null, default: true                |
| `add_as_friend_server_mmbrs`       |    boolean    | not null, default: true                |
| `created_at`                       |    datetime   | not null                               |
| `updated_at`                       |    datetime   | not null                               |

### Extra Moldy Details

- index on `being_id, unique: true`
- foreign key `being_id` references the [being](#beings) this privacy_and_safety object is for

### Notes

When `safe_direct_messaging` is `NULL`, it indicates that direct [missives](#missives) from [comrades](#comrades) do not need to be scanned. When true, all [missives](#missives) are scanned, and when false, no scanning is performed.

<a name="app_settings"/>

## **`app_settings`**

###### [link to controller](https://github.com/M3L6H/Turmoil/wiki/Controllers#app_setting_controller)

###### [link to model](https://github.com/M3L6H/Turmoil/wiki/Models#app_setting)

I'm getting tired... 😪

| **column name**          | **data type** | **details**                            |
|--------------------------|:-------------:|----------------------------------------|
| `id`                     |    integer    | not null, primary key                  |
| `being_id`              |    integer    | not null, indexed, unique, foreign key |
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
| `hide_muted_realms`      |    boolean    | not null, default: false               |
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

- index on `being_id, unique: true`
- foreign key `being_id` references the [being](#beings) this app_settings object is for

### Notes

A ton of customization here. Most of these will not come into play until their corresponding features are implemented in the app.

<a name="conversations"/>

## **`conversations`**

###### [link to controller](https://github.com/M3L6H/Turmoil/wiki/Controllers#conversations_controller)

###### [link to model](https://github.com/M3L6H/Turmoil/wiki/Models#conversation)

Because even amidst Turmoil, people can be civilized.

| **column name** | **data type** | **details**                    |
|-----------------|:-------------:|--------------------------------|
| `id`            |    integer    | not null, primary key          |
| `being_id`     |    integer    | not null, indexed, foreign key |
| `type`          |     string    | not null, default: "text"      |
| `created_at`    |    datetime   | not null                       |
| `updated_at`    |    datetime   | not null                       |

### Extra Flirty Details

- index on `being_id`
- foreign key `being_id` references the [being](#beings) that owns this conversation

### Notes

The conversations table works hand-in-hand with the [being_conversations](#being_conversations) table to create direct message relationships.

<a name="being_conversations"/>

## **`being_conversations`**

###### [link to controller](https://github.com/M3L6H/Turmoil/wiki/Controllers#being_conversations_controller)

###### [link to model](https://github.com/M3L6H/Turmoil/wiki/Models#being_conversation)

Your classic join table between [beings](#beings) and their conversations [conversations](#conversations).

| **column name**   | **data type** | **details**                    |
|-------------------|:-------------:|--------------------------------|
| `id`              |    integer    | not null, primary key          |
| `being_id`       |    integer    | not null, indexed, foreign key |
| `conversation_id` |    integer    | not null, indexed, foreign key |
| `created_at`      |    datetime   | not null                       |
| `updated_at`      |    datetime   | not null                       |

### Extra Deadly Details

- index on `[being_id, conversation_id], unique: true`
- foreign key `being_id` references the [being](#beings) this being_conversation belongs to
- foreign key `conversation_id` references the [conversation](#conversations) this being_conversation belongs to

### Notes

While everyone in a direct messages group has equal rights and privileges, for the sake of the database, the [being](#beings) who initiated the [conversation](#conversations) will own it, and all other participants will be tracked through being_conversations.

<a name="dimension_settings"/>

## **`dimension_settings`**

###### [link to controller](https://github.com/M3L6H/Turmoil/wiki/Controllers#dimension_settings_controller)

###### [link to model](https://github.com/M3L6H/Turmoil/wiki/Models#dimension_setting)

General settings for the aspiring dimension.

| **column name**            | **data type** | **details**                            |
|----------------------------|:-------------:|----------------------------------------|
| `id`                       |    integer    | not null, primary key                  |
| `dimension_id`             |    integer    | not null, indexed, unique, foreign key |
| `afk_realm_id`             |    integer    | indexed, unique, foreign key           |
| `afk_timeout`              |    integer    | not null, default: 5                   |
| `system_missives_realm_id` |    integer    | not null, indexed, unique, foreign key |
| `random_missive_on_join`   |    boolean    | not null, default: true                |
| `notify_only_mentions`     |    boolean    | not null, default: false               |
| `created_at`               |    datetime   | not null                               |
| `updated_at`               |    datetime   | not null                               |

### Extra Wily Details

- index on `dimension_id, unique: true`
- index on `afk_realm_id, unique: true`
- index on `system_missives_realm_id, unique: true`
- foreign key `dimension_id` references the [dimension](#dimensions) this dimension_setting belongs to
- foreign key `afk_realm_id` references the [realm](#realms) afk users in voice channels should be booted to
- foreign key `system_missives_realm_id` references the [realm](#realms) that system [missives](#missives) should be sent to

### Notes

Notify only mentions when set to true will only notify users of mentions (useful for public channels which can get very hectic).

<a name="dimension_being_settings"/>

## **`dimension_being_settings`**

###### [link to controller](https://github.com/M3L6H/Turmoil/wiki/Controllers#dimension_being_settings_controller)

###### [link to model](https://github.com/M3L6H/Turmoil/wiki/Models#dimension_being_setting)

Occasionally [dimensions](#dimensions) need tweaking for the individual [being](#beings), what can I say?

| **column name**                   | **data type** | **details**                    |
|-----------------------------------|:-------------:|--------------------------------|
| `id`                              |    integer    | not null, primary key          |
| `being_id`                       |    integer    | not null, indexed, foreign key |
| `dimension_id`                    |    integer    | not null, indexed, foreign key |
| `allow_msgs_from_dimension_mmbrs` |    boolean    | not null                       |
| `hide_muted_realms`               |    boolean    | not null                       |
| `created_at`                      |    datetime   | not null                       |
| `updated_at`                      |    datetime   | not null                       |

### Extra Racy Details

- index on `[being_id, dimension_id], unique: true`
- foreign key `being_id` references the [being](#beings) this dimension_setting belongs to
- foreign key `dimension_id` references the [dimension](#dimensions) this dimension_setting belongs to

### Notes

`allow_msgs_from_dimension_mmbrs` should have its default value taken from the corresponding [privacy_and_safety](#privacy_and_safeties) setting. 

`hide_muted_realms` should have its default value taken from the corresponding [app_setting](#app_settings) setting.

Technically this is a second join table between [dimensions](#dimensions) and [beings](#beings), but it makes sense to separate this from [dimension_beings](#dimension_beings), since they contain fundamentally different data.

<a name="realm_being_settings"/>

## **`realm_being_settings`**

###### [link to controller](https://github.com/M3L6H/Turmoil/wiki/Controllers#realm_being_settings_controller)

###### [link to model](https://github.com/M3L6H/Turmoil/wiki/Models#realm_being_setting)

Mainly takes care of muting [realms](#realms). Potentially can be expanded for dealing with notifications from mentions if I ever implement those.

| **column name** | **data type** | **details**                    |
|-----------------|:-------------:|--------------------------------|
| `id`            |    integer    | not null, primary key          |
| `being_id`     |    integer    | not null, indexed, foreign key |
| `realm_id`      |    integer    | not null, indexed, foreign key |
| `muted`         |    integer    | not null, default: 0           |
| `created_at`    |    datetime   | not null                       |
| `updated_at`    |    datetime   | not null                       |

### Extra Murky Details

- index on `[being_id, realm_id], unique: true`
- foreign key `being_id` references the [being](#beings) this realm_setting belongs to
- foreign key `realm_id` references the [realm](#realms) this realm_setting belongs to

### Notes

`muted` is an integer representing how long the [realm](#realms) should be muted for (in minutes). If it is set to -1, that indicates that the [realm](#realms) should be muted indefinitely.

<a name="reactions"/>

## **`reactions`**

###### [link to controller](https://github.com/M3L6H/Turmoil/wiki/Controllers#reactions_controller)

###### [link to model](https://github.com/M3L6H/Turmoil/wiki/Models#reaction)

Reactions are responses to [missives](#missives) by [beings](#beings) too lazy to type.

| **column name** | **data type** | **details**                    |
|-----------------|:-------------:|--------------------------------|
| `id`            |    integer    | not null, primary key          |
| `being_id`     |    integer    | not null, indexed, foreign key |
| `missive_id`    |    integer    | not null, indexed, foreign key |
| `content`       |     string    | not null                       |
| `created_at`    |    datetime   | not null                       |
| `updated_at`    |    datetime   | not null                       |

### Extra Wobbly Details

- index on `[being_id, missive_id], unique: true`
- foreign key `being_id` references the [being](#beings) that created this reaction
- foreign key `missive_id` references the [missive](#missives) that was reacted to

### Notes

Currently `content` is a string. This is supposed to represent the emoji that was used to react to the [missive](#missives).