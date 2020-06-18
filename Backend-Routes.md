# The Path to Chaos is a Twisted One

That title was about as interesting as this gets.

## HTML

- `GET /` `StaticPagesController#root`

## API Endpoints

### [`entities`](https://github.com/M3L6H/Chaos/wiki/Controllers#entities_controller)

- `GET /api/entities` - Used for user search
- `GET /api/entities/:id` - Entity profile
- `POST /api/entities` - Sign up
- `DELETE /api/entities/:id` - Delete account
- `PUT/PATCH /api/entities/:id` - Update entity information

### [`session`](https://github.com/M3L6H/Chaos/wiki/Controllers#sessions_controller)

- `POST /api/session` - Sign in
- `DELETE /api/session` - Sign out

### [`dimensions`](https://github.com/M3L6H/Chaos/wiki/Controllers#dimensions_controller)

- `GET /api/dimensions` - Used for search and listing of public dimensions
- `GET /api/dimensions/:id` - Entity profile
- `POST /api/dimensions` - Create dimension
- `DELETE /api/dimensions/:id` - Delete dimension
- `PUT/PATCH /api/dimensions/:id` - Update dimension information

### [`roles`](https://github.com/M3L6H/Chaos/wiki/Controllers#roles_controller)

- `GET /api/roles` - Used to get list of role names
- `GET /api/roles/:id` - Getting role details
- `POST /api/roles` - Creating a new role
- `DELETE /api/roles/:id` - Deleting a role
- `PUT/PATCH /api/roles/:id` - Update role information

### [`dimension_entities`](https://github.com/M3L6H/Chaos/wiki/Controllers#dimension_entities_controller)

- `GET /api/dimensions/:dimension_id/dimension_entities` - For getting all the entities in a dimension
- `GET /api/entities/:entity_id/dimension_entities` - For getting all the dimensions an entity is in
- `GET /api/dimension_entities/:id` - Getting dimension_entity details
- `POST /api/dimension_entities` - Joining a dimension
- `DELETE /api/dimension_entities/:id` - Leaving a dimension
- `PUT/PATCH /api/dimension_entities/:id` - Update dimension_entity information

### [`realms`](https://github.com/M3L6H/Chaos/wiki/Controllers#realms_controller)

- `GET /api/clusters/:cluster_id/realms` - For getting all the realms in a cluster
- `GET /api/realms/:id` - Getting realm details
- `POST /api/realms` - Creating a realm
- `DELETE /api/realms/:id` - Deleting a realm
- `PUT/PATCH /api/realms/:id` - Update realm information

### [`clusters`](https://github.com/M3L6H/Chaos/wiki/Controllers#clusters_controller)

- `GET /api/dimensions/:dimension_id/clusters` - For getting all the clusters in a dimension
- `GET /api/clusters/:id` - Getting cluster details
- `POST /api/clusters` - Creating a cluster
- `DELETE /api/clusters/:id` - Deleting a cluster
- `PUT/PATCH /api/clusters/:id` - Update cluster information

### [`text_permissions`](https://github.com/M3L6H/Chaos/wiki/Controllers#text_permissions_controller)

- `GET /api/realms/:realm_id/text_permissions` - For getting all the text permissions of a realm
- `GET /api/text_permissions/:id` - Getting text permission details
- `POST /api/text_permissions` - Creating a text permission
- `DELETE /api/text_permissions/:id` - Deleting a text permission 
- `PUT/PATCH /api/text_permissions/:id` - Update text permission information

### [`voice_permissions`](https://github.com/M3L6H/Chaos/wiki/Controllers#voice_permissions_controller)

- `GET /api/realms/:realm_id/voice_permissions` - For getting all the voice permissions of a realm
- `GET /api/voice_permissions/:id` - Getting voice permission details
- `POST /api/voice_permissions` - Creating a voice permission
- `DELETE /api/voice_permissions/:id` - Deleting a voice permission 
- `PUT/PATCH /api/voice_permissions/:id` - Update voice permission information

### [`missives`](https://github.com/M3L6H/Chaos/wiki/Controllers#missives_controller)

