# Only a fool would try to control chaos...

Yeah, they're rails controllers.

###### [Quintus Valerius Soranus was the first to do this](https://en.wikipedia.org/wiki/Table_of_contents)

- [EntitiesController](#entities_controller)
- [SessionsController](#sessions_controller)
- [DimensionsController](#dimensions_controller)
- [RolesController](#roles_controller)
- [DimensionEntitiesController](#dimension_entities_controller)
- [RealmsController](#realms_controller)
- [ClustersController](#clusters_controller)
- [TextPermissionsController](#text_permissions_controller)
- [VoicePermissionsController](#voice_permissions_controller)
- [MissivesController](#missives_controller)
- [SummonsesController](#summonses_controller)
- [ComradesController](#comrades_controller)
- [PrivacyAndSafetiesController](#privacy_and_safeties_controller)
- [AppSettingsController](#app_setting_controller)
- [ConversationsController](#conversations_controller)
- [EntityConversationsController](#entity_conversations_controller)
- [DimensionSettingsController](#dimension_settings_controller)
- [DimensionEntitySettingsController](#dimension_entity_settings_controller)
- [RealmEntitySettingsController](#realm_entity_settings_controller)
- [ReactionsController](#reactions_controller)

<a name="entities_controller"/>

## **`Api::EntitiesController`**

###### [link to model](https://github.com/M3L6H/Chaos/wiki/Models#entity)

###### [link to schema](https://github.com/M3L6H/Chaos/wiki/Schema#entities)

| **action name** | **route**         | **HTTP verb** | **view name**                            |
|-----------------|-------------------|---------------|------------------------------------------|
| `index`         | /api/entities     | GET           | views/api/entities/index.json.jbuilder   |
| `show`          | /api/entities/:id | GET           | views/api/entities/show.json.jbuilder    |
| `create`        | /api/entities     | POST          | views/api/entities/create.json.jbuilder  |
| `destroy`       | /api/entities/:id | DELETE        | views/api/entities/destroy.json.jbuilder |
| `update`        | /api/entities/:id | PUT/PATCH     | views/api/entities/update.json.jbuilder  |

### Notes

The `index` route will act as a search route (accepting query parameters).

<a name="sessions_controller"/>

## **`Api::SessionsController`**

| **action name** | **route**    | **HTTP verb** | **view name**                           |
|-----------------|--------------|---------------|-----------------------------------------|
| `create`        | /api/session | POST          | views/api/session/create.json.jbuilder  |
| `destroy`       | /api/session | DELETE        | views/api/session/destroy.json.jbuilder |

### Notes

Just your run-of-the-mill sessions controller.

<a name="dimensions_controller"/>

## **`API::DimensionsController`**

###### [link to model](https://github.com/M3L6H/Chaos/wiki/Models#dimension)

###### [link to schema](https://github.com/M3L6H/Chaos/wiki/Schema#dimensions)

| **action name** | **route**           | **HTTP verb** | **view name**                              |
|-----------------|---------------------|---------------|--------------------------------------------|
| `index`         | /api/dimensions     | GET           | views/api/dimensions/index.json.jbuilder   |
| `show`          | /api/dimensions/:id | GET           | views/api/dimensions/show.json.jbuilder    |
| `create`        | /api/dimensions     | POST          | views/api/dimensions/create.json.jbuilder  |
| `destroy`       | /api/dimensions/:id | DELETE        | views/api/dimensions/destroy.json.jbuilder |
| `update`        | /api/dimensions/:id | PUT/PATCH     | views/api/dimensions/update.json.jbuilder  |

### Notes

The `index` route will double as a search route (accepting query parameters) and list public dimensions.

<a name="roles_controller"/>

## **`Api::RolesController`**

###### [link to model](https://github.com/M3L6H/Chaos/wiki/Models#role)

###### [link to schema](https://github.com/M3L6H/Chaos/wiki/Schema#roles)

| **action name** | **route**      | **HTTP verb** | **view name**                         |
|-----------------|----------------|---------------|---------------------------------------|
| `index`         | /api/roles     | GET           | views/api/roles/index.json.jbuilder   |
| `show`          | /api/roles/:id | GET           | views/api/roles/show.json.jbuilder    |
| `create`        | /api/roles     | POST          | views/api/roles/create.json.jbuilder  |
| `destroy`       | /api/roles/:id | DELETE        | views/api/roles/destroy.json.jbuilder |
| `update`        | /api/roles/:id | PUT/PATCH     | views/api/roles/update.json.jbuilder  |

### Notes

The index route is needed to get the list of roles for displaying in the dimension settings menu.

<a name="dimension_entities_controller" />

## **`Api::DimensionEntitiesController`**

###### [link to model](https://github.com/M3L6H/Chaos/wiki/Models#dimension_entity)

###### [link to schema](https://github.com/M3L6H/Chaos/wiki/Schema#dimension_entities)

| **action name**   | **route**                                       | **HTTP verb** | **view name**                                      |
|-------------------|-------------------------------------------------|---------------|----------------------------------------------------|
| `dimension_index` | /api/dimension/:dimension_id/dimension_entities | GET           | views/api/dimension_entities/index.json.jbuilder   |
| `entity_index`    | /api/entities/:entity_id/dimension_entities     | GET           | views/api/dimension_entities/index.json.jbuilder   |
| `show`            | /api/dimension_entities/:id                     | GET           | views/api/dimension_entities/show.json.jbuilder    |
| `create`          | /api/dimension_entities                         | POST          | views/api/dimension_entities/create.json.jbuilder  |
| `destroy`         | /api/dimension_entities/:id                     | DELETE        | views/api/dimension_entities/destroy.json.jbuilder |
| `update`          | /api/dimension_entities/:id                     | PUT/PATCH     | views/api/dimension_entities/update.json.jbuilder  |

### Notes

We are only ever interested in the DimensionEntities for a particular entity or dimension, so it doesn't make sense to have a general index route.

<a name="realms_controller"/>

## **`Api::RealmsController`**

###### [link to model](https://github.com/M3L6H/Chaos/wiki/Models#realm)

###### [link to schema](https://github.com/M3L6H/Chaos/wiki/Schema#realms)

| **action name** | **route**                        | **HTTP verb** | **view name**                          |
|-----------------|----------------------------------|---------------|----------------------------------------|
| `index`         | /api/clusters/:cluster_id/realms | GET           | views/api/realms/index.json.jbuilder   |
| `show`          | /api/realms/:id                  | GET           | views/api/realms/show.json.jbuilder    |
| `create`        | /api/realms                      | POST          | views/api/realms/create.json.jbuilder  |
| `destroy`       | /api/realms/:id                  | DELETE        | views/api/realms/destroy.json.jbuilder |
| `update`        | /api/realms/:id                  | PUT/PATCH     | views/api/realms/update.json.jbuilder  |

### Notes

Again, we don't need a general index route.

<a name="clusters_controller"/>

## **`Api::ClustersController`**

###### [link to model](https://github.com/M3L6H/Chaos/wiki/Models#cluster)

###### [link to schema](https://github.com/M3L6H/Chaos/wiki/Schema#clusters)

| **action name** | **route**                              | **HTTP verb** | **view name**                            |
|-----------------|----------------------------------------|---------------|------------------------------------------|
| `index`         | /api/dimensions/:dimension_id/clusters | GET           | views/api/clusters/index.json.jbuilder   |
| `show`          | /api/clusters/:id                      | GET           | views/api/clusters/show.json.jbuilder    |
| `create`        | /api/clusters                          | POST          | views/api/clusters/create.json.jbuilder  |
| `destroy`       | /api/clusters/:id                      | DELETE        | views/api/clusters/destroy.json.jbuilder |
| `update`        | /api/clusters/:id                      | PUT/PATCH     | views/api/clusters/update.json.jbuilder  |

### Notes

Who needs general index routes anyway?

<a name="text_permissions_controller"/>

## **`Api::TextPermissionsController`**

###### [link to model](https://github.com/M3L6H/Chaos/wiki/Models#text_permission)

###### [link to schema](https://github.com/M3L6H/Chaos/wiki/Schema#text_permissions)

| **action name** | **route**                              | **HTTP verb** | **view name**                                    |
|-----------------|----------------------------------------|---------------|--------------------------------------------------|
| `index`         | /api/realms/:realm_id/text_permissions | GET           | views/api/text_permissions/index.json.jbuilder   |
| `show`          | /api/text_permissions/:id              | GET           | views/api/text_permissions/show.json.jbuilder    |
| `create`        | /api/text_permissions                  | POST          | views/api/text_permissions/create.json.jbuilder  |
| `destroy`       | /api/text_permissions/:id              | DELETE        | views/api/text_permissions/destroy.json.jbuilder |
| `update`        | /api/text_permissions/:id              | PUT/PATCH     | views/api/text_permissions/update.json.jbuilder  |

### Notes

Although text permissions is a join table between realms and permissibles, we only ever need to see all the permissions for a realm and not the other way around; thus we omit the alternate index route.

<a name="text_permissions_controller"/>

## **`Api::VoicePermissionsController`**

###### [link to model](https://github.com/M3L6H/Chaos/wiki/Models#voice_permission)

###### [link to schema](https://github.com/M3L6H/Chaos/wiki/Schema#voice_permissions)

| **action name** | **route**                               | **HTTP verb** | **view name**                                     |
|-----------------|-----------------------------------------|---------------|---------------------------------------------------|
| `index`         | /api/realms/:realm_id/voice_permissions | GET           | views/api/voice_permissions/index.json.jbuilder   |
| `show`          | /api/voice_permissions/:id              | GET           | views/api/voice_permissions/show.json.jbuilder    |
| `create`        | /api/voice_permissions                  | POST          | views/api/voice_permissions/create.json.jbuilder  |
| `destroy`       | /api/voice_permissions/:id              | DELETE        | views/api/voice_permissions/destroy.json.jbuilder |
| `update`        | /api/voice_permissions/:id              | PUT/PATCH     | views/api/voice_permissions/update.json.jbuilder  |

### Notes

See the previous notes.

<a name="missives_controller"/>

## **`Api:MissivesController`**

###### [link to model](https://github.com/M3L6H/Chaos/wiki/Models#missive)

###### [link to schema](https://github.com/M3L6H/Chaos/wiki/Schema#missives)

| **action name**      | **route**                                    | **HTTP verb** | **view name**                            |
|----------------------|----------------------------------------------|---------------|------------------------------------------|
| `realm_index`        | /api/realms/:realm_id/missives               | GET           | views/api/missives/index.json.jbuilder   |
| `conversation_index` | /api/conversations/:conversation_id/missives | GET           | views/api/missives/index.json.jbuilder   |
| `show`               | /api/missives/:id                            | GET           | views/api/missives/show.json.jbuilder    |
| `create`             | /api/missives                                | POST          | views/api/missives/create.json.jbuilder  |
| `update`             | /api/missives/:id                            | PUT/PATCH     | views/api/missives/update.json.jbuilder  |

### Notes

The index routes will need pagination.

<a name="summonses_controller"/>

## **`Api::SummonsesController`**

###### [link to model](https://github.com/M3L6H/Chaos/wiki/Models#summons)

###### [link to schema](https://github.com/M3L6H/Chaos/wiki/Schema#summonses)

| **action name** | **route**          | **HTTP verb** | **view name**                             |
|-----------------|--------------------|---------------|-------------------------------------------|
| `create`        | /api/summonses     | POST          | views/api/summonses/create.json.jbuilder  |
| `destroy`       | /api/summonses/:id | DELETE        | views/api/summonses/destroy.json.jbuilder |
| `update`        | /api/summonses/:id | PUT/PATCH     | views/api/summonses/update.json.jbuilder  |

### Notes

We don't bother display a list of summons links to the user. We also don't need a show action, since when a user is interacting with a summons, they will either be creating, updating, or deleting it.

<a name="comrades_controller"/>

## **`Api::ComradesController`**

###### [link to model](https://github.com/M3L6H/Chaos/wiki/Models#comrade)

###### [link to schema](https://github.com/M3L6H/Chaos/wiki/Schema#comrades)

| **action name** | **route**                         | **HTTP verb** | **view name**                            |
|-----------------|-----------------------------------|---------------|------------------------------------------|
| `index`         | /api/entities/:entity_id/comrades | GET           | views/api/comrades/index.json.jbuilder   |
| `create`        | /api/comrades                     | POST          | views/api/comrades/create.json.jbuilder  |
| `destroy`       | /api/comrades/:id                 | DELETE        | views/api/comrades/destroy.json.jbuilder |
| `update`        | /api/comrades/:id                 | PUT/PATCH     | views/api/comrades/update.json.jbuilder  |

### Notes

We don't need a show action because we're only ever concerned with a comrades list.

<a name="privacy_and_safeties_controller"/>

## **`Api::PrivacyAndSafetiesController`**

###### [link to model](https://github.com/M3L6H/Chaos/wiki/Models#privacy_and_safety)

###### [link to schema](https://github.com/M3L6H/Chaos/wiki/Schema#privacy_and_safeties)

| **action name** | **route**               | **HTTP verb** | **view name**                                      |
|-----------------|-------------------------|---------------|----------------------------------------------------|
| `show`          | /api/privacy_and_safety | GET           | views/api/privacy_and_safety/show.json.jbuilder    |
| `create`        | /api/privacy_and_safety | POST          | views/api/privacy_and_safety/create.json.jbuilder  |
| `destroy`       | /api/privacy_and_safety | DELETE        | views/api/privacy_and_safety/destroy.json.jbuilder |
| `update`        | /api/privacy_and_safety | PUT/PATCH     | views/api/privacy_and_safety/update.json.jbuilder  |

### Notes

Because each entity only has one privacy and safety setting and entities cannot interact with other entity's privacy and safety, we can make it a singular resource.

## **`AppSettingController`**

###### [link to model](https://github.com/M3L6H/Chaos/wiki/Models#app_setting)

###### [link to schema](https://github.com/M3L6H/Chaos/wiki/Schema#app_settings)

| **action name** | **route**        | **HTTP verb** | **view name**                               |
|-----------------|------------------|---------------|---------------------------------------------|
| `show`          | /api/app_setting | GET           | views/api/app_setting/show.json.jbuilder    |
| `create`        | /api/app_setting | POST          | views/api/app_setting/create.json.jbuilder  |
| `destroy`       | /api/app_setting | DELETE        | views/api/app_setting/destroy.json.jbuilder |
| `update`        | /api/app_setting | PUT/PATCH     | views/api/app_setting/update.json.jbuilder  |

### Notes

App settings are also a singular resource for the same reasons as outlined above.

<a name="conversations_controller"/>

## **`Api::ConversationsController`**

###### [link to model](https://github.com/M3L6H/Chaos/wiki/Models#conversation)

###### [link to schema](https://github.com/M3L6H/Chaos/wiki/Schema#conversations)

| **action name** | **route**              | **HTTP verb** | **view name**                                 |
|-----------------|------------------------|---------------|-----------------------------------------------|
| `index`         | /api/conversations     | GET           | views/api/conversations/index.json.jbuilder   |
| `show`          | /api/conversations/:id | GET           | views/api/conversations/show.json.jbuilder    |
| `create`        | /api/conversations     | POST          | views/api/conversations/create.json.jbuilder  |
| `destroy`       | /api/conversations/:id | DELETE        | views/api/conversations/destroy.json.jbuilder |

### Notes

We only ever are interested in conversations of the current entity, so although it doesn't look like it, our index route is not retrieving all the conversations from the database.

We also never update a conversation, thus the lack of an update action.

<a name="entity_conversations_controller"/>

## **`Api::EntityConversationsController`**

###### [link to model](https://github.com/M3L6H/Chaos/wiki/Models#entity_conversation)

###### [link to schema](https://github.com/M3L6H/Chaos/wiki/Models#entity_conversation)

| **action name** | **route**                                                | **HTTP verb** | **view name**                                        |
|-----------------|----------------------------------------------------------|---------------|------------------------------------------------------|
| `index`         | /api/conversations/:conversation_id/entity_conversations | GET           | views/api/entity_conversations/index.json.jbuilder   |
| `create`        | /api/entity_conversations                                | POST          | views/api/entity_conversations/create.json.jbuilder  |
| `destroy`       | /api/entity_conversations/:id                            | DELETE        | views/api/entity_conversations/destroy.json.jbuilder |

### Notes

We use the index route to find all the people in a conversation.

<a name="dimension_settings_controller"/>

## **`Api::DimensionSettingsController`**

###### [link to model](https://github.com/M3L6H/Chaos/wiki/Models#dimension_setting)

###### [link to schema](https://github.com/M3L6H/Chaos/wiki/Schema#dimension_settings)

| **action name** | **route**                                       | **HTTP verb** | **view name**                                     |
|-----------------|-------------------------------------------------|---------------|---------------------------------------------------|
| `show`          | /api/dimensions/:dimension_id/dimension_setting | GET           | views/api/dimension_setting/show.json.jbuilder    |
| `create`        | /api/dimensions/:dimension_id/dimension_setting | POST          | views/api/dimension_setting/create.json.jbuilder  |
| `destroy`       | /api/dimensions/:dimension_id/dimension_setting | DELETE        | views/api/dimension_setting/destroy.json.jbuilder |
| `update`        | /api/dimensions/:dimension_id/dimension_setting | PUT/PATCH     | views/api/dimension_setting/update.json.jbuilder  |

### Notes

This is a singular resource in the context of a dimension, thus the nested routes.

<a name="dimension_entity_settings_controller"/>

## **`Api::DimensionEntitySettingsController`**

###### [link to model](https://github.com/M3L6H/Chaos/wiki/Models#dimension_entity_setting)

###### [link to schema](https://github.com/M3L6H/Chaos/wiki/Schema#dimension_entity_settings)

| **action name** | **route**                                              | **HTTP verb** | **view name**                                             |
|-----------------|--------------------------------------------------------|---------------|-----------------------------------------------------------|
| `show`          | /api/dimensions/:dimension_id/dimension_entity_setting | GET           | views/api/dimension_entity_settings/show.json.jbuilder    |
| `create`        | /api/dimensions/:dimension_id/dimension_entity_setting | POST          | views/api/dimension_entity_settings/create.json.jbuilder  |
| `destroy`       | /api/dimensions/:dimension_id/dimension_entity_setting | DELETE        | views/api/dimension_entity_settings/destroy.json.jbuilder |
| `update`        | /api/dimensions/:dimension_id/dimension_entity_setting | PUT/PATCH     | views/api/dimension_entity_settings/update.json.jbuilder  |

### Notes

This is singular in the context of a dimension and the current user, thus the singular nested resource.

<a name="realm_entity_settings_controller"/>

## **`Api::RealmEntitySettingsController`**

###### [link to model](https://github.com/M3L6H/Chaos/wiki/Models#realm_entity_setting)

###### [link to schema](https://github.com/M3L6H/Chaos/wiki/Schema#realm_entity_settings)

| **action name** | **route**                                  | **HTTP verb** | **view name**                                         |
|-----------------|--------------------------------------------|---------------|-------------------------------------------------------|
| `show`          | /api/realms/:realm_id/realm_entity_setting | GET           | views/api/realm_entity_settings/show.json.jbuilder    |
| `create`        | /api/realms/:realm_id/realm_entity_setting | POST          | views/api/realm_entity_settings/create.json.jbuilder  |
| `destroy`       | /api/realms/:realm_id/realm_entity_setting | DELETE        | views/api/realm_entity_settings/destroy.json.jbuilder |
| `update`        | /api/realms/:realm_id/realm_entity_setting | PUT/PATCH     | views/api/realm_entity_settings/update.json.jbuilder  |

### Notes

See the previous notes.

<a name="reactions_controller" />

## **`Api::ReactionsController`**

###### [link to model](https://github.com/M3L6H/Chaos/wiki/Models#reaction)

###### [link to schema](https://github.com/M3L6H/Chaos/wiki/Schema#reactions)

| **action name** | **route**          | **HTTP verb** | **view name**                             |
| `create`        | /api/reactions     | POST          | views/api/reactions/create.json.jbuilder  |
| `destroy`       | /api/reactions/:id | DELETE        | views/api/reactions/destroy.json.jbuilder |
| `update`        | /api/reactions/:id | PUT/PATCH     | views/api/reactions/update.json.jbuilder  |

### Notes

There's no need for show/index actions since these get displayed on the missives themselves.