# Only a fool would try to control chaos...

Yeah, they're rails controllers.

###### [Quintus Valerius Soranus was the first to do this](https://en.wikipedia.org/wiki/Table_of_contents)

- [EntitiesController](#entities_controller)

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

The `index` route will double as a search route (accepting query parameters).