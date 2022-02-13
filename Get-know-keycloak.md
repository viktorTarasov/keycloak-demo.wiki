# With Docker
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
* Start with `docker-compose up -d` command (in detached mode)
* Open keycloak admin console `http://localtest.me:8080/auth/admin/`
  * Check configuration of the _Demo_ client:
    * Settings:
      * Client Protocol: `openid-connect`
      * Access Type: `confidential`
      * Valid Redirect URIs: `http://localtest.me:4180/*` 
    * Credentials:
      * Client Authenticator: `Client ID and Secret`
      * Secret
        * **_Regenerate Secret_**
        * Copy value (ex. `95j1rTgYXaJJp9RM8U4Ei4cD5xR4AKWG` )
    * Users:
      * _Tony_
        * Add/Check user _Tony_
![image](https://user-images.githubusercontent.com/250674/153759944-5f7538a5-e063-40b3-a450-36226225f152.png)
          * **_Save_** 
        * Credentials
          * new password values
          * uncheck _Temporary_
          * **_Set Password_**
* Update _docker-compose.yml_:
  * _gatekeeper_ service (update client secret value):
     * `OAUTH2_PROXY_CLIENT_SECRET: "95j1rTgYXaJJp9RM8U4Ei4cD5xR4AKWG"`
* restart gatekeeper:
  * `docker-compose up --force-recreate --no-deps -d gatekeeper`    

## Test
* Open protected application `http://localtest.me:4180/`
  * browser redirected to User credential prompt of Keycloak:
![image](https://user-images.githubusercontent.com/250674/153760912-1a6d06e8-f61d-4192-8e21-866944fd1ab3.png)
  * Use _Tony_'s credentials
  * **_Sign In_**
![image](https://user-images.githubusercontent.com/250674/153760974-a3f00788-33e2-4006-9eaa-6983aa81a520.png)
  * Protected application shows the HTTP headers

# With packages
## Keycloak
* Download from `https://github.com/keycloak/keycloak/releases/download/16.1.0/keycloak-16.1.0.tar.gz`
* Install
  ```
  $ tar -xzf keycloak-16.1.0.tar.gz
  $ cd keycloak-16.1.0/
  $ ./bin/standalone.sh -Djboss.socket.binding.port-offset=200    # start with +200 for the default port numbers
* Configure
  * create _admin_ user
  * login to 'Admin Cosole'
  * create realm
![image](https://user-images.githubusercontent.com/250674/153767331-d4e56d7e-9017-4774-8eea-aa1bb4bd290f.png)
  * create client _demo_ 
 



  ``` 
 