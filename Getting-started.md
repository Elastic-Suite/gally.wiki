# Installing Gally

## Requirements
In order to run Gally, you will need:

- Docker (>= 20.10) with the compose plugin
- 2 GB of available RAM/swap for the NodeJs build phase
- 10 GB of free disk space in order to build the docker images

## Run the application with docker on dev environment

### Local env requirements
In order to run Gally, you will need:

- Configure custom HTTP/HTTPS port 
- Disable/Shutdown any local service running on a concurrent exposed port of the application services
    - 80/tcp (HTTP), 443/tcp (HTTPS): Apache, Nginx or any HTTP running server

### Run the application with docker on dev environment

1. Fork the repository https://github.com/Elastic-Suite/gally
1. Clone your repository: `git clone git@github.com:USERNAME/gally.git`
1. Go in the project directory: `cd gally`
1. Checkout the version you want to use: `git checkout v2.1.0`
1. Init env var file:
    - `make .env`
    - Add optional env vars:
      - `SERVER_NAME`: Gally instance server name (default gally.localhost)
      - `HTTP_PORT`: Http port (default 80)
      - `HTTPS_PORT`: Https port (default 443)
1. (Optional) If you want ou can use **traefik** to route your docker applications: see [docker/compose/traefik.yml](https://github.com/Elastic-Suite/gally/blob/main/docker/compose/traefik.yml). As traefik will use the ports 443 and 80, you'll need to specify different port for gally in *.env* file (see previous step).
1. Build and run the application: `make up`
   This command
    - build the docker images, containers and volumes containers
    - copy the sources into the containers and configure their services
    - build the frontend NodeJS/React application
    - install the Gally database
1. [Optional] Add Gally sample data (catalogs made out of products and categories) :
    - Add composer package "gally/gally-sample-data package" `make composer c="require gally/gally-sample-data:[REQUIRED_VERSION]"`
1. Run fixtures:
    - Run sample data command `make fixtures_load`
      - answer “yes” to the first question
      - answer “yes” to the second question
1. Use/Create a admin account
   - If you added sample data you can use the default user to login on Gally (email: `admin@example.com`, password: `apassword`)
   - **Optional** Create a new user with `make sf c=gally:user:create` (available roles are `ROLE_ADMIN` and `ROLE_CONTRIBUTOR`)
1. Wait a few minutes for the frontend application to be build (see I have a blank page on https://gally.localhost/)

### Add premium bundles

1. Get your personal gally premium composer credentials
1. Choose the version that match your gally standard version (use the same version for premium bundles)
1. Add premium composer repository
   ```
   make composer c="config repositories.gally-premium composer https://elasticsuite.repo.packagist.com/[YOUR_CUSTOMER_NAME]/"
   ```
1. Require premium bundles
   ```
   make composer c="require gally/gally-premium:[REQUIRED_VERSION]"
   ```
   Use the word "token" as username and your token as password
   ```
   Authentication required (elasticsuite.repo.packagist.com):
      Username: token
      Password: [Your Gally premium token]
   ```
1. Run premium migration `make migrate`
1. Add Gally sample data (catalogs made out of products and categories) : `make fixtures_load` (⚠️ this will reset your development env database)
    - answer “yes” to the first question
    - answer “yes” to the second question
1. Clean caches `make cc`, `make varnish_flush` and clean your browser cache
1. Commit the changes of the updated files:
   ```
   api/composer.json
   api/composer.lock
   api/config/bundles.php
   api/symfony.lock
   ```

### Gally urls

* Back-office: https://gally.localhost/

  The back-office per se is protected by a login screen.
  Use the credentials defined at the step 6 (“Create a new admin account”) to access it. After logging in, the user is redirected to the “Settings” dashboard which displays information about the application data: catalogs and locales which act both as search scopes and product and categories containers.
  > <img src="static/login-screen.png" alt="Gally login screen" width="400"/> <img src="static/settings.png" alt="Gally settings screen" width="400"/>
* Swagger (Rest API documentation): https://gally.localhost/api/docs
  > <img src="static/swagger.png" alt="Gally swagger" width="400"/>
* GraphQL client: https://gally.localhost/api/graphql/
  > <img src="static/graphiql.png" alt="Gally example app" width="400"/>
* Example app: https://gally.localhost/example/index.html

  It is a frontend application which uses the Gally GraphQL and Rest APIs to provide search and navigation features into the sample data catalogs and categories.

  It starts with a mostly blank page besides a “Gally - Example app” header where you can select one of the sample catalog and localized catalog (for instance “COM Catalog” and then “COM French Catalog”).

  Selecting the “COM French Catalog” after having selected the “COM Catalog” catalog.

  If the sample data have products for the selected localized catalog, you will be presented by a products list page.
  > <img src="static/example-app-home.png" alt="Gally example app" width="400"/> <img src="static/example-app-listing.png" alt="Gally example app" width="400"/>
