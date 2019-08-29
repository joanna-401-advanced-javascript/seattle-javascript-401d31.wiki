## Role-Based Access Control (RBAC)
* Assigns system access to users based on their role.
   * Roles has specific permissions and can perform certain actions.
   * Roles have different levels of access.
* Benefits
   * Gives control over resource use and prevents unauthorized access
   * Repeatable assignments of access rights
   * Easy to audit user rights and correct issues
* Types of users
   * Account owner = has full permissions
   * Account user = is assigned specific role by account owner
* Types of roles
   * Multiple product roles: can have full access or read-only access
   * Custom roles: can assign different permissions for different products

### Other alternatives/variations of RBAC
* Access Control Lists
   * Defines access to a specific object based on user or user group
* Attribute-Based Access Control
   * Policy-based access control
   * Uses variety of attributes, e.g. department, location, type of access required
* These options can increase detailed control, but can also result in more effort to maintain the access control system.