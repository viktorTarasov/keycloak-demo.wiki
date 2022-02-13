# Get know keycloak
## Docker compose
### Commands to start / logs / refresh / down
```
docker-compose up -d
docker-compose logs -f
docker-compose up --force-recreate --no-deps -d gatekeeper
docker-compose down
```

### Keycloak accounts
* Master (keycloak admin): admin / admin
* User "ADMIN" group: tony / tony

### Network
(hint: localtest.me is resolved in 127.0.0.1)

* Direct application "demo":
  * direct access: localhost:8180 or localtest.me:8180
  * Docker network: demo:80

* Protected app "demo":
  * localtest.me:4180

* Keycloak:
  * localtest.me:8080

## Hints
* Start with `docker-compose up` command (in non-detached mode)
* Open keycloak admin console `http://localtest.me:8080/auth/admin/`
* Check configuration of the _Demo_ client:
  * Settings:
    * Client Protocol: `openid-connect`
    * Access Type: `confidential`
    * Valid Redirect URIs: `http://localtest.me:4180/*` 
  * Credentials:
    * Client Authenticator: `Client ID and Secret`
    * Secret
      * Regenerate Secret
      * Copy value (ex. `95j1rTgYXaJJp9RM8U4Ei4cD5xR4AKWG` )
  * Users:
    * Add/Check user Tony ![Add user Tony](/assets/images/keycloak-create-user-Tony.png)
![image](https://user-images.githubusercontent.com/250674/153759944-5f7538a5-e063-40b3-a450-36226225f152.png)
