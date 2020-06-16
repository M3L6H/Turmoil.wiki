# All the Client-Side Goodness

It's my rails models. What else did you expect?

###### this will be long, so here you go

- [Entity](#entity)

<a name="entity"/>

## **`Entity`**

###### [link to schema](https://github.com/M3L6H/Chaos/wiki/Schema#entities)

### Validations

| **column name**   | **validations**                                                                            |
|-------------------|--------------------------------------------------------------------------------------------|
| `username`        | presence: true, uniqueness: true, length: { in: 5..32 }, does not include restricted chars |
| `email`           | presence: true, uniqueness: true, is valid email                                           |
| `password_digest` | presence: true                                                                             |
| `session_token`   | presence: true, uniqueness: true                                                           |
| `status`          | presence: true, inclusion: { in: %w(online idle do_not_disturb invisible) }                |
| `custom_status`   | length: { maximum: 128 }, does not include restricted chars                                |

### Associations

| **association type** | **association name**      | **foreign key** | **class name**         | **options**                         |
|----------------------|---------------------------|-----------------|------------------------|-------------------------------------|
| `belongs_to`         | voiceable                 | voiceable_id    | voiceable_type         | optional: true                      |
| `belongs_to`         | textable                  | textable_id     | textable_type          | optional: true                      |
| `has_one`            | privacy_and_safety        | entity_id       | PrivacyAndSafety       | dependent: :destroy                 |
| `has_one`            | app_setting               | entity_id       | AppSetting             | dependent: :destroy                 |
| `has_many`           | dimensions                | entity_id       | Dimension              | dependent: :restrict_with_exception |
| `has_many`           | dimension_entities        | entity_id       | DimensionEntity        | dependent: :destroy                 |
| `has_many`           | missives                  | entity_id       | Missive                |                                     |
| `has_many`           | comrades                  | entity_id       | Comrade                | dependent: :destroy                 |
| `has_many`           | comrade_entities          | comrade_id      | Comrade                | dependent: :destroy                 |
| `has_many`           | conversations             | entity_id       | Conversation           | dependent: :destroy                 |
| `has_many`           | entity_conversations      | entity_id       | EntityConversation     | dependent: :destroy                 |
| `has_many`           | dimension_entity_settings | entity_id       | DimensionEntitySetting | dependent: :destroy                 |
| `has_many`           | realm_entity_settings     | entity_id       | RealmEntitySetting     | dependent: :destroy                 |
| `has_many`           | reactions                 | entity_id       | Reaction               |                                     |