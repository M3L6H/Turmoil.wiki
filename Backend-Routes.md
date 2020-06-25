# The Path to Turmoil is a Twisted One

That title was about as interesting as this gets.

## HTML

- `GET /` `StaticPagesController#root`

## API Endpoints

### [`beings`](https://github.com/M3L6H/Turmoil/wiki/Controllers#beings_controller)

- `GET /api/beings` - Used for being search
- `GET /api/beings/:id` - Being profile. Payload will include all the dimensions a being is in
- `POST /api/beings` - Sign up
- `DELETE /api/beings/:id` - Delete account
- `PUT/PATCH /api/beings/:id` - Update being's information

### [`session`](https://github.com/M3L6H/Turmoil/wiki/Controllers#sessions_controller)

- `POST /api/session` - Sign in
- `DELETE /api/session` - Sign out

### [`dimensions`](https://github.com/M3L6H/Turmoil/wiki/Controllers#dimensions_controller)

- `GET /api/dimensions` - Used for search and listing of public dimensions
- `GET /api/dimensions/:id` - Dimension information. Payload should include realms, roles, and dimension beings
- `POST /api/dimensions` - Create dimension
- `DELETE /api/dimensions/:id` - Delete dimension
- `PUT/PATCH /api/dimensions/:id` - Update dimension information

### [`roles`](https://github.com/M3L6H/Turmoil/wiki/Controllers#roles_controller)

- `GET /api/roles/:id` - Used to get the details of a particular role
- `POST /api/dimensions/:dimension_id/roles` - Used to create a role
- `DELETE /api/roles/:id` - Used to delete a role
- `PUT/PATCH /api/roles/:id` - Used to update a role

### [`dimension_beings`](https://github.com/M3L6H/Turmoil/wiki/Controllers#dimension_beings_controller)

- `GET /api/dimension_beings/:id` - Getting dimension_being details
- `POST /api/dimensions/:dimension_id/dimension_beings` - Joining a dimension
- `DELETE /api/dimension_beings/:id` - Leaving a dimension
- `PUT/PATCH /api/dimension_beings/:id` - Update dimension_being information

### [`realms`](https://github.com/M3L6H/Turmoil/wiki/Controllers#realms_controller)

- `GET /api/realms/:id` - Getting realm details. Payload should include permissions
- `POST /api/realms` - Creating a realm
- `DELETE /api/realms/:id` - Deleting a realm
- `PUT/PATCH /api/realms/:id` - Update realm information

### [`clusters`](https://github.com/M3L6H/Turmoil/wiki/Controllers#clusters_controller)

- `POST /api/clusters` - Creating a cluster
- `DELETE /api/clusters/:id` - Deleting a cluster
- `PUT/PATCH /api/clusters/:id` - Update cluster information

### [`text_permissions`](https://github.com/M3L6H/Turmoil/wiki/Controllers#text_permissions_controller)

- `GET /api/text_permissions/:id` - Getting text permission details
- `POST /api/text_permissions` - Creating a text permission
- `DELETE /api/text_permissions/:id` - Deleting a text permission 
- `PUT/PATCH /api/text_permissions/:id` - Update text permission information

### [`voice_permissions`](https://github.com/M3L6H/Turmoil/wiki/Controllers#voice_permissions_controller)

- `GET /api/voice_permissions/:id` - Getting voice permission details
- `POST /api/voice_permissions` - Creating a voice permission
- `DELETE /api/voice_permissions/:id` - Deleting a voice permission 
- `PUT/PATCH /api/voice_permissions/:id` - Update voice permission information

### [`missives`](https://github.com/M3L6H/Turmoil/wiki/Controllers#missives_controller)

- `POST /api/missives` - Creating a missive 
- `PUT/PATCH /api/missives/:id` - Edit a missive

### [`summonses`](https://github.com/M3L6H/Turmoil/wiki/Controllers#summonses_controller)

- `POST /api/summonses` - Creating a summons
- `DELETE /api/summonses/:id` - Deleting a summons
- `PUT/PATCH /api/summonses/:id` - Update summons information

### [`comrades`](https://github.com/M3L6H/Turmoil/wiki/Controllers#comrades_controller)

- `GET /api/beings/:being_id/comrades` - Getting comrades list
- `POST /api/comrades` - Making a comrade request/adding a comrade
- `DELETE /api/comrades/:id` - Unfriending
- `PUT/PATCH /api/comrades/:id` - Blocking/unblocking a comrade

### [`privacy_and_safeties`](https://github.com/M3L6H/Turmoil/wiki/Controllers#privacy_and_safeties_controller)

- `GET /api/privacy_and_safety` - Load up privacy and safety settings
- `POST /api/privacy_and_safety` - Create privacy and safety settings
- `DELETE /api/privacy_and_safety` - Delete privacy and safety settings
- `PUT/PATCH /api/privacy_and_safety` - Update privacy and safety settings

### [`app_settings`](https://github.com/M3L6H/Turmoil/wiki/Controllers#app_settings_controller)

- `GET /api/app_setting` - Load up app settings
- `POST /api/app_setting` - Create app settings
- `DELETE /api/app_setting` - Delete app settings
- `PUT/PATCH /api/app_setting` - Update app settings

### [`conversations`](https://github.com/M3L6H/Turmoil/wiki/Controllers#conversations_controller)

- `GET /api/conversations` - Grabs all the conversations of _the current being_
- `GET /api/conversations/:id` - Gets a single conversation.  Payload should include the missives and the beings involved
- `POST /api/conversations` - Create a conversation
- `DELETE /api/conversations/:id` - Delete a conversation

### [`being_conversations`](https://github.com/M3L6H/Turmoil/wiki/Controllers#being_conversations_controller)

- `POST /api/being_conversations` - Add someone to a conversation
- `DELETE /api/being_conversations/:id` - Remove someone from a conversation

### [`dimension_settings`](https://github.com/M3L6H/Turmoil/wiki/Controllers#dimension_settings_controller)

- `GET /api/dimensions/:dimension_id/dimension_setting` - Load up dimension settings
- `POST /api/dimensions/:dimension_id/dimension_setting` - Create dimension settings
- `DELETE /api/dimensions/:dimension_id/dimension_setting` - Delete dimension settings
- `PUT/PATCH /api/dimensions/:dimension_id/dimension_setting` - Update dimension settings

### [`dimension_being_settings`](https://github.com/M3L6H/Turmoil/wiki/Controllers#dimension_being_settings_controller)

- `GET /api/dimensions/:dimension_id/dimension_being_setting` - Load up dimension being settings
- `POST /api/dimensions/:dimension_id/dimension_being_setting` - Create dimension being settings
- `DELETE /api/dimensions/:dimension_id/dimension_being_setting` - Delete dimension being settings
- `PUT/PATCH /api/dimensions/:dimension_id/dimension_being_setting` - Update dimension being settings

### [`realm_being_settings`](https://github.com/M3L6H/Turmoil/wiki/Controllers#realm_being_settings_controller)

- `GET /api/realms/:realm_id/realm_being_setting` - Load up realm being settings
- `POST /api/realms/:realm_id/realm_being_setting` - Create realm being settings
- `DELETE /api/realms/:realm_id/realm_being_setting` - Delete realm being settings
- `PUT/PATCH /api/realms/:realm_id/realm_being_setting` - Update realm being settings

### [`reactions`](https://github.com/M3L6H/Turmoil/wiki/Controllers#reactions_controller)

- `POST /api/reactions` - React
- `DELETE /api/reactions/:id` - Un-react
- `PUT/PATCH /api/reactions/:id` - Change reaction