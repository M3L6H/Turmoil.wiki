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