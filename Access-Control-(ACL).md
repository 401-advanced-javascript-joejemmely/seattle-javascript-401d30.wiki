## Context
* **ACL:** Access Control List
* **RBAC:** Role-based access control

## RBAC
RBAC is a secure method of restricting account access to authorized users. This method enables account owners to add users and assign roles. Each role has specific permissions that Rackspace has defined. RBAC enables users to perform actions based on the scope of their assigned roles.

### Why
RBAC gives customers a greater degree of control over cloud resource use, with an additional layer of system security.

### Example of implementation - Rackspace
#### Users
RBAC has the following types of users:
* Account owner
  * Create new users, modify existing users, and delete users.
  * Make changes to contacts, including the billing contact.
* Account user

#### Multiple-product roles
* Full Access
* Read-only Access

#### Custom roles
* Product:admin
* Product:creator
* Product:observer