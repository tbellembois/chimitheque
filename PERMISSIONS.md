# Chimithèque permission policy

## Forword: users creations

In Chimithèque users are not created manually but are instead created automatically when they first log in. The login endpoint is protected by an IAM service.\

After a first successful login, a user is not affiliated with any entity and can only read the products: the `r` / `products` / `NULL` permission is given to every person (see `create_update_person_permissions` in `src/person.rs` of the `chimitheque_db` project). He has no other rights on the application.\

An admin or a manager can then grant him permissions and affiliation.

## Permissions

Permissions are stored in the database in the `permission` table.\

- `permission.person`: person ID
- `permission.permission_name`: permission name (e.g. `none`: `n`, `borrow`: `b`, `read`: `r`, `create/update/delete`: `w`, `all`: `all`)
- `permission.permission_item`: permission item:
  - `products`: the products;
  - `rproducts`: the restricted products (read only, for people who can only read products);
  - `storages`: the storages, and reading the store locations and the stocks;
  - `entities`: the entities, the people and writing the store locations;
  - `store_locations`: allowed by the database schema but not used by the casbin policy;
  - `all`: all the items.
- `permission.permission_entity`: permission entity ID (e.g. `6`), or `NULL` for all the entities

Note: the `borrow` permission is not used yet.\

Look at `src/resources/shema.sql` file of the `chimitheque_db` project for the detailed database schema.\

So the permission table defines *who* `permission.person` can do *what* `permission.permission_name` on *which* item `permission.permission_item` in *where* `permission.permission_entity`.\
`permission.permission_entity` can be a specific entity ID, or `NULL`: all the entities, or not relevant (e.g. the products, which do not belong to any entity).

## Users entity affiliation

Users entity affiliation are stored in the database in the `personentities` table.\

## Admins and managers

### Definition

Entity managers are stored in the database in the `entitypeople` table. A user can be an entity manager for multiple entities.\

Admins are created at application startup and their (non changeable) permissions are:
- `permission.permission_name`: `all`
- `permission.permission_item`: `all`
- `permission.permission_entity`: `NULL` (all the entities)
This is how to find admins.

Managers are created by admins and their (non changeable) permissions are:
- `permission.permission_name`: `all`
- `permission.permission_item`: `all`
- `permission.permission_entity`: the ID of the entity
This is how to find managers, plus in the `entitypeople` table.

Code references:
- `set_person_admin` in `src/person.rs` of the `chimitheque_db` project for admins
- `set_person_manager` in `src/person.rs` of the `chimitheque_db` project for entity managers

### Rights

1. Admins have full access to *all resources* and can perform *any action* on *any item* on *any entity*.
2. Managers have full access to *all resources* and can perform *any action* on *any item* on *their entity only*.

-> Entities can be only created by admins.
-> People can be affiliated with entities and have permissions set by admins or managers.

## Regular users

Other user have their permissions defined by the `permission` table. They can be changed by `admins`` or entity `managers`. Managers can change permissions for the people in their entity only.

## Examples

| permission_name | permission_item | permission_entity | effect |
| :--- | :---: | ---: | :--- |
|`all` | `all` | `NULL` | the user is an admin |
|`all` | `all` | 6 | the user is manager of entity with ID 6 |
|`r` | `products` | `NULL` | the user can read the products, `permission_entity` is not relevant, products does not belong to any entity |
|`w` | `storages` | 6 | the user can write the storages in entity with ID 6 |
