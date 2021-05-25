# User

Within the admin console, the user section enables to view, manage and create new users. Depending on the amount of users, listing the users, by clicking `View all users` might take some time. By using the search bar, admins can filter the users by Username, Email, First or Last name. It is not possible to search for a user with a specific ID. On the right side, there are the two buttons `Unlock users` and `Add user`. The first one is to unlock all users which are temporary locked due to too many login attempts with invalid credentials. This is a functionality against Brute Force attacks and usually is disabled. It can be enabled in the **Realm Settings** under the section **Security Defenses**. The second button can be used to create a new user.

## User creation

To create a user, it is only necessary to select a username, which is unique. Note that this username can not be changed anymore, if `Edit Username` is not checked in the realm settings. After clicking on `save`, the user will be created and more options will show up.

Section **Details**:
- `ID`: This is the ID of the user, which will also be shown as **sub** in the userinfo and ID token. The ID will be randomly created by Keycloak and it is not possible to change it. To create a user with a specific ID, it has to be created in the database directly. To do so, have a look at section [Database](https://github.com/rwth-acis/openidconnect-signin/wiki/The-Keycloak-Database).

- `Username` (required): The username of the user, which was selected before. It can not be changed from the admin console if it is not enabled in the realm settings.
- `Email`: The email address of the user. Note that Keycloak checks if the address has the form `something@something`. It does not perform further checks.
- `First Name`: The first name of the user.
- `Last Name`: The last name of the user.
- `User Enabled`: If selected, the user is enabled and the user credentials can be used to perform a login. If it is set to `off`, the user will get the information that the account is disabled and they have to contact an admin. If the user is logged in somewhere, all its sessions will be closed.
- (`User Temporarily Locked`: Indicates if a user has performed too many login attempts and is banned for the specified amount of time. It is only visible, if the Security Defense is enabled in the realm settings.)
- `Email Verified`: If selected, the email address is verified by the user. This will automatically switch on, if the user has verified its address during the first login or after the registration. 
- `Required User Actions`: Enables to select a list of actions that the user has to perform after a login. This could be a change of the password, verification of the email address or similar settings.
- `Impersonate User`: This button enables to use the user credentials to login within the specific realm. If the user is registered in the same realm as the admin, the admin will be logged out.

Section **Attributes**:

Here, the admin can specify some attributes of the user in form of Key-Value pairs. These attributes can be requested by clients within the userinfo and ID tokens, if they are added to the client scope with a correct mapper.
If the User is imported from an external database, such as LDAP, the user will have some attributes, which link the user to the entry in the database. In case the user was imported from an LDAP, it will have the attributes `LDAP_ENTRY_DN`, `LDAP_ID`, `creatTimestamp` and `modifiedTimestamp`. The important one, so that the entry of the user will be found in the LDAP by Keycloak, is the `LDAP_ID` attribute. The LDAP_ID will contain the attribute of the user in the LDAP database, that was defined in the setup of the LDAP with the `UUID LDAP attribute` option. If the value of the user attribute is not the same as the `UUID LDAP attribute` of the user in the LDAP, Keycloak will not find the user in LDAP anymore and the user will not be able to log in anymore.

## Realm Roles and Groups

Realm Roles and Groups are ways to give users specific permissions in the admin console of Keycloak or to pass information about the user to the client. The roles of a user can be requested by a client in the userinfo and ID token and can be used to give or restrict permissions of users with a specific role within the service.
Roles can be created in the admin console in the section **Roles**. Every realm has two default roles, `offline_access` and `uma_authorization`, which are also default roles (roles that every user will have after their creation automatically). To create a new role, click on **Add role** on the right side. After selecting a name and an optional description, admins can create and add attributes, in form of a key-value pair, to the role. If user which are assigned to this role shoud automatically be assigned to other roles too, admins can check the `Composite Roles` option. If it is set to _on_, the page will expand and show a list, which present all realm roles, which can be bound to the current role. Additionally, it is possible to assign client roles that where defined in the clients during the creation. Important client roles are those of the 'client' realm-management. It contains all roles and thus all permissions that are necessary for specific parts within the admin console. By using this, it is also possible to restrict the access of a user to only parts of the admin console, like viewing and managing clients.
Groups are used to bundle a set of roles and to organize the user of Keycloak. The creation of a group is similar to the creation of a role. Each group can have a set of attributes and a set of roles, which will be assigned to every user that will be added to the group. 
Technically, Composite Roles and Groups are the same. However, groups should be used to organize the users regarding their role in the organization and, based on this, to assign multiple roles to a set of user at once. Composite Roles on the other hand should be used to apply a permission model to a set of applications and services. 
Long story short:
- To give users permissions within a service, create a role for it. 
- If multiple permissions should be bundled, create a composite role with all the roles of the different clients. 
- If there is a Group of users within the organization, that should be bundled and get a set of roles, then a Group is the way to go.