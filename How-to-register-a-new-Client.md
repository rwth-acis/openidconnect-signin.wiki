# How to register a new client
Currently, we are trying to find a way how you as a user can create and manage your own clients. Unfortunately, it is not possible restrict the access of you to only these clients you have created. That's why at the moment the only way to create a client is to ask one of our administrators to create a new one for you. We are working on a better solution.

To reduce the amount of time consuming requests regarding the specification of your new clients, please give us the following information or just copy and fill in the following part:
> Note that we have a client that can be used for local tests of your service. So if you just want to perfom some local tests, please ask the administrator for this client

```
I would like to register a new client for my service <your-beautiful-service-name>
-----
ClientID: 

Authorization Flow: 

Redirect URIs:
-----
```
In most of the cases, these information should be enough for your client. If you do not know what you should enter here, here is a short explanation of what we need to know from you:

* **ClientID:** The ClientID is a unique identifier of your new client. It is passed to Keycloak during the login attempt, so that Keycloak knows to which client the user wants to login. The ID can contain numbers, characters and special signs like `-_*`, but please keep it simple and choose a meaningful ID such as the name or an abbreviation of the name of the service.
* **Authorization Flow:** This is the type of flow your service uses to contact Keycloak during the login attempt. If you use the [openidconnect-singin](https://github.com/rwth-acis/openidconnect-signin) button or the [las2peer-frontend-statusbar](https://github.com/rwth-acis/las2peer-frontend-statusbar) then you usually use the `Implicit Flow`. Otherwise, your services might have implemented the `Authorization Code Flow`, which has more communication between the service and Keycloak. There are some more possible authorization flows, but these are the two which are usually used.
* **Redirect URIs:** To ensure that Keycloak will redirect the authenticated user back to your service, it needs to know where the user should be redirected to. The exact URI is specified in the authentication request, but Keycloak has to verify them. Thus, all redirect URIs which should be accepted have to be registered at Keycloak. We need all the URIs which should be accepted. It is also possible to use the whildcard `*` to allow multiple URIs with the same prefix. For example `212.77.4.4:1661/my/path/*` would enable redirects to all upcoming paths such as `212.77.4.4:1661/my/path/welcome.html`. But, do not register only the wildcard as redirect URI!

There are many more options that can be configured for the client, e.g. some more authentication flows or the access type of the client(a client that uses implicit flow will be a public client, a client using the code flow will be confidential). So if you want some more specific configuration, just write it to our administrators together with the three information given in the box.  