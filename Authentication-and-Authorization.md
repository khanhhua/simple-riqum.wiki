## Authentication

Users login using email and password. If authenticated, an RSA signed JWT access token is generated and returned to user. The token is valid for an hour.

Ideally the password is hashed before being sent to server. But it’s plain for now.

Access tokens are signed with an asymmetric RSA private key securely stored in authentication source. Only the public key needs to be distributed at public facing servers. Therefore multiple incoming requests can be verified without overloading the authentication system.

## Authorization
Platform users and admins are assigned roles, namely: “user” and “admin”. Resources have an attribute to indicate the owner.

Individual resources are associated with a given URI, accessible over HTTP. To reduce the number of unnecessary database queries for well resources (e.g. the current user), URIs to these resources are white-listed and kept inside JWT.

For platform admins, as they can access everything, the only condition to check is the existence of role “admin” in their JWT. For platform users, it is inevitable that database queries be made to check for the owner attribute.