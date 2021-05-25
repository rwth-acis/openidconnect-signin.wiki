# Realms
Realms are isolated structures within one Keycloak instance. Each realm can contain a set of users, clients, roles and groups and no realm has access to the ressources of an other realm. So in a scenario where we have a realm 'realm_A' with user 'Alice' and a second realm 'realm_B' with client 'awesome_client', Alice will not be able to log into the service that is registered as awesome_client at realm_B, because the user Alice does not exist in there. Thus, realms are useful if you want to separate multiple areas of one organisation in one Keycloak istance.
As mentioned, each realm has its own roles and thus its own realm admins, which can manage realm settings, clients and user, and additionally each realm has an own admin console that is used to manage the ressources. One exception of the separation of ressources are the admin users of the so called 'Master' realm.

## Master realm
The 'Master' realm is the first realm that is created automatically when you set up Keycloak. It is at the highest level of the hierarchy and should be used to manage other realms. Admins of the master realm have full access to all other realms and its ressources (One note here: They have full access through the admin console of the master realm. They can not log into other realms because, as mentioned, they do not exist there). It is recommended to not use this realm, except for those _super_ admins and also keep the list of them short. This prevents accidential changes within the wrong realm and also helps to follow the idea of a clear distinction.

## Realm creation and settings
Realms can only be created by the _super_ admins of the master realm. The creation can be done in the admin console by hovering with the cursor over the realm name and click on **Add Realm**. After picking a name for the new realm, it gets created and the admin can set further realm settings in the admin console under **Realm Settings**. Realm admins will also have access to the realm settings. The most important are in the sections **General**, **Login**, **Themes** and **Tokens**:

* The section **General**: Here the admin can set the Name of the realm and do also some configuration of the look of the login page. 
  * `Display name`: This changes the name in the tab of the login page. Within the tab, it will say 'Sign in to <display name>'

  * `HTML Display name`: Here the admin can do some HTML magic, to change the title that is visible above the box where the user will enter its credentials. If this field is empty, the title will just be the name of the realm.
  *  `Frontend URL`: If Keycloak should be reachable by a different URL than it is now, because of a redirect or something similar, you can specify a URL which should be used to contact Keycloak. The URL specified here will also be shown in the public protocol endpoint configuration at which the services get the endpoints for requests.
  *   `Endpoints`: By clicking on these two entries, the admin can view the 'OpenID Endpoint Configuration' and the 'SAML 2.0 Identity Provider Metadata', which provides information for the services that want to perform requests to Keycloak.
  
* The section **Login**:
  Here the admin can dis-/enable some options of the login page, such as the registration of new users by themself, verification of new users via   email or a link to reset the password if a user have lost its credentials.

* The section **Themes**:
Themes are the design of the webpages of Keycloak. In this section, the admin can choose the themes that should be used for the login page, account and admin console or how the emails of Keycloak should look like. Besides the `basic` and the `Keycloak` theme, which is the default one, we have added a `learning-layers` as theme, which provides some restrictions for the username and email address on the registration page. Additionally on this section, the option can be enabled to change the language of the login page. Note that not all languages are fully integrated and some parts (e.g in the account console) will still be in english.

* The section **Tokens**:
In this part, admins can make some changes to the tokens, such as enabling a signature algorithm or set the lifespan of the tokens. Since it would be quite much to explain every value, here are the ones that we have changed:
  * `SSO Session Idle`: This value sets the expiration time of a refresh token, which can be used to refresh the session and to request a new access token. This is possible until the value of `SSO Session Max` is reached.

  * `Access Token Lifespan`: As the name says, this is the usual expiration time of the access token.

  * `Access Token Lifespan for Implicit Flow`: In case that the implicit flow of OpenID Connect is used, usually the access token has a longer expiration time, which is why here, this value can be changed individually.