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
- [DimensionEntitySetting](#dimension_entity_setting)
- [RealmEntitySetting](#realm_entity_setting)
- [Reaction](#reaction)

<a name="entity"/>

## **`Entity`**

###### [link to controller](https://github.com/M3L6H/Chaos/wiki/Controllers#entities_controller)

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
| `testable_type`   | inclusion: `{ in: %w(Realm Conversation) }`                                                      |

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
| `has_one_attached`   | avatar                    |                 |                        |                                       |

<a name="dimension"/>

## **`Dimension`**

###### [link to controller](https://github.com/M3L6H/Chaos/wiki/Controllers#dimensions_controller)

###### [link to schema](https://github.com/M3L6H/Chaos/wiki/Schema#dimensions)

### Validations

| **column name** | **validations**                                                                 |
|-----------------|---------------------------------------------------------------------------------|
| `name`          | presence: `true`, length: `{ maximum: 128 }`, does not include restricted chars |
| `public`        | inclusion: `{ in: [true, false] }`                                              |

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
| `has_one_attached`   | icon                      |                 |                        |                     |

<a name="role"/>

## **`Role`**

###### [link to controller](https://github.com/M3L6H/Chaos/wiki/Controllers#roles_controller)

[link to schema](https://github.com/M3L6H/Chaos/wiki/Schema#roles)

### Validations

| **column name**       | **validations**                                                                 |
|-----------------------|---------------------------------------------------------------------------------|
| `name`                | presence: `true`, length: `{ maximum: 128 }`, does not include restricted chars |
| `administrator`       | inclusion: `{ in: [true, false] }`                                              |
| `manage_dimension`    | inclusion: `{ in: [true, false] }`                                              |
| `manage_roles`        | inclusion: `{ in: [true, false] }`                                              |
| `manage_realms`       | inclusion: `{ in: [true, false] }`                                              |
| `kick_members`        | inclusion: `{ in: [true, false] }`                                              |
| `ban_members`         | inclusion: `{ in: [true, false] }`                                              |
| `create_invite`       | inclusion: `{ in: [true, false] }`                                              |
| `change_nickname`     | inclusion: `{ in: [true, false] }`                                              |
| `manage_nickname`     | inclusion: `{ in: [true, false] }`                                              |
| `read_see_text_voice` | inclusion: `{ in: [true, false] }`                                              |
| `send_messages`       | inclusion: `{ in: [true, false] }`                                              |
| `manage_messages`     | inclusion: `{ in: [true, false] }`                                              |
| `embed_links`         | inclusion: `{ in: [true, false] }`                                              |
| `attach_files`        | inclusion: `{ in: [true, false] }`                                              |
| `all_mentions`        | inclusion: `{ in: [true, false] }`                                              |
| `voice_connect`       | inclusion: `{ in: [true, false] }`                                              |
| `speak`               | inclusion: `{ in: [true, false] }`                                              |
| `mute_members`        | inclusion: `{ in: [true, false] }`                                              |
| `deafen_members`      | inclusion: `{ in: [true, false] }`                                              |
| `move_members`        | inclusion: `{ in: [true, false] }`                                              |
| `move_members`        | inclusion: `{ in: [true, false] }`                                              |
| `priority_speaker`    | inclusion: `{ in: [true, false] }`                                              |
| `can_be_deleted`      | inclusion: `{ in: [true, false] }`                                              |

### Associations

| **association type** | **association name** | **foreign key** | **class name**  | **options**                           |
|----------------------|----------------------|-----------------|-----------------|---------------------------------------|
| `belongs_to`         | dimension            | dimension_id    | Dimension       |                                       |
| `has_many`           | dimension_entities   | role_id         | DimensionEntity | dependent: :restrict_with_exception   |
| `has_many`           | text_permissions     | permissible_id  | TextPermission  | dependent: :destroy, as: :permissible |
| `has_many`           | voice_permissions    | permissible_id  | VoicePermission | dependent: :destroy, as: :permissible |

<a name="dimension_entity"/>

## **`DimensionEntity`**

###### [link to controller](https://github.com/M3L6H/Chaos/wiki/Controllers#dimension_entities_controller)

###### [link to schema](https://github.com/M3L6H/Chaos/wiki/Schema#dimension_entities)

### Validations

| **column name** | **validations**                                                              |
|-----------------|------------------------------------------------------------------------------|
| `nickname`      | presence: `true`, length: `{ in: 5..32 }`, does not include restricted chars |
| `temporary`     | inclusion: `{ in: [true, false] }`                                           |
| `banned`        | inclusion: `{ in: [true, false] }`                                           |
| `entity_id`     | uniqueness: `{ scope: :dimension_id }`                                       |

### Associations

| **association type** | **association name** | **foreign key** | **class name** | **options**    |
|----------------------|----------------------|-----------------|----------------|----------------|
| `belongs_to`         | dimension            | dimension_id    | Dimension      |                |
| `belongs_to`         | entity               | entity_id       | Entity         |                |
| `belongs_to`         | role                 | role_id         | Role           | optional: true |

## **`Realm`**

###### [link to controller](https://github.com/M3L6H/Chaos/wiki/Controllers#realms_controller)

###### [link to schema](https://github.com/M3L6H/Chaos/wiki/Schema#realms)

### Validations

| **column name** | **validations**                                                                                     |
|-----------------|-----------------------------------------------------------------------------------------------------|
| `name`          | presence: `true`, length: `{ maximum: 128 }`, does not include restricted chars                     |
| `topic`         | presence: `true`, length: `{ maximum: 1024 }`                                                       |
| `slowmode`      | presence: `true`                                                                                    |
| `entity_limit`  | numericality: `{ allow_nil: true, less_than: 100, greater_than: 0, only_integer: true }`            |
| `nsfw`          | inclusion: `{ in: [true, false] }`                                                                  |
| `type`          | presence: `true`, inclusion: `{ in: %w(text voice) }`                                               |

### Associations

| **association type** | **association name**  | **foreign key** | **class name**     | **options**                           |
|----------------------|-----------------------|-----------------|--------------------|---------------------------------------|
| `belongs_to`         | cluster               | cluster_id      | Cluster            |                                       |
| `has_many`           | text_permissions      | realm_id        | TextPermission     | dependent: :destroy                   |
| `has_many`           | voice_permissions     | realm_id        | VoicePermission    | dependent: :destroy                   |
| `has_many`           | realm_entity_settings | realm_id        | RealmEntitySetting | dependent: :destroy                   |
| `has_many`           | missives              | messageable_id  | Missive            | dependent: :destroy, as: :messageable |

<a name="cluster"/>

## **`Cluster`**

###### [link to controller](https://github.com/M3L6H/Chaos/wiki/Controllers#clusters_controller)

###### [link to schema](https://github.com/M3L6H/Chaos/wiki/Schema#clusters)

### Validations

| **column name**   | **validations**                                                                 |
|-------------------|---------------------------------------------------------------------------------|
| `name`            | presence: `true`, length: `{ maximum: 128 }`, does not include restricted chars |
| `private`         | inclusion: `{ in: [true, false] }`                                              |
| `permitted_roles` | presence: `true`                                                                |

### Associations

| **association type** | **association name** | **foreign key** | **class name** | **options**         |
|----------------------|----------------------|-----------------|----------------|---------------------|
| `belongs_to`         | dimension            | dimension_id    | Dimension      |                     |
| `has_many`           | realms               | cluster_id      | Realm          | dependent: :destroy |

<a name="text_permission"/>

## **`TextPermission`**

###### [link to controller](https://github.com/M3L6H/Chaos/wiki/Controllers#text_permissions_controller)

###### [link to schema](https://github.com/M3L6H/Chaos/wiki/Schema#text_permissions)

### Validations

| **column name**    | **validations**                                               |
|--------------------|---------------------------------------------------------------|
| `permissible_type` | presence: `true`, inclusion: `{ in: %w(Role Entity) }`        |
| `realm_id`         | uniqueness: `{ scope: [:permissible_id, :permissible_type] }` |

### Associations

| **association type** | **association name** | **foreign key** | **class name**   | **options**       |
|----------------------|----------------------|-----------------|------------------|-------------------|
| `belongs_to`         | realm                | realm_id        | Realm            |                   |
| `belongs_to`         | permissible          | permissible_id  | permissible_type | polymorphic: true |

<a name="voice_permission"/>

## **`VoicePermission`**

###### [link to controller](https://github.com/M3L6H/Chaos/wiki/Controllers#voice_permissions_controller)

###### [link to schema](https://github.com/M3L6H/Chaos/wiki/Schema#voice_permissions)

### Validations

| **column name**    | **validations**                                               |
|--------------------|---------------------------------------------------------------|
| `permissible_type` | presence: `true`, inclusion: `{ in: %w(Role Entity) }`        |
| `realm_id`         | uniqueness: `{ scope: [:permissible_id, :permissible_type] }` |

### Associations

| **association type** | **association name** | **foreign key** | **class name**   | **options**       |
|----------------------|----------------------|-----------------|------------------|-------------------|
| `belongs_to`         | realm                | realm_id        | Realm            |                   |
| `belongs_to`         | permissible          | permissible_id  | permissible_type | polymorphic: true |

<a name="missive"/>

## **`Missive`**

###### [link to controller](https://github.com/M3L6H/Chaos/wiki/Controllers#missives_controller)

###### [link to schema](https://github.com/M3L6H/Chaos/wiki/Schema#missives)

### Validations

| **column name**    | **validations**                                               |
|--------------------|---------------------------------------------------------------|
| `messageable_type` | presence: `true`, inclusion: `{ in: %w(Realm Conversation) }` |
| `body`             | presence: `true`                                              |
| `pinned`           | inclusion: `{ in: [true, false] }`                            |

### Associations

| **association type** | **association name** | **foreign key** | **class name**   | **options**         |
|----------------------|----------------------|-----------------|------------------|---------------------|
| `belongs_to`         | entity               | entity_id       | Entity           |                     |
| `belongs_to`         | messageable          | messageable_id  | messageable_type | polymorphic: true   |
| `has_many`           | reactions            | missive_id      | Reaction         | dependent: :destroy |
| `has_many_attached`  | files                |                 |                  |                     |

<a name="summons"/>

## **`Summons`**

###### [link to controller](https://github.com/M3L6H/Chaos/wiki/Controllers#summonses_controller)

###### [link to schema](https://github.com/M3L6H/Chaos/wiki/Schema#summonses)

Yes, _summons_ is singular.

### Validations

| **column name** | **validations**                                          |
|-----------------|----------------------------------------------------------|
| `url`           | presence: `true`, uniqueness: `true`, follows url format |
| `temporary`     | inclusion: `{ in: [true, false] }`                       |

### Associations

| **association type** | **association name** | **foreign key** | **class name** | **options** |
|----------------------|----------------------|-----------------|----------------|-------------|
| `belongs_to`         | dimension            | dimension_id    | Dimension      |             |

<a name="comrade"/>

## **`Comrade`**

###### [link to controller](https://github.com/M3L6H/Chaos/wiki/Controllers#comrades_controller)

###### [link to schema](https://github.com/M3L6H/Chaos/wiki/Schema#comrades)

### Validations

| **column name** | **validations**                     |
|-----------------|-------------------------------------|
| `blocked`       | inclusion: `{ in: [true, false] }`  |
| `pending`       | inclusion: `{ in: [true, false] }`  |
| `comrade_id`    | uniqueness: `{ scope: :entity_id }` |

### Associations

| **association type** | **association name** | **foreign key** | **class name** | **options** |
|----------------------|----------------------|-----------------|----------------|-------------|
| `belongs_to`         | comrade              | comrade_id      | Entity         |             |
| `belongs_to`         | entity               | entity_id       | Entity         |             |

<a name="privacy_and_safety"/>

## **`PrivacyAndSafety`**

###### [link to controller](https://github.com/M3L6H/Chaos/wiki/Controllers#privacy_and_safeties_controller)

###### [link to schema](https://github.com/M3L6H/Chaos/wiki/Schema#privacy_and_safeties)

### Validations

| **column name**                    | **validations**                    |
|------------------------------------|------------------------------------|
| `direct_msgs_from_dimension_mmbrs` | inclusion: `{ in: [true, false] }` |
| `add_as_friend_everyone`           | inclusion: `{ in: [true, false] }` |
| `add_as_friend_f_of_f`             | inclusion: `{ in: [true, false] }` |
| `add_as_friend_server_mmbrs`       | inclusion: `{ in: [true, false] }` |
| `entity_id`                        | uniqueness: `true`                 |

### Associations

| **association type** | **association name** | **foreign key** | **class name** | **options** |
|----------------------|----------------------|-----------------|----------------|-------------|
| `belongs_to`         | entity               | entity_id       | Entity         |             |

<a name="app_setting"/>

## **`AppSetting`**

###### [link to controller](https://github.com/M3L6H/Chaos/wiki/Controllers#app_setting_controller)

###### [link to schema](https://github.com/M3L6H/Chaos/wiki/Schema#app_settings)

### Validations

| **column name**          | **validations**                                                                             |
|--------------------------|---------------------------------------------------------------------------------------------|
| `voice_input_device`     | presence: `true`                                                                            |
| `voice_output_device`    | presence: `true`                                                                            |
| `input_volume`           | presence: `true`, numericality: `{ greater_than_or_equal_to: 0, less_than_or_equal_to: 1 }` |
| `output_volume`          | presence: `true`, numericality: `{ greater_than_or_equal_to: 0, less_than_or_equal_to: 1 }` |
| `push_to_talk`           | inclusion: `{ in: [true, false] }`                                                          |
| `auto_input_sensitivity` | inclusion: `{ in: [true, false] }`                                                          |
| `input_sensitivity`      | presence: `true`, numericality: `{ greater_than_or_equal_to: 0, less_than_or_equal_to: 1 }` |
| `video_settings`         | presence: `true`                                                                            |
| `no_mic_audio_warning`   | inclusion: `{ in: [true, false] }`                                                          |
| `browser_notifications`  | inclusion: `{ in: [true, false] }`                                                          |
| `hide_muted_realms`      | inclusion: `{ in: [true, false] }`                                                          |
| `unread_badge`           | inclusion: `{ in: [true, false] }`                                                          |
| `display_links`          | inclusion: `{ in: [true, false] }`                                                          |
| `display_uploads`        | inclusion: `{ in: [true, false] }`                                                          |
| `autoplay_gifs`          | inclusion: `{ in: [true, false] }`                                                          |
| `website_preview`        | inclusion: `{ in: [true, false] }`                                                          |
| `auto_convert_emjois`    | inclusion: `{ in: [true, false] }`                                                          |
| `show_spoiler_content`   | presence: `true`                                                                            |
| `theme`                  | presence: `true`                                                                            |
| `entity_id`              | uniqueness: `true`                                                                          |

### Associations

| **association type** | **association name** | **foreign key** | **class name** | **options** |
|----------------------|----------------------|-----------------|----------------|-------------|
| `belongs_to`         | entity               | entity_id       | Entity         |             |

<a name="conversation"/>

## **`Conversation`**

###### [link to controller](https://github.com/M3L6H/Chaos/wiki/Controllers#conversations_controller)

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

###### [link to controller](https://github.com/M3L6H/Chaos/wiki/Controllers#entity_conversations_controller)

###### [link to schema](https://github.com/M3L6H/Chaos/wiki/Schema#entity_conversations)

### Validations

| **column name** | **validations**                           |
|-----------------|-------------------------------------------|
| `entity_id`     | uniqueness: `{ scope: :conversation_id }` |

### Associations

| **association type** | **association name** | **foreign key** | **class name** | **options** |
|----------------------|----------------------|-----------------|----------------|-------------|
| `belongs_to`         | entity               | entity_id       | Entity         |             |
| `belongs_to`         | conversation         | conversation_id | Conversation   |             |

<a name="dimension_setting"/>

## **`DimensionSetting`**

###### [link to controller](https://github.com/M3L6H/Chaos/wiki/Controllers#dimension_settings_controller)

###### [link to schema](https://github.com/M3L6H/Chaos/wiki/Schema#dimension_settings)

### Validations

| **column name**            | **validations**                                                           |
|----------------------------|---------------------------------------------------------------------------|
| `afk_timeout`              | presence: `true`, numericality: `{ greater_than: 0, only_integer: true }` |
| `random_missive_on_join`   | inclusion: `{ in: [true, false] }`                                        |
| `notify_only_mentions`     | inclusion: `{ in: [true, false] }`                                        |
| `dimension_id`             | uniqueness: `true`                                                        |
| `afk_realm_id`             | uniqueness: `true`                                                        |
| `system_missives_realm_id` | uniqueness: `true`                                                        |

### Associations

| **association type** | **association name**  | **foreign key**          | **class name** | **options**    |
|----------------------|-----------------------|--------------------------|----------------|----------------|
| `belongs_to`         | dimension             | dimension_id             | Dimension      |                |
| `belongs_to`         | afk_realm             | afk_realm_id             | Realm          | optional: true |
| `belongs_to`         | system_missives_realm | system_missives_realm_id | Realm          |                |

<a name="dimension_entity_setting"/>

## **`DimensionEntitySetting`**

###### [link to controller](https://github.com/M3L6H/Chaos/wiki/Controllers#dimension_entity_settings_controller)

###### [link to schema](https://github.com/M3L6H/Chaos/wiki/Schema#dimension_entity_settings)

### Validations

| **column name**                   | **validations**                       |
|-----------------------------------|---------------------------------------|
| `allow_msgs_from_dimension_mmbrs` | inclusion: `{ in: [true, false] }`    |
| `hide_muted_realms`               | inclusion: `{ in: [true, false] }`    |
| `entity_id `                      | uniqueness: `{ scope: :dimension_id}` |

### Associations

| **association type** | **association name** | **foreign key** | **class name** | **options** |
|----------------------|----------------------|-----------------|----------------|-------------|
| `belongs_to`         | entity               | entity_id       | Entity         |             |
| `belongs_to`         | dimension            | dimension_id    | Dimension      |             |

<a name="realm_entity_setting"/>

## **`RealmEntitySetting`**

###### [link to controller](https://github.com/M3L6H/Chaos/wiki/Controllers#realm_entity_settings_controller)

###### [link to schema](https://github.com/M3L6H/Chaos/wiki/Schema#realm_entity_settings)

### Validations

| **column name** | **validations**                                                                        |
|-----------------|----------------------------------------------------------------------------------------|
| `muted`         | presence: `true`, numericality: `{ greater_than_or_equal_to: -1, only_integer: true }` |
| `entity_id`     | uniqueness: `{ scope: :realm_id }`                                                     |

### Associations

| **association type** | **association name** | **foreign key** | **class name** | **options** |
|----------------------|----------------------|-----------------|----------------|-------------|
| `belongs_to`         | entity               | entity_id       | Entity         |             |
| `belongs_to`         | realm                | realm_id        | Realm          |             |

<a name="reaction"/>

## **`Reaction`**

###### [link to controller](https://github.com/M3L6H/Chaos/wiki/Controllers#reactions_controller)

###### [link to schema](https://github.com/M3L6H/Chaos/wiki/Schema#reactions)

### Validations

| **column name** | **validations**                      |
|-----------------|--------------------------------------|
| `content`       | presence: `true`                     |
| `entity_id`     | uniqueness: `{ scope: :missive_id }` |

### Associations

| **association type** | **association name** | **foreign key** | **class name** | **options** |
|----------------------|----------------------|-----------------|----------------|-------------|
| `belongs_to`         | entity               | entity_id       | Entity         |             |
| `belongs_to`         | missive              | missive_id      | Missive        |             |