# [Feature] Admin API and roles

## Motivation

Additionally to resource-specific permissions that apply to all users, app would benefit having an administrative API.
This admin-only API could allow administrator to
- manage resources common to all users (e.g: ingredients, translations, shelves)
- execute long running tasks related to application maintenance
- access other users / groups private resources for troubleshooting purposes

In order to simplify the developer's job, access to each administrative endpoint must be delegable. Endpoint is associated to its own permission, that can be granted to any user, either directly, either with a batch of permissions through a role.

## REST API endpoints

### Create role in application

**Endpoint**

```
POST /roles
```

**Payload**

```json
{
  "name": "Ingredients manager",
  "description": "Delete the rights to administrate application ingredients"
}
```

**Output**

```json
{
  "id": "f2910c934c594ed189b8f84ce6ab1a7d",
  "name": "Ingredients manager",
  "description": "Delegates permissions to administrate ingredients"
}
```

### List application roles

This endpoint is used to browse roles that can be assigned to a user.

**Endpoint**

```
GET /roles/{roleId}/permissions
```

**Output**

```json
[
  {
    "id": "d49c9c9e86cc45ebb25ac8c45d53c072",
    "name": "Admin",
    "description": "Give full rights to administrate application"
  },
  {
    "id": "f2910c934c594ed189b8f84ce6ab1a7d",
    "name": "Ingredients manager",
    "description": "Delegates permissions to administrate ingredients"
  }
]
```

### List permissions associated to a role

```
GET /roles/{roleId}/permissions
```

```json
[
  {
    "id": "ingredients:create",
    "description": "Create new ingredients"
  },
  {
    "id": "ingredients:update",
    "description": "Update existing ingredients"
  }
]
```

### Add permission to a role

```sh
POST /roles/{roleId}/permissions
```

```json
{
  "permissionId": "ingredients:delete"
}
```

### List user roles

This endpoint allows listing roles for a user. A user should be able to access its own roles list, and an admin the role list of everyone.

```sh
GET /users/{userId}/roles
```

```json
[
  {
    "id": "d49c9c9e86cc45ebb25ac8c45d53c072",
    "name": "Admin",
    "description": "Give full rights to administrate application"
  }
]
```

### Grant role to a user

```
POST /users/{userId}/roles/{roleId}/grant
```

### Revoke user role

```
POST /users/{userId}/roles/{roleId}/revoke
```

### List all user permissions

```
GET /users/{userId}/permissions
```

```json
[
  {
    "id": "ingredients:create",
    "description": "Create new ingredients",
    "granted_by_roles": [
      "f2910c934c594ed189b8f84ce6ab1a7d"
    ]
  },
  {
    "id": "ingredients:update",
    "description": "Update existing ingredients",
    "granted_by_roles": [
      "f2910c934c594ed189b8f84ce6ab1a7d"
    ]
  },
  {
    "id": "ingredients:delete",
    "description": "Delete ingredients",
    "granted_by_roles": [
      "f2910c934c594ed189b8f84ce6ab1a7d"
    ]
  }
]
```

## Implementation

There are 2 types of role-protected endpoints:
- Admin endpoints that requires specific permission (e.g: `POST /ingredients` with permission `ingredient:create`)
- Private endpoint where having admin permission allows bypassing verification mechanism (e.g `GET /users/{userId}/roles`)

### Requires admin permission

If user performing request does not have expected permission, `RequiresPermission` dependency rejects requests with `HTTP 403`.

```python
INGREDIENT_CREATE_PERMISSION = Permission(
  name="ingredient:create",
  description="Allows creating ingredients"
)

@router.post("/ingredients", dependencies=[RequiresPermission(INGREDIENT_CREATE_PERMISSION)])
async def create_ingredient_endpoint():
   """Create new ingredient"""
```

### Bypass resource specific permission

If user performing request does not have admin permission, a boolean variable indicates it and it is up to endpoint to decide how to behave if current user does not have admin permission.

```python
ROLE_READ_PERMISSION = Permission(
  name="roles:read",
  description="Allows reading users roles"
)

@router.get("/users/{userId}/roles")
async def list_user_roles_endpoint(userId: str, is_endpoint_admin: bool = AdminPermission(ROLE_READ_PERMISSION)):
   """Create new ingredient"""
   if not is_endpoint_admin:
      ensure_current_user(userId)
```