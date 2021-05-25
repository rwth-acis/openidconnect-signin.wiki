# User Federation
Besides its own database, Keycloak can use external user databases to authenticate user. For each user, Keycloak can generate an user entry within its own database with most of the account information. However, the users password will not be stored. Thus everytime a user logs in, the credentials are checked with those that are stored in the external database which requires a permanently availability of it.  Out of the box, Keycloak supports LDAP and Active Directory. Since we use a LDAP server, the following will only contain information about the setup of the LDAP connection. The setup can be performed by an admin within the admin console in the section **User Federation**.

## LDAP Connection setup
To setup a connection to a LDAP server, `'ldap'` has to be chosen as provider. After selecting it, the next page will show a large amount of settings. Here the most important and interesting ones:
* `Console Display Name`: (optional) The name of the LDAP connection in Keycloak that will be shown in the admin console.

* `Priority`: The priority of this LDAP connection in comparison to others. Keycloak will look up the user at the LDAP connection with the lowest priority first. If you have only one connection, this value should be `'0'`. Do not change it, if there is not more than one external database.
* `Import Users`: Enable or Disable the import of the user into the database of Keycloak from the external database. If it is set to `'on'` Keycloak will create a user entry for each user when the user logs in for the first time. 
* `Edit Mode`: Defines if changes of the user within the database of Keycloak should be synced back to the LDAP server, so that the userinformation will be changed there too. Possible settings are:
  *  `READ_ONLY`: users will be imported to the database of Keycloak but it will not be possitble to change the account information of them

  *  `WRITABLE`: users will be imported to the database of Keycloak and any change of the userinformation should be synced back to the LDAP server on demand
  *  `UNSYNCED`: users will be imported to the database of Keycloak and it should be possible to change account information, but they should not be synced back to the LDAP server, so that the information are only changed in the database of Keycloak.
* `Sync Registrations`: Enables or Disables the creation of LDAP entries for user that create an account at Keycloak.
* `Vendor`: The LDAP provider. This is only a help for the upcoming settings, since it sets default values for them and creates correct mappers based on the setup of the user databases of these vendors. In our case, we have to choose **'Other'**.
* `Username LDAP attribute`: The LDAP attribute that should be used as username in Keycloak. In our case **'uid'** (default).
* `RDN LDAP attribute`: The RDN/top level attribute of the users within LDAP. In our case **'uid'** (default).
* `UUID LDAP attribute`: The LDAP attribute that is used as unique identifier within LDAP. In our case **'uid'**. This has the reason that it made the migration to Keycloak easier. It will be mentioned in the section about the [database of Keycloak](https://github.com/rwth-acis/openidconnect-signin/wiki/The-Keycloak-Database). However, it can be set to any unique LDAP attribute.
* `User Object Classes`: objectClass attributes of users in LDAP. In our case **'inetOrgPerson, organizationalPerson'** (default).
* `Connection URL`: The URL or IP adress of the LDAP server. It starts with **'ldap://'** followed by the URI or IP address.
* `Users DN`: The distinguished name (DN) of the parent of the user entries. If the user have 'uid=alice,ou=user,dc=awesome' the field should contain 'ou=user,dc=awesome'.
* `Bind Type`: Defines the authentication method that should be used. `'none'` uses no authentication, `'simple'` uses the DN of an admin and a password to authenticates at LDAP. In our case **'simple'**(default).
* `Bind DN`: The distinguished name (DN) of the admin entry that should be used for authentication.
* `Bind Credential`: The password of the admin that should be used for authentication.

## Mapper
Each connection to an external database has its own mappers. The mappers map information from the external database (e.g. a LDAP attribute) to userinformation (e.g a user attribute or a role) within the Keycloak database. There are some predefined mappers for user attributes, such as first name, email and username. 
It might be that the default mappers map the wrong LDAP attribute to a user attribute. In our case, the default mapper _'first name'_ maps the `cn` LDAP attribute to the `firstName` attribute of a user, which results in the situation, that user have a couple of digits as firstName attribute, but not their correct name. Thus, when setting up our LDAP connection, we have to change the LDAP Attribute to `givenName`, which is in our LDAP the value for the first name of a user. 
Mappers can be changed by editing the respective LDAP connection within the admin console under the section **User Federation**. Within the settings of the LDAP connection within the **Mapper** section all mappers can be found. By clicking on the name of the 'faulty' mapper, their map values can be adapted. 