- `GET /api/realms/:realm_id/missives` - For getting all the missives in a realm
- `GET /api/conversations/:conversation_id/missives` - For getting all the missives in a conversation
- `GET /api/missives/:id` - Getting missive details
- `POST /api/missives` - Creating a missive 
- `PUT/PATCH /api/missives/:id` - Edit a missive

### [`summonses`](https://github.com/M3L6H/Chaos/wiki/Controllers#summonses_controller)

- `POST /api/summonses` - Creating a summons
- `DELETE /api/summonses/:id` - Deleting a summons
- `PUT/PATCH /api/summonses/:id` - Update summons information

### [`comrades`](https://github.com/M3L6H/Chaos/wiki/Controllers#comrades_controller)

- `GET /api/entities/:entity_id/comrades` - Getting comrades list
- `POST /api/comrades` - Making a comrade request/adding a comrade
- `DELETE /api/comrades/:id` - Unfriending
- `PUT/PATCH /api/comrades/:id` - Blocking/unblocking a comrade

### [`privacy_and_safeties`](https://github.com/M3L6H/Chaos/wiki/Controllers#privacy_and_safeties_controller)

- `GET /api/privacy_and_safety` - Load up privacy and safety settings
- `POST /api/privacy_and_safety` - Create privacy and safety settings
- `DELETE /api/privacy_and_safety` - Delete privacy and safety settings
- `PUT/PATCH /api/privacy_and_safety` - Update privacy and safety settings

### [`app_settings`](https://github.com/M3L6H/Chaos/wiki/Controllers#app_settings_controller)

- `GET /api/app_setting` - Load up app settings
- `POST /api/app_setting` - Create app settings
- `DELETE /api/app_setting` - Delete app settings
- `PUT/PATCH /api/app_setting` - Update app settings

### [`conversations`](https://github.com/M3L6H/Chaos/wiki/Controllers#conversations_controller)

- `GET /api/conversations` - Grabs all the conversations of _the current user_
- `GET /api/entities/:id` - Gets a single conversation
- `POST /api/entities` - Create a conversation
- `DELETE /api/entities/:id` - Delete a conversation

### [`entity_conversations`](https://github.com/M3L6H/Chaos/wiki/Controllers#entity_conversations_controller)

- `GET /api/conversations/:conversation_id/entity_conversations` - Get all the entities in a conversation
- `POST /api/entity_conversations` - Add someone to a conversation
- `DELETE /api/entity_conversations/:id` - Remove someone from a conversation

### [`dimension_settings`](https://github.com/M3L6H/Chaos/wiki/Controllers#dimension_settings_controller)

- `GET /api/dimensions/:dimension_id/dimension_setting` - Load up dimension settings
- `POST /api/dimensions/:dimension_id/dimension_setting` - Create dimension settings
- `DELETE /api/dimensions/:dimension_id/dimension_setting` - Delete dimension settings
- `PUT/PATCH /api/dimensions/:dimension_id/dimension_setting` - Update dimension settings

### [`dimension_entity_settings`](https://github.com/M3L6H/Chaos/wiki/Controllers#dimension_entity_settings_controller)

- `GET /api/dimensions/:dimension_id/dimension_entity_setting` - Load up dimension entity settings
- `POST /api/dimensions/:dimension_id/dimension_entity_setting` - Create dimension entity settings
- `DELETE /api/dimensions/:dimension_id/dimension_entity_setting` - Delete dimension entity settings
- `PUT/PATCH /api/dimensions/:dimension_id/dimension_entity_setting` - Update dimension entity settings

### [`realm_entity_settings`](https://github.com/M3L6H/Chaos/wiki/Controllers#realm_entity_settings_controller)

- `GET /api/realms/:realm_id/realm_entity_setting` - Load up realm entity settings
- `POST /api/realms/:realm_id/realm_entity_setting` - Create realm entity settings
- `DELETE /api/realms/:realm_id/realm_entity_setting` - Delete realm entity settings
- `PUT/PATCH /api/realms/:realm_id/realm_entity_setting` - Update realm entity settings

### [`reactions`](https://github.com/M3L6H/Chaos/wiki/Controllers#reactions_controller)

- `POST /api/reactions` - React
- `DELETE /api/reactions/:id` - Un-react
- `PUT/PATCH /api/reactions/:id` - Change reaction