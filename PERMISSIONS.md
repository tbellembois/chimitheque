# Chimithèque permission policy

## Forword: users creations

In Chimithèque users are not created manually but are instead created automatically when they first log in. The login endpoint is protected by an IAM service.\

After a first successful login, a user is not affiliated with any entity and has no right on the application, not even reading the products.\

An admin or a manager can then add them to an entity, and give them permissions.

## Roles

The rights of a person come from their role first. Admins have no permission in the `permission` table: their rights come from their role only. Managers only have permissions on the storages of the entities they do not manage: their role gives them the rest.

| Role | Stored in | Rights |
| :--- | :--- | :--- |
| admin | `admin` | everything |
| manager | `entitypeople` | on the entities they manage: writing the storages, the store locations and the people; writing the products and reading the restricted products |
| member | `personentities` | reading the products, their entities and the people of their entities; the rest from their permissions |
| no entity | | nothing |

### Admins

Admins are set at application startup, from the `ADMINS` list (plus `admin@chimitheque.fr`, person 1): they can not be set or removed by a person save. See `set_person_admin` in `src/person.rs` of the `chimitheque_db` project. Making a person an admin deletes their permissions.

### Managers

Managers are set on the entities, by an admin: they can not be set or removed by a person save. A person can manage several entities, and be a member of entities they do not manage, where they get the rights of a member, with `r` or `w` permissions on their storages. Making a person a manager also makes them a member of the entity, and deletes their permissions on the products and on the storages of the entity: their storages permissions on their other entities are kept. See `set_person_manager` in `src/person.rs` of the `chimitheque_db` project.

On the people, a manager can:

- add people to, or remove them from, the entities they manage;
- give the permissions of the people of the entities they manage: on the storages of those entities, `w` on the products and `r` on the restricted products;
- manage the people with no entity yet, e.g. a new user, to give them their first entity.

A manager can not update another manager, nor update their entity, nor delete people: only admins can.

### Entities

Entities can only be created, updated and deleted by admins. An entity with members or store locations can not be deleted.

## Permissions

The permissions of the members (not admins) are stored in the database in the `permission` table. A manager only has `storages` permissions, on the entities they do not manage:

- `permission.person`: person ID
- `permission.permission_name`: `r` (read) or `w` (create, update, delete, and read): `w` includes `r`
- `permission.permission_item` and `permission.permission_entity`, one of:
  - `storages` and an entity ID: the storages of the entity, and reading its store locations and the stocks. The entity must be one of the person's entities;
  - `products` and `NULL`, with `w` only: writing the products. Products do not belong to an entity;
  - `rproducts` and `NULL`, with `r` only: reading the restricted products. Writing a restricted product needs `w` on the `products` too, and storing it `w` on the `storages` of the entity too: any action on the storage of a restricted product (reading, writing, archiving, deleting, borrowing) needs to read the restricted products. Bookmarking a restricted product needs to read the restricted products too.

There is one permission per item and entity. A person removed from an entity loses its permissions on the storages of the entity, and all their permissions without an entity.

Look at `src/resources/shema.sql` file of the `chimitheque_db` project for the detailed database schema: its constraints only accept these permissions. The roles and the permissions are checked by the functions of `src/permission.rs` of the `chimitheque_db` project.

## Examples

| permission_name | permission_item | permission_entity | effect |
| :--- | :---: | ---: | :--- |
|`r` | `storages` | 6 | the user can read the storages and the store locations of the entity 6 |
|`w` | `storages` | 6 | the user can write the storages of the entity 6 |
|`w` | `products` | `NULL` | the user can write the products |
|`r` | `rproducts` | `NULL` | the user can read the restricted products |

## How permissions are checked

Every request to the `chimitheque_back` API goes through the checks below, in this order. A request refused by the request URL check gets a `403 Forbidden` error, a request refused by the other checks a `400 Bad Request` error with the reason. `500 Internal Server Error` should never happen.

### 1. Authentication

All the endpoints require to be logged in: the IAM service issues a token checked by the `jwt_middleware` and `authenticate_middleware` functions of `src/lib.rs`. The person is created at the first login (see above).

### 2. The request URL

The `authorize_middleware` function of `src/lib.rs` checks the request URL, before the request reaches its handler. It only sees the URL, not the request body:

- the person: the id of the logged in person;
- the action, from the HTTP method: read (GET), create (POST), update (PUT), delete (DELETE). Another method is refused;
- the item: the first segment of the path, e.g. `storages` for `/storages/12`. An `_old` endpoint is checked as its counterpart (`/people_old` as `people`), and the `/f` prefix, used by the frontend to ask for its permissions, is ignored;
- the item id: the id in the path, e.g. `12` for `/storages/12`, none, or a text, e.g. `ethanol` for `/products/pubchemautocomplete/ethanol`.

Only the items of `ProtectedItem` (`src/permission.rs` of the `chimitheque_types` project) are checked: `products`, `storages`, `store_locations`, `people`, `entities`, `bookmarks`, `borrows` and `stocks`. The frontend asks for its permissions on the same items. The other endpoints (exports, connected user, validations, version) only require to be logged in.

The rules are in the `authorize` function of `src/authorization.rs`: a table with one line per item, action and item id, anything not listed is refused. Each rule checks the roles and the permissions above (read at each request), with the functions of `src/permission.rs` of the `chimitheque_db` project, e.g. a storage can be updated by an admin, a manager of the entity of its store location, or a person with `w` on the storages of that entity.

Some rules check more, with the item id, e.g. a store location with storages can not be deleted. A rule that needs an item id refuses a request without one, or with an id that is not a number. An unknown storage or store location is only allowed to an admin, an unknown person is refused. The storage of a restricted product is only allowed to the people who can read the restricted products.

### 3. The request body

The request URL check can not see the request body. Each handler of `src/handlers` checks it before saving:

- the data is sanitized and validated by the `sanitize_and_validate` functions of the `chimitheque_types` project, e.g. a valid CAS number or a positive quantity;
- the ids it refers to must exist (`refuse_missing_references` in `src/utils.rs`);
- prohibited actions are refused (`refuse_if` in `src/utils.rs`), e.g. deleting a product, an entity or a store location still in use, a duplicated person email, a store location moved inside itself or to another entity, a change of a storage history row;
- what the person may write (`src/authorization.rs`):
  - admins are set at startup, and managers on the entities by an admin: a person save can not change them;
  - a non-admin can only give permissions on the storages of, and add people to or remove them from, the entities they manage, and the products permissions of their people;
  - a person removed from an entity loses its permissions (`drop_permissions_outside_entities`);
  - admins have no permission, managers only on the storages of the entities they do not manage;
  - a storage can only be written in an entity whose storages the person can write, a store location in an entity they manage;
  - a restricted product can only be stored by the people who can read the restricted products;
  - a new storage, or a storage moved, must be in a store location that can store (`store_location_can_store`): a store location that can not store any more keeps its storages. The database schema refuses it too, with a trigger;
  - a restricted product, or restricting a product, only by the people who can read the restricted products.

### 4. The database

The `chimitheque_db` project assumes correct data and that the action is authorized. The lists (`get_products`, `get_storages`, `get_store_locations`, `get_people`, `get_entities`, `compute_stock`) only return what the person can read, from their roles and permissions (`storage_entity_ids` and `person_entity_ids` in `src/permission.rs`); the restricted products only to the people who can read them (`person_can_read_restricted_products` in `src/permission.rs`). The database schema is the last safety net: a database error means that a check is missing in the code.
