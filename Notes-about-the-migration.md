# General information
In oder to have a centralized point of authorization, we use [OpenID Connect](https://openid.net/connect/) in many of our services. OpenId Connect is a protocol on top of OAuth 2.0 for authentication and authorization of users. As an OIDC provider, we used MITREid for some time, but due to the fact that it is only maintained on a volunteer basis and had some missing functionalities, we decided to migrate to [Keycloak](https://www.keycloak.org/). 

There were some reqiurements for the final migration that had to be fulfilled:

- Migration of all clients, whithout changes in the client ID, client secret and redirect URIs
- Migration of all users, without changing the 'sub' given in the userinfo or by the ID token
- Connection of Keycloak with our LDAP server

To ensure that all of this was fulfilled and without any lost of data, I tested this on a local Keycloak instance running in a Docker container together with a MySQL instance, which contained the database of Keycloak. I used Keycloak version 12.0.4, which is also the version that we are now using in production. 

# Client migration
The client migration was relatively easy compared to the the migration of users. For the clients, I could make use of a Python module [python-keycloak](https://python-keycloak.readthedocs.io/en/latest/) that gives you access to the Keycloak API in Python code. Using this, I wrote a simple script that created the clients at Keycloak with all given values and settings. I got the values from `.csv` files exported from our MITREid database. Since the settings of clients differ from MITREid and Keycloak, it took some time to find the correct values and the correct tables in the database. Additionally, Keycloak requires to strictly follow the rules of the OIDC specification, which is why some URIs of the MITREid clients had to be adapted before they could be created at Keycloak. 

Some notes about the client migration:
- the preparatory work took around approximately **8 to 10 hours**, while most of the time was used for finding the correct mapping of the settings from MITREid to Keycloak
- we had **116 clients** that were be migrated
- the migration itself took around **5 minutes** (assumed, not measured)

# User migration
The user migration was much more complex. The reason for this was that Keycloak does not provide a functionality that enables to change the 'sub' value of a user, which is provided in the ID tokens and at the userinfo endpoint. This 'sub' value is the ID of the user in the Keycloak database which is set to a randomly generated value when the user is created. In the end, the only way that I have found to set the ID of the user was to add the user to the database directly and not via the admin console or the API. 
Additionally, Keycloak should be connected to our LDAP server, which is quite easy to set up (look [here](https://github.com/rwth-acis/openidconnect-signin/wiki/User-Federation#ldap-connection-setup) or at the [official docs](https://www.keycloak.org/docs/latest/server_admin/index.html#_user-storage-federation)). The connection enables to import all users into the Keycloak database. This includes all attributes of the user and is an easy method to let them keep their credentials, since Keycloak contacts the LDAP server everytime an imported user tries to log in. 
To enable the import of users from the LDAP and to set the ID of the users, the only method was to insert the user with their specific ID into the database in a way that Keycloak recognizes them as users which are already imported from the LDAP. To realize this, I had to find out how users are imported into the database and how their connection to the LDAP server was realized, which was quite time consuming. (For the exact way to do it, have a look at [these instructions](https://github.com/rwth-acis/openidconnect-signin/wiki/The-Keycloak-Database#user-creation-with-connection-to-ldap)). Afterwards I wrote a second Python script, that added only necessary information about the users to the database of Keycloak directly. The information about the users were given in a `.csv` file again, which was exported from the MITREid database. As described in the instructions, it required a sychronization of the Keycloak database with the LDAP server to finally import the remaining user attributes and everything else from the LDAP which can be done in the admin console.

Some notes about the user migration:
- the preparatory work took approximately **20 hours** of work, while most if it was to figure out how to change/set the ID of the users and how users had to be added to the database properly, so that they are recognized as imported users from LDAP.
- we had **4206 users** that were imported
- it took around **30 minutes** too add all necessary information to the database and a couple of minutes for the synchronization with the LDAP