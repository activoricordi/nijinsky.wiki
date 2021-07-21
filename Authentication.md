All the platform authentication is managed using the RedHat JBoss Keycloak. 



## Keycloak Authentication Server

This file stores the environment values .env
This file stores the SSO value **config/keycloak/apicurio-realm.json**. The configuration is identify by a Keycloak realm to use for authentication.
This file stores the SSO realm configuration values for microcks **config/keycloak/microcks-realm.json**

APICURIO_KC_AUTH_URL

```yaml
keycloak:
    image: jboss/keycloak:10.0.1
    container_name: microcks-sso
    ports:
      - "18080:8080"
    environment:
      KEYCLOAK_USER: "admin"
      KEYCLOAK_PASSWORD: "admin"
      KEYCLOAK_IMPORT: "/tmp/microcks-realm.json"
      KEYCLOAK_FRONTEND_URL: "http://docker.for.mac.localhost:18080/auth"
    volumes: 
      - "./keycloak-realm/microcks-realm-sample.json:/tmp/microcks-realm.json"
```