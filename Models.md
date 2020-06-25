# All the Client-Side Goodness

It's my rails models. What else did you expect?

###### this will be long, so here you go

- [Being](#being)
- [Dimension](#dimension)
- [Role](#role)
- [DimensionBeing](#dimension_being)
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
- [BeingConversation](#being_conversation)
- [DimensionSetting](#dimension_setting)
- [DimensionBeingSetting](#dimension_being_setting)
- [RealmBeingSetting](#realm_being_setting)
- [Reaction](#reaction)

<a name="being"/>

## **`Being`**

###### [link to controller](https://github.com/M3L6H/Turmoil/wiki/Controllers#beings_controller)

###### [link to schema](https://github.com/M3L6H/Turmoil/wiki/Schema#beings)

### Validations

| **column name**   | **validations**                                                                                  |
|-------------------|--------------------------------------------------------------------------------------------------|
| `username`        | presence: `true`, uniqueness: `true`, length: `{ in: 5..32 }`, does not include restricted chars |
| `email`           | presence: `true`, uniqueness: `true`, is valid email                                             |
| `password_digest` | presence: `true`                                                                                 |
| `session_token`   | presence: `true`, uniqueness: `true`                                                             |
| `status`          | presence: `true`, inclusion: `{ in: %w(online idle do_not_disturb invisible) }`                  |
| `custom_status`   | length: `{ maximum: 128 }`, does not include restricted chars                                    |
| `textable_type`   | inclusion: `{ in: %w(Realm Conversation) }`                                                      |

### Associations

| **association type** | **association name**      | **foreign key** | **class name**         | **options**                           |
|----------------------|---------------------------|-----------------|------------------------|---------------------------------------|
| `belongs_to`         | voiceable                 | voiceable_id    | voiceable_type         | optional: true, polymorphic: true     |
| `belongs_to`         | textable                  | textable_id     | textable_type          | optional: true, polymorphic: true     |
| `has_one`            | privacy_and_safety        | being_id       | PrivacyAndSafety       | dependent: :destroy                   |
| `has_one`            | app_setting               | being_id       | AppSetting             | dependent: :destroy                   |
| `has_many`           | dimensions                | being_id       | Dimension              | dependent: :restrict_with_exception   |
| `has_many`           | dimension_beings        | being_id       | DimensionBeing        | dependent: :destroy                   |
| `has_many`           | text_permissions          | permissible_id  | TextPermission         | dependent: :destroy, as: :permissible |
| `has_many`           | voice_permissions         | permissible_id  | VoicePermission        | dependent: :destroy, as: :permissible |
| `has_many`           | missives                  | being_id       | Missive                | as: :messageable                      |
| `has_many`           | comrades                  | being_id       | Comrade                | dependent: :destroy                   |
| `has_many`           | comrade_beings          | comrade_id      | Comrade                | dependent: :destroy                   |
| `has_many`           | conversations             | being_id       | Conversation           | dependent: :destroy                   |
| `has_many`           | being_conversations      | being_id       | BeingConversation     | dependent: :destroy                   |
| `has_many`           | dimension_being_settings | being_id       | DimensionBeingSetting | dependent: :destroy                   |
| `has_many`           | realm_being_settings     | being_id       | RealmBeingSetting     | dependent: :destroy                   |
| `has_many`           | reactions                 | being_id       | Reaction               |                                       |
| `has_one_attached`   | avatar                    |                 |                        |                                       |

<a name="dimension"/>

## **`Dimension`**

###### [link to controller](https://github.com/M3L6H/Turmoil/wiki/Controllers#dimensions_controller)

###### [link to schema](https://github.com/M3L6H/Turmoil/wiki/Schema#dimensions)

### Validations

| **column name** | **validations**                                                                 |
|-----------------|---------------------------------------------------------------------------------|
| `name`          | presence: `true`, length: `{ maximum: 128 }`, does not include restricted chars |
| `public`        | inclusion: `{ in: [true, false] }`                                              |

### Associations

| **association type** | **association name**      | **foreign key** | **class name**         | **options**         |
|----------------------|---------------------------|-----------------|------------------------|---------------------|
| `belongs_to`         | being                    | being_id       | Being                 |                     |
| `has_one`            | dimension_setting         | dimension_id    | DimensionSetting       | dependent: :destroy |
| `has_many`           | roles                     | dimension_id    | Role                   | dependent: :destroy |
| `has_many`           | dimension_beings        | dimension_id    | DimensionBeing        | dependent: :destroy |
| `has_many`           | clusters                  | dimension_id    | Cluster                | dependent: :destroy |
| `has_many`           | summonses                 | dimension_id    | Summons                | dependent: :destroy |
| `has_many`           | dimension_being_settings | dimension_id    | DimensionBeingSetting | dependent: :destroy |
| `has_one_attached`   | icon                      |                 |                        |                     |

<a name="role"/>

## **`Role`**

###### [link to controller](https://github.com/M3L6H/Turmoil/wiki/Controllers#roles_controller)

[link to schema](https://github.com/M3L6H/Turmoil/wiki/Schema#roles)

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
| `create_summons`      | inclusion: `{ in: [true, false] }`                                              |
| `change_nickname`     | inclusion: `{ in: [true, false] }`                                              |
| `manage_nickname`     | inclusion: `{ in: [true, false] }`                                              |
| `read_see_text_voice` | inclusion: `{ in: [true, false] }`                                              |
| `send_missives`       | inclusion: `{ in: [true, false] }`                                              |
| `manage_missives`     | inclusion: `{ in: [true, false] }`                                              |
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
| `has_many`           | dimension_beings   | role_id         | DimensionBeing | dependent: :restrict_with_exception   |
| `has_many`           | text_permissions     | permissible_id  | TextPermission  | dependent: :destroy, as: :permissible |
| `has_many`           | voice_permissions    | permissible_id  | VoicePermission | dependent: :destroy, as: :permissible |

<a name="dimension_being"/>

## **`DimensionBeing`**

###### [link to controller](https://github.com/M3L6H/Turmoil/wiki/Controllers#dimension_beings_controller)

###### [link to schema](https://github.com/M3L6H/Turmoil/wiki/Schema#dimension_beings)

### Validations

| **column name** | **validations**                                                              |
|-----------------|------------------------------------------------------------------------------|
| `nickname`      | presence: `true`, length: `{ in: 5..32 }`, does not include restricted chars |
| `temporary`     | inclusion: `{ in: [true, false] }`                                           |
| `banned`        | inclusion: `{ in: [true, false] }`                                           |
| `being_id`     | uniqueness: `{ scope: :dimension_id }`                                       |

### Associations

| **association type** | **association name** | **foreign key** | **class name** | **options**    |
|----------------------|----------------------|-----------------|----------------|----------------|
| `belongs_to`         | dimension            | dimension_id    | Dimension      |                |
| `belongs_to`         | being               | being_id       | Being         |                |
| `belongs_to`         | role                 | role_id         | Role           | optional: true |

## **`Realm`**

###### [link to controller](https://github.com/M3L6H/Turmoil/wiki/Controllers#realms_controller)

###### [link to schema](https://github.com/M3L6H/Turmoil/wiki/Schema#realms)

### Validations

| **column name** | **validations**                                                                                     |
|-----------------|-----------------------------------------------------------------------------------------------------|
| `name`          | presence: `true`, length: `{ maximum: 128 }`, does not include restricted chars                     |
| `topic`         | exclusion: { in: [nil] }, length: `{ maximum: 1024 }`                                               |
| `slowmode`      | presence: `true`                                                                                    |
| `being_limit`   | numericality: `{ allow_nil: true, less_than: 100, greater_than: 0, only_integer: true }`            |
| `nsfw`          | inclusion: `{ in: [true, false] }`                                                                  |
| `realm_type`    | presence: `true`, inclusion: `{ in: %w(text voice) }`                                               |
| `next_orderable_type`    | inclusion: `{ in: %w(Realm Cluster), allow_blank: true }`                                               |
| `prev_orderable_type`    | inclusion: `{ in: %w(Realm Cluster), allow_blank: true }`                                               |
| `realm_type`    | presence: `true`, inclusion: `{ in: %w(text voice) }`                                               |

### Associations

| **association type** | **association name**  | **foreign key** | **class name**     | **options**                           |
|----------------------|-----------------------|-----------------|--------------------|---------------------------------------|
| `belongs_to`         | cluster               | cluster_id      | Cluster            | optional: true                        |
| `belongs_to`         | dimension             | dimension_id    | Dimension          |                                       |
| `has_one`            | next                  | prev_orderable_id    | prev_orderable_id_type | as: :orderable                        |
| `has_one`            | prev                  | next_orderable_id    | prev_orderable_id_type | as: :orderable                        |
| `has_many`           | text_permissions      | realm_id        | TextPermission     | dependent: :destroy                   |
| `has_many`           | voice_permissions     | realm_id        | VoicePermission    | dependent: :destroy                   |
| `has_many`           | realm_being_settings | realm_id        | RealmBeingSetting | dependent: :destroy                   |
| `has_many`           | missives              | messageable_id  | Missive            | dependent: :destroy, as: :messageable |

<a name="cluster"/>

## **`Cluster`**

###### [link to controller](https://github.com/M3L6H/Turmoil/wiki/Controllers#clusters_controller)

###### [link to schema](https://github.com/M3L6H/Turmoil/wiki/Schema#clusters)

### Validations

| **column name**   | **validations**                                                                 |
|-------------------|---------------------------------------------------------------------------------|
| `name`            | presence: `true`, length: `{ maximum: 128 }`, does not include restricted chars |
| `private`         | inclusion: `{ in: [true, false] }`                                              |
| `permitted_roles` | presence: `true`                                                                |
| `next_orderable_type`    | inclusion: `{ in: %w(Realm Cluster), allow_blank: true }`                                               |
| `prev_orderable_type`    | inclusion: `{ in: %w(Realm Cluster), allow_blank: true }`                                               |

### Associations

| **association type** | **association name** | **foreign key** | **class name** | **options**         |
|----------------------|----------------------|-----------------|----------------|---------------------|
| `belongs_to`         | dimension            | dimension_id    | Dimension      |                     |
| `has_one`            | next                  | prev_orderable_id    | prev_orderable_id_type | as: :orderable                        |
| `has_one`            | prev                  | next_orderable_id    | prev_orderable_id_type | as: :orderable                        |
| `has_many`           | realms               | cluster_id      | Realm          | dependent: :destroy |

<a name="text_permission"/>

## **`TextPermission`**

###### [link to controller](https://github.com/M3L6H/Turmoil/wiki/Controllers#text_permissions_controller)

###### [link to schema](https://github.com/M3L6H/Turmoil/wiki/Schema#text_permissions)

### Validations

| **column name**    | **validations**                                               |
|--------------------|---------------------------------------------------------------|
| `permissible_type` | presence: `true`, inclusion: `{ in: %w(Role Being) }`        |
| `realm_id`         | uniqueness: `{ scope: [:permissible_id, :permissible_type] }` |

### Associations

| **association type** | **association name** | **foreign key** | **class name**   | **options**       |
|----------------------|----------------------|-----------------|------------------|-------------------|
| `belongs_to`         | realm                | realm_id        | Realm            |                   |
| `belongs_to`         | permissible          | permissible_id  | permissible_type | polymorphic: true |

<a name="voice_permission"/>

## **`VoicePermission`**

###### [link to controller](https://github.com/M3L6H/Turmoil/wiki/Controllers#voice_permissions_controller)

###### [link to schema](https://github.com/M3L6H/Turmoil/wiki/Schema#voice_permissions)

### Validations

| **column name**    | **validations**                                               |
|--------------------|---------------------------------------------------------------|
| `permissible_type` | presence: `true`, inclusion: `{ in: %w(Role Being) }`        |
| `realm_id`         | uniqueness: `{ scope: [:permissible_id, :permissible_type] }` |

### Associations

| **association type** | **association name** | **foreign key** | **class name**   | **options**       |
|----------------------|----------------------|-----------------|------------------|-------------------|
| `belongs_to`         | realm                | realm_id        | Realm            |                   |
| `belongs_to`         | permissible          | permissible_id  | permissible_type | polymorphic: true |

<a name="missive"/>

## **`Missive`**

###### [link to controller](https://github.com/M3L6H/Turmoil/wiki/Controllers#missives_controller)

###### [link to schema](https://github.com/M3L6H/Turmoil/wiki/Schema#missives)

### Validations

| **column name**    | **validations**                                               |
|--------------------|---------------------------------------------------------------|
| `messageable_type` | presence: `true`, inclusion: `{ in: %w(Realm Conversation) }` |
| `body`             | presence: `true`                                              |
| `pinned`           | inclusion: `{ in: [true, false] }`                            |

### Associations

| **association type** | **association name** | **foreign key** | **class name**   | **options**         |
|----------------------|----------------------|-----------------|------------------|---------------------|
| `belongs_to`         | being               | being_id       | Being           |                     |
| `belongs_to`         | messageable          | messageable_id  | messageable_type | polymorphic: true   |
| `has_many`           | reactions            | missive_id      | Reaction         | dependent: :destroy |
| `has_many_attached`  | files                |                 |                  |                     |

<a name="summons"/>

## **`Summons`**

###### [link to controller](https://github.com/M3L6H/Turmoil/wiki/Controllers#summonses_controller)

###### [link to schema](https://github.com/M3L6H/Turmoil/wiki/Schema#summonses)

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

###### [link to controller](https://github.com/M3L6H/Turmoil/wiki/Controllers#comrades_controller)

###### [link to schema](https://github.com/M3L6H/Turmoil/wiki/Schema#comrades)

### Validations

| **column name** | **validations**                     |
|-----------------|-------------------------------------|
| `blocked`       | inclusion: `{ in: [true, false] }`  |
| `pending`       | inclusion: `{ in: [true, false] }`  |
| `comrade_id`    | uniqueness: `{ scope: :being_id }` |

### Associations

| **association type** | **association name** | **foreign key** | **class name** | **options** |
|----------------------|----------------------|-----------------|----------------|-------------|
| `belongs_to`         | comrade              | comrade_id      | Being         |             |
| `belongs_to`         | being               | being_id       | Being         |             |

<a name="privacy_and_safety"/>

## **`PrivacyAndSafety`**

###### [link to controller](https://github.com/M3L6H/Turmoil/wiki/Controllers#privacy_and_safeties_controller)

###### [link to schema](https://github.com/M3L6H/Turmoil/wiki/Schema#privacy_and_safeties)

### Validations

| **column name**                    | **validations**                    |
|------------------------------------|------------------------------------|
| `direct_msgs_from_dimension_mmbrs` | inclusion: `{ in: [true, false] }` |
| `add_as_friend_everyone`           | inclusion: `{ in: [true, false] }` |
| `add_as_friend_f_of_f`             | inclusion: `{ in: [true, false] }` |
| `add_as_friend_server_mmbrs`       | inclusion: `{ in: [true, false] }` |
| `being_id`                        | uniqueness: `true`                 |

### Associations

| **association type** | **association name** | **foreign key** | **class name** | **options** |
|----------------------|----------------------|-----------------|----------------|-------------|
| `belongs_to`         | being               | being_id       | Being         |             |

<a name="app_setting"/>

## **`AppSetting`**

###### [link to controller](https://github.com/M3L6H/Turmoil/wiki/Controllers#app_setting_controller)

###### [link to schema](https://github.com/M3L6H/Turmoil/wiki/Schema#app_settings)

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
| `being_id`              | uniqueness: `true`                                                                          |

### Associations

| **association type** | **association name** | **foreign key** | **class name** | **options** |
|----------------------|----------------------|-----------------|----------------|-------------|
| `belongs_to`         | being               | being_id       | Being         |             |

<a name="conversation"/>

## **`Conversation`**

###### [link to controller](https://github.com/M3L6H/Turmoil/wiki/Controllers#conversations_controller)

###### [link to schema](https://github.com/M3L6H/Turmoil/wiki/Schema#conversations)

### Validations

| **column name** | **validations**  |
|-----------------|------------------|
| `type`          | presence: `true` |

### Associations

| **association type** | **association name** | **foreign key** | **class name**     | **options**         |
|----------------------|----------------------|-----------------|--------------------|---------------------|
| `belongs_to`         | being               | being_id       | Being             |                     |
| `has_many`           | being_conversations | conversation_id | BeingConversation | dependent: :destroy |

<a name="being_conversation"/>

## **`BeingConversation`**

###### [link to controller](https://github.com/M3L6H/Turmoil/wiki/Controllers#being_conversations_controller)

###### [link to schema](https://github.com/M3L6H/Turmoil/wiki/Schema#being_conversations)

### Validations

| **column name** | **validations**                           |
|-----------------|-------------------------------------------|
| `being_id`     | uniqueness: `{ scope: :conversation_id }` |

### Associations

| **association type** | **association name** | **foreign key** | **class name** | **options** |
|----------------------|----------------------|-----------------|----------------|-------------|
| `belongs_to`         | being               | being_id       | Being         |             |
| `belongs_to`         | conversation         | conversation_id | Conversation   |             |

<a name="dimension_setting"/>

## **`DimensionSetting`**

###### [link to controller](https://github.com/M3L6H/Turmoil/wiki/Controllers#dimension_settings_controller)

###### [link to schema](https://github.com/M3L6H/Turmoil/wiki/Schema#dimension_settings)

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

<a name="dimension_being_setting"/>

## **`DimensionBeingSetting`**

###### [link to controller](https://github.com/M3L6H/Turmoil/wiki/Controllers#dimension_being_settings_controller)

###### [link to schema](https://github.com/M3L6H/Turmoil/wiki/Schema#dimension_being_settings)

### Validations

| **column name**                   | **validations**                       |
|-----------------------------------|---------------------------------------|
| `allow_msgs_from_dimension_mmbrs` | inclusion: `{ in: [true, false] }`    |
| `hide_muted_realms`               | inclusion: `{ in: [true, false] }`    |
| `being_id `                      | uniqueness: `{ scope: :dimension_id}` |

### Associations

| **association type** | **association name** | **foreign key** | **class name** | **options** |
|----------------------|----------------------|-----------------|----------------|-------------|
| `belongs_to`         | being               | being_id       | Being         |             |
| `belongs_to`         | dimension            | dimension_id    | Dimension      |             |

<a name="realm_being_setting"/>

## **`RealmBeingSetting`**

###### [link to controller](https://github.com/M3L6H/Turmoil/wiki/Controllers#realm_being_settings_controller)

###### [link to schema](https://github.com/M3L6H/Turmoil/wiki/Schema#realm_being_settings)

### Validations

| **column name** | **validations**                                                                        |
|-----------------|----------------------------------------------------------------------------------------|
| `muted`         | presence: `true`, numericality: `{ greater_than_or_equal_to: -1, only_integer: true }` |
| `being_id`     | uniqueness: `{ scope: :realm_id }`                                                     |

### Associations

| **association type** | **association name** | **foreign key** | **class name** | **options** |
|----------------------|----------------------|-----------------|----------------|-------------|
| `belongs_to`         | being               | being_id       | Being         |             |
| `belongs_to`         | realm                | realm_id        | Realm          |             |

<a name="reaction"/>

## **`Reaction`**

###### [link to controller](https://github.com/M3L6H/Turmoil/wiki/Controllers#reactions_controller)

###### [link to schema](https://github.com/M3L6H/Turmoil/wiki/Schema#reactions)

### Validations

| **column name** | **validations**                      |
|-----------------|--------------------------------------|
| `content`       | presence: `true`                     |
| `being_id`     | uniqueness: `{ scope: :missive_id }` |

### Associations

| **association type** | **association name** | **foreign key** | **class name** | **options** |
|----------------------|----------------------|-----------------|----------------|-------------|
| `belongs_to`         | being               | being_id       | Being         |             |
| `belongs_to`         | missive              | missive_id      | Missive        |             |