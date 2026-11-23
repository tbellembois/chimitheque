# Chimithèque permission policy

## Forword: users creations

In Chimithèque users are not created manually but are instead created automatically when they first log in. The login endpoint is protected by an IAM service.\

After a first successful login, a user is not affiliated with any entity and can only read the products: the `r` / `products` / `NULL` permission is given to every person (see `create_update_person_permissions` in `src/person.rs` of the `chimitheque_db` project). He has no other rights on the application.\

An admin or a manager can then grant him permissions and affiliation.

## Permissions

Permissions are stored in the database in the `permission` table.\

- `permission.person`: person ID
- `permission.permission_name`: permission name (e.g. `none`: `n`, `borrow`: `b`, `read`: `r`, `create/update/delete`: `w`, `all`: `all`)
  - `n` means "no permission given": it gives nothing, and does not remove a permission given by another row (e.g. `n` / `storages` / 6 with `r` / `all` / `NULL` still reads the storages of the entity 6);
- `permission.permission_item`: permission item:
  - `products`: the products;
  - `rproducts`: the restricted products. `r` on `rproducts` is the minimal permission to read them; people who can write the products (`w` or `all` on `products` or `rproducts`), managers and admins can read them too;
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
-> Managers can not edit other managers: only admins can.
-> Managers can not update their entity, nor delete people: only admins can. They can remove people from the entities they manage.

## Regular users

Other user have their permissions defined by the `permission` table. They can be changed by `admins`` or entity `managers`. Managers can change permissions for the people in their entity only. They can also manage the people who belong to no entity yet, e.g. a new user, to give them their first entity.

## Examples

| permission_name | permission_item | permission_entity | effect |
| :--- | :---: | ---: | :--- |
|`all` | `all` | `NULL` | the user is an admin |
|`all` | `all` | 6 | the user is manager of entity with ID 6 |
|`r` | `products` | `NULL` | the user can read the products, `permission_entity` is not relevant, products does not belong to any entity |
|`w` | `storages` | 6 | the user can write the storages in entity with ID 6 |

## How permissions are checked

Every request to the `chimitheque_back` API goes through the checks below, in this order. A request refused by casbin gets a `403 Forbidden` error, a request refused by the other checks a `400 Bad Request` error with the reason.

### 1. Authentication

All the endpoints require to be logged in: the IAM service issues a token checked by the `jwt_middleware` and `authenticate_middleware` functions of `src/lib.rs`. The person is created at the first login (see above).

### 2. Casbin: the request URL

The `authorize_middleware` function of `src/lib.rs` checks the request URL with [casbin](https://casbin.org/), before the request reaches its handler. Casbin only sees the URL, not the request body:

- the person: the id of the logged in person;
- the action, from the HTTP method: `r` (GET), `c` (POST), `u` (PUT), `d` (DELETE);
- the item: the first segment of the path, e.g. `storages` for `/storages/12`. An `_old` endpoint is checked as its counterpart (`/people_old` as `people`), and the `/f` prefix, used by the frontend to ask for its permissions, is ignored;
- the item id: the id in the path, e.g. `12` for `/storages/12`, or empty.

Only the items listed in `PROTECTED_ITEMS` (`src/lib.rs`) are checked by casbin. The other endpoints (exports, connected user, validations, version) only require to be logged in.

The rules are in the `src/casbin/policy.conf` file. Its `[matchers]` section is generated by `examples/casbin.rs` of the `chimitheque_utils` project: change the generator, then copy its output, never edit the matcher by hand. A request is allowed when one of the permissions of the person (the `permission` table, loaded at startup and reloaded after each person or entity change):

- gives the action: `r` is given by `r`, `w` or `all`; `c`, `u` and `d` by `w` or `all`;
- and matches the rule of the item, e.g. a storage can be updated with a `storages` or `all` permission on the entity of the storage, or on all the entities.

Some rules call functions of `src/casbin.rs` of the `chimitheque_db` project, with the item id, e.g. `matchStorageIsInEntity` or `matchStoreLocationHasStorages`: a store location with storages can not be deleted. A function that fails, e.g. on an unknown id, refuses the request.

### 3. The request body

Casbin can not see the request body. Each handler of `src/handlers` checks it before saving:

- the data is sanitized and validated by the `sanitize_and_validate` functions of the `chimitheque_types` project, e.g. a valid CAS number or a positive quantity;
- the ids it refers to must exist (`refuse_missing_references` in `src/utils.rs`);
- prohibited actions are refused (`refuse_if` in `src/utils.rs`), e.g. deleting a product, an entity or a store location still in use, a duplicated person email, a store location moved inside itself or to another entity, a change of a storage history row;
- what the person may write (`src/authorization.rs`):
  - the admin permission can not be given or removed: admins are set at startup;
  - managers are set on the entities, by an admin, and their permissions can not be changed;
  - a non-admin can only give permissions on, and add people to or remove them from, the entities they manage;
  - a storage or a store location can only be written in an entity the person can write.

### 4. The database

The `chimitheque_db` project assumes correct data. The lists (`get_products`, `get_storages`, `get_store_locations`, `get_people`, `get_entities`, `compute_stock`) only return what the person can read, from their permissions; the restricted products only to the people who can read them (`person_can_read_restricted_products` in `src/permission.rs`). The database schema is the last safety net: a database error means that a check is missing in the code.
