# Routes for Viewing the Utter Chaos

React router routes!

## Component Tree

- Root
  - App
    - Nav
    - main content

## Routes

These routes will render content in the main content placeholder.

- `/`
  - `Splash`
- `/:inviteUrl`
  - `Redirect to: dimension`
- `/signIn`
  - `AuthForm`
- `/signUp`
  - `AuthForm`
- `/profile`
  - `User`
- `/settings`
  - `UserSettings`
- `/settings/privacyAndSafety`
  - `PrivacyAndSafety`
- `/settings/appSettings`
  - `AppSettings`
- `/conversations/:id`
  - `Conversation`
- `/dimensions/:dimensionId/settings`
  - `DimensionSettings`
- `/dimensions/:dimensionId/entitySettings`
  - `DimensionEntitySettings`
- `/dimensions/:dimensionId/realm/:id`
  - `Realm`
- `/realms/:realmId/entitySettings`
  - `RealmEntitySettings`