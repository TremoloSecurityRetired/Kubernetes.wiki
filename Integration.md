# Kubernetes Integration
Kubernetes 1.3 doesn't have an internal "user" or "group".  Each request is independent (except for service accounts which is our of scope).

## OpenID Connect (OIDC) Claims w/RBAC
Method 1 uses OIDC in conjunction with the RBAC authorization model.  
![OIDC with RBAC](https://www.gliffy.com/go/publish/image/10978305/L.png)

1.  The user attempts to access ScaleJS Token
2.  OpenUnison requires the user to login
3.  User submits their credentials (could be username/password, totp, cert, etc)
4.  OU validates the credentials against its internal Virtual Directory
5.  The internal virtual directory returns the user's attributes and groups
6.  OU generates a bearer token that is presented to the user in their browser
7.  The user calls kubectl with --token==token_from_step_6
8.  kubectl embeds the token in each request using the OAuth2 Bearer format (Authorization: Bearer token_from_6)
9.  The API server uses the token to call OU's JWT endpoint
10.  OU generates a JWT with the user's name and groups
11.  Kubernetes RBAC implementation is used to determine if the user has the rights to execute the request
12.  Report the results to the user 

### Actors
1. User - Human with access to roles in kubernetes
2. OpenUnison - IdP/Provisioning Engine/WAM
3. ScaleJS Token - AngularJS application hosted in OpenUnison for displaying authentication tokens
4. Internal Virtual Directory - OpenUnison's interface to LDAP directories, dbs, etc for attributes and roles
5. kubectl - CLI for working with Kubernetes
6. API Server - Kubernetes API Server

### OpenUnison Assumptions
1.  OU connected to at least one directory
2.  OU deployed with ScaleJS token (and maybe ScaleJS Main?)
3.  OU deployed with the OIDC AuthMech and JWT service
4.  OU configured with SSL "want" for mutual TLS between the API server and OU

### Kubernetes API Server Assumptions
1.  Enable RBAC
2.  OIDC enabled

## OpenID Connect w/WebHook
Method 2 uses OIDC in conjunction with an external webhook.  
![OIDC with WebHook](https://www.gliffy.com/go/publish/image/10978351/L.png)

1.  The user attempts to access ScaleJS Token
2.  OpenUnison requires the user to login
3.  User submits their credentials (could be username/password, totp, cert, etc)
4.  OU validates the credentials against its internal Virtual Directory
5.  The internal virtual directory returns the user's attributes and groups
6.  OU generates a bearer token that is presented to the user in their browser
7.  The user calls kubectl with --token==token_from_step_6
8.  kubectl embeds the token in each request using the OAuth2 Bearer format (Authorization: Bearer token_from_6)
9.  The API server uses the token to call OU's JWT endpoint
10.  OU generates a JWT with the user's name and groups
11.  Kubernetes calls the OU webhook implementation with the user's information from the JWT
12.  OU makes a decision based on the user's attributes/groups/etc and reports the decision back to API Server
13.  The API server returns the results to kubectl
14.  Kubectl reports the results back to the user

### Actors
1. User - Human with access to roles in kubernetes
2. OpenUnison - IdP/Provisioning Engine/WAM & WebHook implementation
3. ScaleJS Token - AngularJS application hosted in OpenUnison for displaying authentication tokens
4. Internal Virtual Directory - OpenUnison's interface to LDAP directories, dbs, etc for attributes and roles
5. kubectl - CLI for working with Kubernetes
6. API Server - Kubernetes API Server

### OpenUnison Assumptions
1.  OU connected to at least one directory
2.  OU deployed with ScaleJS token (and maybe ScaleJS Main?)
3.  OU deployed with the OIDC AuthMech and JWT service
4.  OU configured with SSL "want" for mutual TLS between the API server and OU
5.  OU configured with the WebHook service

### Kubernetes API Server Assumptions
1.  OIDC enabled
2.  WebHook for authorization enabled