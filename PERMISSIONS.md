# Chimithèque permission policy

## Forword: users creations

In Chimithèque users are not created manually but are instead created automatically when they first log in. The login endpoint is protected by an IAM service.\

After a first successful login, a users has no permissions by default and is not affiliated with any entity. He has then no rights on the application.\

An admin or a manager can then grant him permissions and affiliation.

## Permissions

Permissions are stored in the database in the `permissions` table.\

- `permissions.person`: person ID
- `permissions.permission_name`: permission name (e.g. `borrow`: `b`, `read`: `r`, `create/update/delete`: `w`, `all`: `all`)
- `permissions.permission_item`: permission item (e.g. `rproduct`, `product`, `storage`, `store_location`, `all`)
- `permissions.permission_entity`: permission entity ID (e.g. `6`, `all`, `None`)

Note: the `borrow` permission is not used yet.\

Look at `src/resources/shema.sql` file of the `chimitheque_db` project for the detailed database schema.\

So the permission table defines *who* `permissions.person` can do *what* `permissions.permission_name` on *which* item `permissions.permission_item` in *where* `permissions.permission_entity`.\
`permissions.permission_entity` can be `all`, a specific entity ID or Null (when this is not relevant).

## Users entity affiliation

Users entity affiliation are stored in the database in the `peopleentity` table.\

## Admins and managers

### Definition

Entity managers are stored in the database in the `entitypeople` table. A user can be an entity manager for multiple entities.\

Admins are created at application startup and their (non changeable) permissions are:
- `permissions.permission_name`: `all`
- `permissions.permission_item`: `all`
- `permissions.permission_entity`: `all`
This is how to find admins.

Managers are created by admins and their (non changeable) permissions are:
- `permissions.permission_name`: `all`
- `permissions.permission_item`: `all`
- `permissions.permission_entity`: the ID of the entity
This is how to find managers, plus in the `entitypeople` table.

Code references:
- `set_person_admin` in `src/person.rs` of the `chimitheque_db` project for admins
- `set_entity_manager` in `src/person.rs` of the `chimitheque_db` project for entity managers

### Rights

1. Admins have full access to *all resources* and can perform *any action* on *any item* on *any entity*.
2. Managers have full access to *all resources* and can perform *any action* on *any item* on *their entity only*.

-> Entities can be only created by admins.
-> People can be affiliated with entities and have permissions set by admins or managers.

## Regular users

Other user have their permissions defined by the `permissions` table. They can be changed by `admins`` or entity `managers`. Managers can change permissions for the people in their entity only.

## Examples

| permission_name | permission_item | permission_entity | effect |
| :--- | :---: | ---: | :--- |
|`all` | `all` | None | the user is an admin |
|`all` | `all` | 6 | the user is manager of entity with ID 6 |
|`r` | `product` | None | the user can read the products, `permission_entity` is not relevant, products does not belong to any entity |
|`w` | `storage` | 6 | the user can write the storages in entity with ID 6 |
