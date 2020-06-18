# Only a fool would try to control chaos...

Yeah, they're rails controllers.

###### [Quintus Valerius Soranus was the first to do this](https://en.wikipedia.org/wiki/Table_of_contents)

- [EntitiesController](#entities_controller)
- [SessionsController](#sessions_controller)
- [DimensionsController](#dimensions_controller)
- [RolesController](#roles_controller)

<a name="entities_controller"/>

## **`API::EntitiesController`**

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

## **`API::SessionsController`**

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

## **`API::RolesController`**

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