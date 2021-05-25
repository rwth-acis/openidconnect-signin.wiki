# General
[Keycloak](https://www.keycloak.org/) is an open-source identity and access management service, that contains many features for user and access management. It supports the standard protocols [OpenID Connect](https://openid.net/connect/), [OAuth 2.0](https://oauth.net/2/) and [SAML 2.0](https://www.oasis-open.org/committees/tc_home.php?wg_abbrev=security). We use it as central point for authentication to log in to our multiple services. Keycloak enables easy user management by which also enables the connection to Active Directory or LDAP. Furthermore it enables social login, so that user can use their GitHub, Google and similar accounts to get access to our services.
In the following are some basic information about the different parts of Keycloak together with some information about the setup of the features and how or what we use in our projects. If you want further information about each topic and other features of Keycloak, have a look at [the official Docs of Keycloak](https://www.keycloak.org/documentation), which are well structured and mostly easy to understand. At the end there will be some information about the Structure of the database, which can be handy in some cases. Have fun!
* [Realms]()
* [Clients]()
* [Identity Provider]()
* [User Federation]()
* [User]()
* [The Keycloak database]()