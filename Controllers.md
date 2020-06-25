# Only a fool would try to control Turmoil...

Yeah, they're rails controllers.

###### [Quintus Valerius Soranus was the first to do this](https://en.wikipedia.org/wiki/Table_of_contents)

- [BeingsController](#beings_controller)
- [SessionsController](#sessions_controller)
- [DimensionsController](#dimensions_controller)
- [RolesController](#roles_controller)
- [DimensionBeingsController](#dimension_beings_controller)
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
- [BeingConversationsController](#being_conversations_controller)
- [DimensionSettingsController](#dimension_settings_controller)
- [DimensionBeingSettingsController](#dimension_being_settings_controller)
- [RealmBeingSettingsController](#realm_being_settings_controller)
- [ReactionsController](#reactions_controller)

<a name="beings_controller"/>

## **`Api::BeingsController`**

###### [link to model](https://github.com/M3L6H/Turmoil/wiki/Models#being)

###### [link to schema](https://github.com/M3L6H/Turmoil/wiki/Schema#beings)

| **action name** | **route**         | **HTTP verb** | **view name**                            |
|-----------------|-------------------|---------------|------------------------------------------|
| `index`         | /api/beings     | GET           | views/api/beings/index.json.jbuilder   |
| `show`          | /api/beings/:id | GET           | views/api/beings/show.json.jbuilder    |
| `create`        | /api/beings     | POST          | views/api/beings/create.json.jbuilder  |
| `destroy`       | /api/beings/:id | DELETE        | views/api/beings/destroy.json.jbuilder |
| `update`        | /api/beings/:id | PUT/PATCH     | views/api/beings/update.json.jbuilder  |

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

###### [link to model](https://github.com/M3L6H/Turmoil/wiki/Models#dimension)

###### [link to schema](https://github.com/M3L6H/Turmoil/wiki/Schema#dimensions)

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

###### [link to model](https://github.com/M3L6H/Turmoil/wiki/Models#role)

###### [link to schema](https://github.com/M3L6H/Turmoil/wiki/Schema#roles)

| **action name** | **route**                           | **HTTP verb** | **view name**                         |
|-----------------|-------------------------------------|---------------|---------------------------------------|
| `show`          | /api/roles/:id                      | GET           | views/api/roles/show.json.jbuilder    |
| `create`        | /api/dimensions/:dimension_id/roles | POST          | views/api/roles/create.json.jbuilder  |
| `destroy`       | /api/roles/:id                      | DELETE        | views/api/roles/destroy.json.jbuilder |
| `update`        | /api/roles/:id                      | PUT/PATCH     | views/api/roles/update.json.jbuilder  |

### Notes

The index route is needed to get the list of roles for displaying in the dimension settings menu.

<a name="dimension_beings_controller" />

## **`Api::DimensionBeingsController`**

###### [link to model](https://github.com/M3L6H/Turmoil/wiki/Models#dimension_being)

###### [link to schema](https://github.com/M3L6H/Turmoil/wiki/Schema#dimension_beings)

| **action name**   | **route**                                       | **HTTP verb** | **view name**                                      |
|-------------------|-------------------------------------------------|---------------|----------------------------------------------------|
| `show`            | /api/dimension_beings/:id                       | GET           | views/api/dimension_beings/show.json.jbuilder    |
| `create`          | /api/dimensions/:dimension_id/dimension_beings  | POST          | views/api/dimension_beings/create.json.jbuilder  |
| `destroy`         | /api/dimension_beings/:id                       | DELETE        | views/api/dimension_beings/destroy.json.jbuilder |
| `update`          | /api/dimension_beings/:id                       | PUT/PATCH     | views/api/dimension_beings/update.json.jbuilder  |

### Notes

We are only ever interested in the DimensionBeings for a particular being or dimension, so it doesn't make sense to have a general index route.

<a name="realms_controller"/>

## **`Api::RealmsController`**

###### [link to model](https://github.com/M3L6H/Turmoil/wiki/Models#realm)

###### [link to schema](https://github.com/M3L6H/Turmoil/wiki/Schema#realms)

| **action name** | **route**                        | **HTTP verb** | **view name**                          |
|-----------------|----------------------------------|---------------|----------------------------------------|
| `show`          | /api/realms/:id                  | GET           | views/api/realms/show.json.jbuilder    |
| `create`        | /api/realms                      | POST          | views/api/realms/create.json.jbuilder  |
| `destroy`       | /api/realms/:id                  | DELETE        | views/api/realms/destroy.json.jbuilder |
| `update`        | /api/realms/:id                  | PUT/PATCH     | views/api/realms/update.json.jbuilder  |

### Notes

Again, we don't need a general index route.

<a name="clusters_controller"/>

## **`Api::ClustersController`**

###### [link to model](https://github.com/M3L6H/Turmoil/wiki/Models#cluster)

###### [link to schema](https://github.com/M3L6H/Turmoil/wiki/Schema#clusters)

| **action name** | **route**                              | **HTTP verb** | **view name**                            |
|-----------------|----------------------------------------|---------------|------------------------------------------|
| `create`        | /api/clusters                          | POST          | views/api/clusters/create.json.jbuilder  |
| `destroy`       | /api/clusters/:id                      | DELETE        | views/api/clusters/destroy.json.jbuilder |
| `update`        | /api/clusters/:id                      | PUT/PATCH     | views/api/clusters/update.json.jbuilder  |

### Notes

Who needs general index routes anyway?

<a name="text_permissions_controller"/>

## **`Api::TextPermissionsController`**

###### [link to model](https://github.com/M3L6H/Turmoil/wiki/Models#text_permission)

###### [link to schema](https://github.com/M3L6H/Turmoil/wiki/Schema#text_permissions)

| **action name** | **route**                              | **HTTP verb** | **view name**                                    |
|-----------------|----------------------------------------|---------------|--------------------------------------------------|
| `show`          | /api/text_permissions/:id              | GET           | views/api/text_permissions/show.json.jbuilder    |
| `create`        | /api/text_permissions                  | POST          | views/api/text_permissions/create.json.jbuilder  |
| `destroy`       | /api/text_permissions/:id              | DELETE        | views/api/text_permissions/destroy.json.jbuilder |
| `update`        | /api/text_permissions/:id              | PUT/PATCH     | views/api/text_permissions/update.json.jbuilder  |

### Notes

Although text permissions is a join table between realms and permissibles, we only ever need to see all the permissions for a realm and not the other way around; thus we omit the alternate index route.

<a name="text_permissions_controller"/>

## **`Api::VoicePermissionsController`**

###### [link to model](https://github.com/M3L6H/Turmoil/wiki/Models#voice_permission)

###### [link to schema](https://github.com/M3L6H/Turmoil/wiki/Schema#voice_permissions)

| **action name** | **route**                               | **HTTP verb** | **view name**                                     |
|-----------------|-----------------------------------------|---------------|---------------------------------------------------|
| `show`          | /api/voice_permissions/:id              | GET           | views/api/voice_permissions/show.json.jbuilder    |
| `create`        | /api/voice_permissions                  | POST          | views/api/voice_permissions/create.json.jbuilder  |
| `destroy`       | /api/voice_permissions/:id              | DELETE        | views/api/voice_permissions/destroy.json.jbuilder |
| `update`        | /api/voice_permissions/:id              | PUT/PATCH     | views/api/voice_permissions/update.json.jbuilder  |

### Notes

See the previous notes.

<a name="missives_controller"/>

## **`Api:MissivesController`**

###### [link to model](https://github.com/M3L6H/Turmoil/wiki/Models#missive)

###### [link to schema](https://github.com/M3L6H/Turmoil/wiki/Schema#missives)

| **action name**      | **route**                                    | **HTTP verb** | **view name**                            |
|----------------------|----------------------------------------------|---------------|------------------------------------------|
| `create`             | /api/missives                                | POST          | views/api/missives/create.json.jbuilder  |
| `update`             | /api/missives/:id                            | PUT/PATCH     | views/api/missives/update.json.jbuilder  |

### Notes

The index routes will need pagination.

<a name="summonses_controller"/>

## **`Api::SummonsesController`**

###### [link to model](https://github.com/M3L6H/Turmoil/wiki/Models#summons)

###### [link to schema](https://github.com/M3L6H/Turmoil/wiki/Schema#summonses)

| **action name** | **route**          | **HTTP verb** | **view name**                             |
|-----------------|--------------------|---------------|-------------------------------------------|
| `create`        | /api/summonses     | POST          | views/api/summonses/create.json.jbuilder  |
| `destroy`       | /api/summonses/:id | DELETE        | views/api/summonses/destroy.json.jbuilder |
| `update`        | /api/summonses/:id | PUT/PATCH     | views/api/summonses/update.json.jbuilder  |

### Notes

We don't bother display a list of summons links to the user. We also don't need a show action, since when a user is interacting with a summons, they will either be creating, updating, or deleting it.

<a name="comrades_controller"/>

## **`Api::ComradesController`**

###### [link to model](https://github.com/M3L6H/Turmoil/wiki/Models#comrade)

###### [link to schema](https://github.com/M3L6H/Turmoil/wiki/Schema#comrades)

| **action name** | **route**                         | **HTTP verb** | **view name**                            |
|-----------------|-----------------------------------|---------------|------------------------------------------|
| `index`         | /api/beings/:being_id/comrades | GET           | views/api/comrades/index.json.jbuilder   |
| `create`        | /api/comrades                     | POST          | views/api/comrades/create.json.jbuilder  |
| `destroy`       | /api/comrades/:id                 | DELETE        | views/api/comrades/destroy.json.jbuilder |
| `update`        | /api/comrades/:id                 | PUT/PATCH     | views/api/comrades/update.json.jbuilder  |

### Notes

We don't need a show action because we're only ever concerned with a comrades list.

<a name="privacy_and_safeties_controller"/>

## **`Api::PrivacyAndSafetiesController`**

###### [link to model](https://github.com/M3L6H/Turmoil/wiki/Models#privacy_and_safety)

###### [link to schema](https://github.com/M3L6H/Turmoil/wiki/Schema#privacy_and_safeties)

| **action name** | **route**               | **HTTP verb** | **view name**                                      |
|-----------------|-------------------------|---------------|----------------------------------------------------|
| `show`          | /api/privacy_and_safety | GET           | views/api/privacy_and_safety/show.json.jbuilder    |
| `create`        | /api/privacy_and_safety | POST          | views/api/privacy_and_safety/create.json.jbuilder  |
| `destroy`       | /api/privacy_and_safety | DELETE        | views/api/privacy_and_safety/destroy.json.jbuilder |
| `update`        | /api/privacy_and_safety | PUT/PATCH     | views/api/privacy_and_safety/update.json.jbuilder  |

### Notes

Because each being only has one privacy and safety setting and beings cannot interact with other being's privacy and safety, we can make it a singular resource.

## **`AppSettingController`**

###### [link to model](https://github.com/M3L6H/Turmoil/wiki/Models#app_setting)

###### [link to schema](https://github.com/M3L6H/Turmoil/wiki/Schema#app_settings)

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

###### [link to model](https://github.com/M3L6H/Turmoil/wiki/Models#conversation)

###### [link to schema](https://github.com/M3L6H/Turmoil/wiki/Schema#conversations)

| **action name** | **route**              | **HTTP verb** | **view name**                                 |
|-----------------|------------------------|---------------|-----------------------------------------------|
| `index`         | /api/conversations     | GET           | views/api/conversations/index.json.jbuilder   |
| `show`          | /api/conversations/:id | GET           | views/api/conversations/show.json.jbuilder    |
| `create`        | /api/conversations     | POST          | views/api/conversations/create.json.jbuilder  |
| `destroy`       | /api/conversations/:id | DELETE        | views/api/conversations/destroy.json.jbuilder |

### Notes

We only ever are interested in conversations of the current being, so although it doesn't look like it, our index route is not retrieving all the conversations from the database.

We also never update a conversation, thus the lack of an update action.

<a name="being_conversations_controller"/>

## **`Api::BeingConversationsController`**

###### [link to model](https://github.com/M3L6H/Turmoil/wiki/Models#being_conversation)

###### [link to schema](https://github.com/M3L6H/Turmoil/wiki/Models#being_conversation)

| **action name** | **route**                                                | **HTTP verb** | **view name**                                        |
|-----------------|----------------------------------------------------------|---------------|------------------------------------------------------|
| `create`        | /api/being_conversations                                | POST          | views/api/being_conversations/create.json.jbuilder  |
| `destroy`       | /api/being_conversations/:id                            | DELETE        | views/api/being_conversations/destroy.json.jbuilder |

### Notes

We use the index route to find all the people in a conversation.

<a name="dimension_settings_controller"/>

## **`Api::DimensionSettingsController`**

###### [link to model](https://github.com/M3L6H/Turmoil/wiki/Models#dimension_setting)

###### [link to schema](https://github.com/M3L6H/Turmoil/wiki/Schema#dimension_settings)

| **action name** | **route**                                       | **HTTP verb** | **view name**                                     |
|-----------------|-------------------------------------------------|---------------|---------------------------------------------------|
| `show`          | /api/dimensions/:dimension_id/dimension_setting | GET           | views/api/dimension_setting/show.json.jbuilder    |
| `create`        | /api/dimensions/:dimension_id/dimension_setting | POST          | views/api/dimension_setting/create.json.jbuilder  |
| `destroy`       | /api/dimensions/:dimension_id/dimension_setting | DELETE        | views/api/dimension_setting/destroy.json.jbuilder |
| `update`        | /api/dimensions/:dimension_id/dimension_setting | PUT/PATCH     | views/api/dimension_setting/update.json.jbuilder  |

### Notes

This is a singular resource in the context of a dimension, thus the nested routes.

<a name="dimension_being_settings_controller"/>

## **`Api::DimensionBeingSettingsController`**

###### [link to model](https://github.com/M3L6H/Turmoil/wiki/Models#dimension_being_setting)

###### [link to schema](https://github.com/M3L6H/Turmoil/wiki/Schema#dimension_being_settings)

| **action name** | **route**                                              | **HTTP verb** | **view name**                                             |
|-----------------|--------------------------------------------------------|---------------|-----------------------------------------------------------|
| `show`          | /api/dimensions/:dimension_id/dimension_being_setting | GET           | views/api/dimension_being_settings/show.json.jbuilder    |
| `create`        | /api/dimensions/:dimension_id/dimension_being_setting | POST          | views/api/dimension_being_settings/create.json.jbuilder  |
| `destroy`       | /api/dimensions/:dimension_id/dimension_being_setting | DELETE        | views/api/dimension_being_settings/destroy.json.jbuilder |
| `update`        | /api/dimensions/:dimension_id/dimension_being_setting | PUT/PATCH     | views/api/dimension_being_settings/update.json.jbuilder  |

### Notes

This is singular in the context of a dimension and the current user, thus the singular nested resource.

<a name="realm_being_settings_controller"/>

## **`Api::RealmBeingSettingsController`**

###### [link to model](https://github.com/M3L6H/Turmoil/wiki/Models#realm_being_setting)

###### [link to schema](https://github.com/M3L6H/Turmoil/wiki/Schema#realm_being_settings)

| **action name** | **route**                                  | **HTTP verb** | **view name**                                         |
|-----------------|--------------------------------------------|---------------|-------------------------------------------------------|
| `show`          | /api/realms/:realm_id/realm_being_setting | GET           | views/api/realm_being_settings/show.json.jbuilder    |
| `create`        | /api/realms/:realm_id/realm_being_setting | POST          | views/api/realm_being_settings/create.json.jbuilder  |
| `destroy`       | /api/realms/:realm_id/realm_being_setting | DELETE        | views/api/realm_being_settings/destroy.json.jbuilder |
| `update`        | /api/realms/:realm_id/realm_being_setting | PUT/PATCH     | views/api/realm_being_settings/update.json.jbuilder  |

### Notes

See the previous notes.

<a name="reactions_controller" />

## **`Api::ReactionsController`**

###### [link to model](https://github.com/M3L6H/Turmoil/wiki/Models#reaction)

###### [link to schema](https://github.com/M3L6H/Turmoil/wiki/Schema#reactions)

| **action name** | **route**          | **HTTP verb** | **view name**                             |
| `create`        | /api/reactions     | POST          | views/api/reactions/create.json.jbuilder  |
| `destroy`       | /api/reactions/:id | DELETE        | views/api/reactions/destroy.json.jbuilder |
| `update`        | /api/reactions/:id | PUT/PATCH     | views/api/reactions/update.json.jbuilder  |

### Notes

There's no need for show/index actions since these get displayed on the missives themselves.