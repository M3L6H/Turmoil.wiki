# All the Client-Side Goodness

It's my rails models. What else did you expect?

###### this will be long, so here you go

- [Entity](#entity)
- [Dimension](#dimension)
- [Role](#role)
- [DimensionEntity](#dimension_entity)
- [Realm](#realm)
- [Cluster](#cluster)
- [TextPermission](#text_permission)
- [VoicePermision](#voice_permission)
- [Missive](#missive)
- [Summons](#summons)
- [Comrade](#comrade)
- [PrivacyAndSafety](#privacy_and_safety)
- [AppSetting](#app_setting)
- [Conversation](#conversation)
- [EntityConversation](#entity_conversation)
- [DimensionSetting](#dimension_setting)

<a name="entity"/>

## **`Entity`**

###### [link to schema](https://github.com/M3L6H/Chaos/wiki/Schema#entities)

### Validations

| **column name**   | **validations**                                                                                  |
|-------------------|--------------------------------------------------------------------------------------------------|
| `username`        | presence: `true`, uniqueness: `true`, length: `{ in: 5..32 }`, does not include restricted chars |
| `email`           | presence: `true`, uniqueness: `true`, is valid email                                             |
| `password_digest` | presence: `true`                                                                                 |
| `session_token`   | presence: `true`, uniqueness: `true`                                                             |
| `status`          | presence: `true`, inclusion: `{ in: %w(online idle do_not_disturb invisible) }`                  |
| `custom_status`   | length: `{ maximum: 128 }`, does not include restricted chars                                    |

### Associations

| **association type** | **association name**      | **foreign key** | **class name**         | **options**                           |
|----------------------|---------------------------|-----------------|------------------------|---------------------------------------|
| `belongs_to`         | voiceable                 | voiceable_id    | voiceable_type         | optional: true, polymorphic: true     |
| `belongs_to`         | textable                  | textable_id     | textable_type          | optional: true, polymorphic: true     |
| `has_one`            | privacy_and_safety        | entity_id       | PrivacyAndSafety       | dependent: :destroy                   |
| `has_one`            | app_setting               | entity_id       | AppSetting             | dependent: :destroy                   |
| `has_many`           | dimensions                | entity_id       | Dimension              | dependent: :restrict_with_exception   |
| `has_many`           | dimension_entities        | entity_id       | DimensionEntity        | dependent: :destroy                   |
| `has_many`           | text_permissions          | permissible_id  | TextPermission         | dependent: :destroy, as: :permissible |
| `has_many`           | voice_permissions         | permissible_id  | VoicePermission        | dependent: :destroy, as: :permissible |
| `has_many`           | missives                  | entity_id       | Missive                | as: :messageable                      |
| `has_many`           | comrades                  | entity_id       | Comrade                | dependent: :destroy                   |
| `has_many`           | comrade_entities          | comrade_id      | Comrade                | dependent: :destroy                   |
| `has_many`           | conversations             | entity_id       | Conversation           | dependent: :destroy                   |
| `has_many`           | entity_conversations      | entity_id       | EntityConversation     | dependent: :destroy                   |
| `has_many`           | dimension_entity_settings | entity_id       | DimensionEntitySetting | dependent: :destroy                   |
| `has_many`           | realm_entity_settings     | entity_id       | RealmEntitySetting     | dependent: :destroy                   |
| `has_many`           | reactions                 | entity_id       | Reaction               |                                       |

<a name="dimension"/>

## **`Dimension`**

###### [link to schema](https://github.com/M3L6H/Chaos/wiki/Schema#dimensions)

### Validations

| **column name** | **validations**                                                                 |
|-----------------|---------------------------------------------------------------------------------|
| `name`          | presence: `true`, length: `{ maximum: 128 }`, does not include restricted chars |

### Associations

| **association type** | **association name**      | **foreign key** | **class name**         | **options**         |
|----------------------|---------------------------|-----------------|------------------------|---------------------|
| `belongs_to`         | entity                    | entity_id       | Entity                 |                     |
| `has_one`            | dimension_setting         | dimension_id    | DimensionSetting       | dependent: :destroy |
| `has_many`           | roles                     | dimension_id    | Role                   | dependent: :destroy |
| `has_many`           | dimension_entities        | dimension_id    | DimensionEntity        | dependent: :destroy |
| `has_many`           | clusters                  | dimension_id    | Cluster                | dependent: :destroy |
| `has_many`           | summonses                 | dimension_id    | Summons                | dependent: :destroy |
| `has_many`           | dimension_entity_settings | dimension_id    | DimensionEntitySetting | dependent: :destroy |

<a name="role"/>

## **`Role`**

[link to schema](https://github.com/M3L6H/Chaos/wiki/Schema#roles)

### Validations

| **column name**       | **validations**                                                                 |
|-----------------------|---------------------------------------------------------------------------------|
| `name`                | presence: `true`, length: `{ maximum: 128 }`, does not include restricted chars |
| `administrator`       | presence: `true`                                                                |
| `manage_dimension`    | presence: `true`                                                                |
| `manage_roles`        | presence: `true`                                                                |
| `manage_realms`       | presence: `true`                                                                |
| `kick_members`        | presence: `true`                                                                |
| `ban_members`         | presence: `true`                                                                |
| `create_invite`       | presence: `true`                                                                |
| `change_nickname`     | presence: `true`                                                                |
| `manage_nickname`     | presence: `true`                                                                |
| `read_see_text_voice` | presence: `true`                                                                |
| `send_messages`       | presence: `true`                                                                |
| `manage_messages`     | presence: `true`                                                                |
| `embed_links`         | presence: `true`                                                                |
| `attach_files`        | presence: `true`                                                                |
| `all_mentions`        | presence: `true`                                                                |
| `voice_connect`       | presence: `true`                                                                |
| `speak`               | presence: `true`                                                                |
| `mute_members`        | presence: `true`                                                                |
| `deafen_members`      | presence: `true`                                                                |
| `move_members`        | presence: `true`                                                                |
| `move_members`        | presence: `true`                                                                |
| `priority_speaker`    | presence: `true`                                                                |
| `can_be_deleted`      | presence: `true`                                                                |

### Associations

| **association type** | **association name** | **foreign key** | **class name**  | **options**                           |
|----------------------|----------------------|-----------------|-----------------|---------------------------------------|
| `belongs_to`         | dimension            | dimension_id    | Dimension       |                                       |
| `has_many`           | dimension_entities   | role_id         | DimensionEntity | dependent: :restrict_with_exception   |
| `has_many`           | text_permissions     | permissible_id  | TextPermission  | dependent: :destroy, as: :permissible |
| `has_many`           | voice_permissions    | permissible_id  | VoicePermission | dependent: :destroy, as: :permissible |

<a name="dimension_entity"/>

## **`DimensionEntity`**

###### [link to schema](https://github.com/M3L6H/Chaos/wiki/Schema#dimension_entities)

### Validations

| **column name** | **validations**                                                              |
|-----------------|------------------------------------------------------------------------------|
| `nickname`      | presence: `true`, length: `{ in: 5..32 }`, does not include restricted chars |
| `temporary`     | presence: `true`                                                             |
| `banned`        | presence: `true`                                                             |

### Associations

| **association type** | **association name** | **foreign key** | **class name** | **options**    |
|----------------------|----------------------|-----------------|----------------|----------------|
| `belongs_to`         | dimension            | dimension_id    | Dimension      |                |
| `belongs_to`         | entity               | entity_id       | Entity         |                |
| `belongs_to`         | role                 | role_id         | Role           | optional: true |

## **`Realm`**

###### [link to schema](https://github.com/M3L6H/Chaos/wiki/Schema#realms)

### Validations

| **column name** | **validations**                                                                                     |
|-----------------|-----------------------------------------------------------------------------------------------------|
| `name`          | presence: `true`, length: `{ maximum: 128 }`, does not include restricted chars                     |
| `topic`         | presence: `true`, length: `{ maximum: 1024 }`                                                       |
| `slowmode`      | presence: `true`                                                                                    |
| `entity_limit`  | numericality: `{ allow_nil: true, less_than: 100, greater_than: 0, only_integer: true }` |
| `nsfw`          | presence: `true`                                                                                    |
| `type`          | presence: `true`, inclusion: `{ in: %w(text voice) }`                                               |

### Associations

| **association type** | **association name**  | **foreign key** | **class name**     | **options**                           |
|----------------------|-----------------------|-----------------|--------------------|---------------------------------------|
| `belongs_to`         | cluster               | cluster_id      | Cluster            |                                       |
| `has_many`           | text_permissions      | realm_id        | TextPermission     | dependent: :destroy                   |
| `has_many`           | voice_permissions     | realm_id        | VoicePermission    | dependent: :destroy                   |
| `has_many`           | realm_entity_settings | realm_id        | RealmEntitySetting | dependent: :destroy                   |
| `has_many            | missives              | messageable_id  | Missive            | dependent: :destroy, as: :messageable |

<a name="cluster"/>

## **`Cluster`**

###### [link to schema](https://github.com/M3L6H/Chaos/wiki/Schema#clusters)

### Validations

| **column name**   | **validations**                                                                 |
|-------------------|---------------------------------------------------------------------------------|
| `name`            | presence: `true`, length: `{ maximum: 128 }`, does not include restricted chars |
| `private`         | presence: `true`                                                                |
| `permitted_roles` | presence: `true`                                                                |

### Associations

| **association type** | **association name** | **foreign key** | **class name** | **options**         |
|----------------------|----------------------|-----------------|----------------|---------------------|
| `belongs_to`         | dimension            | dimension_id    | Dimension      |                     |
| `has_many`           | realms               | cluster_id      | Realm          | dependent: :destroy |

<a name="text_permission"/>

## **`TextPermission`**

###### [link to schema](https://github.com/M3L6H/Chaos/wiki/Schema#text_permissions)

### Validations

| **column name**    | **validations**  |
|--------------------|------------------|
| `permissible_type` | presence: `true` |

### Associations

| **association type** | **association name** | **foreign key** | **class name**   | **options**       |
|----------------------|----------------------|-----------------|------------------|-------------------|
| `belongs_to`         | realm                | realm_id        | Realm            |                   |
| `belongs_to`         | permissible          | permissible_id  | permissible_type | polymorphic: true |

<a name="voice_permission"/>

## **`VoicePermission`**

###### [link to schema](https://github.com/M3L6H/Chaos/wiki/Schema#voice_permissions)

### Validations

| **column name**    | **validations**  |
|--------------------|------------------|
| `permissible_type` | presence: `true` |

### Associations

| **association type** | **association name** | **foreign key** | **class name**   | **options**       |
|----------------------|----------------------|-----------------|------------------|-------------------|
| `belongs_to`         | realm                | realm_id        | Realm            |                   |
| `belongs_to`         | permissible          | permissible_id  | permissible_type | polymorphic: true |

<a name="missive"/>

## **`Missive`**

###### [link to schema](https://github.com/M3L6H/Chaos/wiki/Schema#missives)

### Validations

| **column name**    | **validations**  |
|--------------------|------------------|
| `messageable_type` | presence: `true` |
| `body`             | presence: `true` |
| `pinned`           | presence: `true` |

### Associations

| **association type** | **association name** | **foreign key** | **class name**   | **options**         |
|----------------------|----------------------|-----------------|------------------|---------------------|
| `belongs_to`         | entity               | entity_id       | Entity           |                     |
| `belongs_to`         | messageable          | messageable_id  | messageable_type | polymorphic: true   |
| `has_many`           | reactions            | missive_id      | Reaction         | dependent: :destroy |

<a name="summons"/>

## **`Summons`**

###### [link to schema](https://github.com/M3L6H/Chaos/wiki/Schema#summonses)

Yes, _summons_ is singular.

### Validations

| **column name** | **validations**                      |
|-----------------|--------------------------------------|
| `url`           | presence: `true`, follows url format |
| `temporary`     | presence: `true`                     |

### Associations

| **association type** | **association name** | **foreign key** | **class name** | **options** |
|----------------------|----------------------|-----------------|----------------|-------------|
| `belongs_to`         | dimension            | dimension_id    | Dimension      |             |

<a name="comrade"/>

## **`Comrade`**

###### [link to schema](https://github.com/M3L6H/Chaos/wiki/Schema#comrades)

### Validations

| **column name** | **validations**  |
|-----------------|------------------|
| `blocked`       | presence: `true` |
| `pending`       | presence: `true` |

### Associations

| **association type** | **association name** | **foreign key** | **class name** | **options** |
|----------------------|----------------------|-----------------|----------------|-------------|
| `belongs_to`         | comrade              | comrade_id      | Entity         |             |
| `belongs_to`         | entity               | entity_id       | Entity         |             |

<a name="privacy_and_safety"/>

## **`PrivacyAndSafety`**

###### [link to schema](https://github.com/M3L6H/Chaos/wiki/Schema#privacy_and_safeties)

### Validations

| **column name**                    | **validations**  |
|------------------------------------|------------------|
| `direct_msgs_from_dimension_mmbrs` | presence: `true` |
| `add_as_friend_everyone`           | presence: `true` |
| `add_as_friend_f_of_f`             | presence: `true` |
| `add_as_friend_server_mmbrs`       | presence: `true` |

### Associations

| **association type** | **association name** | **foreign key** | **class name** | **options** |
|----------------------|----------------------|-----------------|----------------|-------------|
| `belongs_to`         | entity               | entity_id       | Entity         |             |

<a name="app_setting"/>

## **`AppSetting`**

###### [link to schema](https://github.com/M3L6H/Chaos/wiki/Schema#app_settings)

### Validations

| **column name**          | **validations**                                                                             |
|--------------------------|---------------------------------------------------------------------------------------------|
| `voice_input_device`     | presence: `true`                                                                            |
| `voice_output_device`    | presence: `true`                                                                            |
| `input_volume`           | presence: `true`, numericality: `{ greater_than_or_equal_to: 0, less_than_or_equal_to: 1 }` |
| `output_volume`          | presence: `true`, numericality: `{ greater_than_or_equal_to: 0, less_than_or_equal_to: 1 }` |
| `push_to_talk`           | presence: `true`                                                                            |
| `auto_input_sensitivity` | presence: `true`                                                                            |
| `input_sensitivity`      | presence: `true`, numericality: `{ greater_than_or_equal_to: 0, less_than_or_equal_to: 1 }` |
| `video_settings`         | presence: `true`                                                                            |
| `no_mic_audio_warning`   | presence: `true`                                                                            |
| `browser_notifications`  | presence: `true`                                                                            |
| `hide_muted_realms`      | presence: `true`                                                                            |
| `unread_badge`           | presence: `true`                                                                            |
| `display_links`          | presence: `true`                                                                            |
| `display_uploads`        | presence: `true`                                                                            |
| `autoplay_gifs`          | presence: `true`                                                                            |
| `website_preview`        | presence: `true`                                                                            |
| `auto_convert_emjois`    | presence: `true`                                                                            |
| `show_spoiler_content`   | presence: `true`                                                                            |
| `theme`                  | presence: `true`                                                                            |

### Associations

| **association type** | **association name** | **foreign key** | **class name** | **options** |
|----------------------|----------------------|-----------------|----------------|-------------|
| `belongs_to`         | entity               | entity_id       | Entity         |             |

<a name="conversation"/>

## **`Conversation`**

###### [link to schema](https://github.com/M3L6H/Chaos/wiki/Schema#conversations)

### Validations

| **column name** | **validations**  |
|-----------------|------------------|
| `type`          | presence: `true` |

### Associations

| **association type** | **association name** | **foreign key** | **class name**     | **options**         |
|----------------------|----------------------|-----------------|--------------------|---------------------|
| `belongs_to`         | entity               | entity_id       | Entity             |                     |
| `has_many`           | entity_conversations | conversation_id | EntityConversation | dependent: :destroy |

<a name="entity_conversation"/>

## **`EntityConversation`**

###### [link to schema](https://github.com/M3L6H/Chaos/wiki/Schema#entity_conversations)

### Validations

**None**

### Associations

| **association type** | **association name** | **foreign key** | **class name** | **options** |
|----------------------|----------------------|-----------------|----------------|-------------|
| `belongs_to`         | entity               | entity_id       | Entity         |             |
| `belongs_to`         | conversation         | conversation_id | Conversation   |             |

<a name="dimension_setting"/>

## **`DimensionSetting`**

###### [link to schema](https://github.com/M3L6H/Chaos/wiki/Schema#dimension_settings)

### Validations

| **column name**          | **validations**                                                           |
|--------------------------|---------------------------------------------------------------------------|
| `afk_timeout`            | presence: `true`, numericality: `{ greater_than: 0, only_integer: true }` |
| `random_missive_on_join` | presence: `true`                                                          |
| `notify_only_mentions`   | presence: `true`                                                          |

### Associations

| **association type** | **association name**  | **foreign key**          | **class name** | **options**    |
|----------------------|-----------------------|--------------------------|----------------|----------------|
| `belongs_to`         | dimension             | dimension_id             | Dimension      |                |
| `belongs_to`         | afk_realm             | afk_realm_id             | Realm          | optional: true |
| `belongs_to`         | system_missives_realm | system_missives_realm_id | Realm          |                |