
Enpoints:
- Login `/<version>/auth/login/<provider_type>/<provider>`: 
    
  Exemple:
    - `/v1/auth/login/internal/basic/`: basic auth login/password
    - `/v1/auth/login/oidc/google/`: oidc flow for google. this page redirects to google oidc login page.

  Id providers flow 
    - OIDC
      - `/v1/auth/flow/oidc/google/exchange-code`: exchange the code provided by the client with the tokens
      - `/v1/auth/flow/oidc/google/revoke`: revoke the tokens

- Logout: 
  - `/<version>/auth/logout/`: logout page
 

Authentification: 

```mermaid
flowchart TB
  subgraph "Authentification"
    direction TB
    A["hit at /< version >/auth/login/< provider_type >/< provider >/"] --> B[Grab the provider]
    B --> C[pass payload to the provider]
    C --> D[**provider flow starts**]
    D --> E{flow is done ?}
    E -- YES --> F[create and return JWT]
    E -- NO  --> G[return provider payload]
  end

  subgraph "Ressource access"
    direction TB
    AA["hit at /< version >/< ressource access >"] --> BB[parse JWT]
    BB --> CC{JWT valid ?}
    CC --No --> FF[return http.StatusUnauthorized]
    CC --Yes--> DD[check permission for user]
    DD --> GG{allowed ?}
    GG --YES--> EE[access ressource or execute operation]
    GG --NO--> HH[return http.StatusUnauthorized]

  end
```



