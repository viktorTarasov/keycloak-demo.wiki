# **_Get know keycloak_**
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

# With packages: keycloak-16.1.0, oauth2-proxy, httpd-cgi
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
  * create client _demo_ (look hints `Check configuration of the _Demo_ client:`)
    * change _Access Type_ to _confidential_ and **_Save_**.
      Tab 'Credentials' will appear.
    * Regenerate and copy _Secret_
  * create User _Tony_ (look hints `Check configuration of the _Demo_ client:`)

## oauth2-proxy
 * Install
```
   $ git clone https://github.com/oauth2-proxy/oauth2-proxy.git
   $ cd oauth2-proxy
```
 * Configuration
   * using `contrib/local-environment/oauth2-proxy-keycloak.cfg` as an example, create the configuration for _oauth2-proxy_ with _keycloak_:
     * application to protect `localtest.me:4181`
     * for keycloak provider:
       * client ID - _demo_
       * client secret - value saved during configuration of keycloak client _demo_
       * redirect URL for _oidc_ provider type
```
http_address="localtest.me:4181"
cookie_secret="OQINaROshtE9TcZkNAm-5Zs2Pv3xaWytBmc5W7sPX7w="
email_domains=["*"]
cookie_secure="false"
upstreams="http://localtest.me:9090"
pass_access_token="true"
skip_provider_button="true"

# keycloak provider
redirect_url="http://localtest.me:4181/oauth2/callback"
whitelist_domains=[".localtest.me:*"] # Required to allow redirection back to original requested target.

client_id="demo"
oidc_issuer_url="http://keycloak.localtest.me:8280/auth/realms/serious-realm"
client_secret="csKH9zc2MQaOhIkwIWzYsBGcH8AA7p4B"

provider="oidc"

# in this case oauth2-proxy is going to visit
# http://keycloak.localtest.me:9080/auth/realms/master/.well-known/openid-configuration for configuration
# provider_display_name="Keycloak"
#      OAUTH2_PROXY_WHITELIST_DOMAINS: "localtest.me:*"
#      OAUTH2_PROXY_OIDC_ISSUER_URL: "http://localtest.me:8080/auth/realms/serious-realm"
#      OAUTH2_PROXY_PROVIDER: "oidc"
``` 

 * Run
```
./oauth2-proxy --request-logging --config=./contrib/local-environment/my-oauth2-proxy-keycloak.cfg
```

## httpd-cgi
   _Docker image with apache in order to run minimal scripts via cgi_
 * Install
```
$ git clone https://github.com/hypoport/httpd-cgi.git
$ cd httpd-cgi
$ mkdir demo
# we use the same web application
# for that copy GIT project's _scripts_ and _vendor_ directories to _demo_ directory
#
# finally run docker image
$ docker run -d -p 9090:80 -v $(pwd)/demo/scripts:/usr/local/apache2/cgi-bin -v $(pwd)/demo/vendor:/usr/lib/perl5/vendor_perl hypoport/httpd-cgi
```

# Google provider, oauth2-proxy, httpd-cgi
## oauth2-proxy configuration
```
http_address="localtest.me:4181"
cookie_secret="OQINaROshtE9TcZkNAm-5Zs2Pv3xaWytBmc5W7sPX7w="
email_domains=["*"]
cookie_secure="false"
upstreams="http://localtest.me:9090"
pass_access_token="true"
skip_provider_button="true"

# Provider
provider="google"
redirect_url="http://localtest.me:4181/oauth2/callback"
whitelist_domains=[".localtest.me:*"] # Required to allow redirection back to original requested target.
 
client_id="123456789012-xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx.apps.googleusercontent.com"
client_secret="GOCSPX-YYYYYYYYYYY-XXXXXXXXXXXXXXX_"
```
## Google API
![image](https://user-images.githubusercontent.com/250674/153769988-6a2480f7-6850-4fe9-bbb1-eb7c8269dbfd.png)


# NGNIX
## Nginx As Reverse Proxy In Front Of Keycloak
   Martina Ivaničová article in 'Medium' [link](https://medium.com/itnext/nginx-as-reverse-proxy-in-front-of-keycloak-21e4b3f8ec53)
   * Nginx serving static content
   * Routing traffic to Keycloak
   * Keycloak with managed databases
   * Serving over HTTPS
   * Security fine tunning

[Here are](https://github.com/viktorTarasov/keycloak-demo/tree/master/martina-ivanicova-keycloak-nginx) tested _docker-compose.yml_ and _ngnix_ configurations (to be finished)
