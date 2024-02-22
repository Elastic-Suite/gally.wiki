# Install Gally

## Requirements
In order to run Gally, you will need:

- Docker (>= 20.10) with the compose plugin
- 2 GB of available RAM/swap for the NodeJs build phase
- 10 GB of free disk space in order to build the docker images
- Disable/Shutdown any local service running on a concurrent exposed port of the application services
  - 5432/tcp : PostgreSQL
  - 80/tcp (HTTP), 443/tcp (HTTPS), 8080/tcp : Apache, Nginx or any HTTP running server
  - 6379/tcp : Redis server
  - 9200/tcp : Elasticsearch

## Run the application with docker on dev environment

1. Fork the repository https://github.com/Elastic-Suite/gally
2. Clone your repository: git clone git@github.com:USERNAME/gally.git
3. Go in the project directory: cd gally
4. Build and run the application: make up
   This command
   - build the docker images, containers and volumes containers
   - copy the sources into the containers and configure their services
   - build the frontend NodeJS/React application
   - install the Gally database
   
5. Add Gally sample data (catalogs made out of products and categories) : make fixtures_load 
   - answer “yes” to the first question
   - answer “y” to the second question
6.   Create a new admin account with: make sf c=gally:user:create (available roles are “ROLE_ADMIN” and “ROLE_CONTRIBUTOR”)
7.   Wait a few minutes for the frontend application to be build (see I have a blank page on https://localhost/)


## Gally back-office
The back-office of the application should be available at https://localhost/.

The back-office per se is protected by a login screen.

### Gally login screen
Use the credentials defined at the step 6 (“Create a new admin account”) to access it.


<h1 align="center"><img src="https://github.com/Elastic-Suite/gally/blob/1.2.x/static/login-screen.png" alt="Gally login screen"/></h1>

### Gally dashboard

After logging in, the user is redirected to the “Settings” dashboard which displays information about the application data: catalogs and locales which act both as search scopes and product and categories containers.


<h1 align="center"><img src="https://github.com/Elastic-Suite/gally/blob/1.2.x/static/settings.png" alt="Gally settings screen"/></h1>

## Example frontend application

An example frontend application should be available at https://localhost/example/index.html
It is a frontend application which uses the Gally GraphQL and Rest APIs to provide search and navigation features into the sample data catalogs and categories.

It starts with a mostly blank page besides a “Gally - Example app” header where you can select one of the sample catalog and localized catalog (for instance “COM Catalog” and then “COM French Catalog”).

<h1 align="center"><img src="https://github.com/Elastic-Suite/gally/blob/1.2.x/static/example-app-home.png" alt="Gally example app"/></h1>

Selecting the “COM French Catalog” after having selected the “COM Catalog” catalog.

If the sample data have products for the selected localized catalog, you will be presented by a products list page.

<h1 align="center"><img src="https://github.com/Elastic-Suite/gally/blob/1.2.x/static/example-app-listing.png" alt="Gally example app"/></h1>

## Gally swagger

The swagger (Rest API documentation) should be available at https://localhost/docs

<h1 align="center"><img src="https://github.com/Elastic-Suite/gally/blob/1.2.x/static/swagger.png" alt="Gally swagger"/></h1>



## GraphQL test client

A GraphQL test client should be available at https://localhost/graphql/

<h1 align="center"><img src="https://github.com/Elastic-Suite/gally/blob/1.2.x/static/graphiql.png" alt="Gally example app"/></h1>

## Run the application with docker on production

1. Deploy the source on your environment
2. Initialize your `.env` file in the project root directory with the variables: UUID, GUID, APP_SECRET, POSTGRES_PASSWORD, APP_ENV
3. Run the application: docker compose -f docker-compose.yml -f docker-compose.prod.yml up -d
4. Install the application: docker compose -f docker-compose.yml -f docker-compose.prod.yml exec php bin/console hautelook:fixtures:load
5. The application should be available from the port 443 of your server

# Install Gally premium

## Requirements

Premium bundles of Gally have [the same requirements of the standard Gally version](https://github.com/Elastic-Suite/gally/blob/master/INSTALL.md#requirements).

## Run the application with docker on dev environment

1. [Install gally docker project](https://github.com/Elastic-Suite/gally/blob/master/INSTALL.md#run-the-application-with-docker-on-dev-environment)
1. Add gally premium composer repository:
    ```shell
    make composer c="config repositories.gally-premium composer https://elasticsuite.repo.packagist.com/cop-ecommerce/"
    ```
1. Install premium bundles
   - Get your personal gally premium composer credentials
   - Choose the version that match your gally standard version (use the same version for premium bundles)
   - Get the premium bundles:
        ```shell
        make composer c="require gally/gally-premium:1.2" # Or your gally-standard version
        # Enter `token` when your Username is asked
        # Enter your personal token when Password is asked
        ```
1. Run premium migration `make migrate` 
1. Add Gally sample data (catalogs made out of products and categories) : `make fixtures_load`
   - answer “yes” to the first question
   - answer “y” to the second question
1. Clean caches `make cc`, `make varnish_flush` and clean your browser cache

## Run the application with docker on production

1. Deploy the source on your environment after committing the files that have been modified after installing gally-premium :
    - api/composer.json
    - api/composer.lock
    - api/config/bundles.php
    - api/symfony.lock
1. Add the variable `COMPOSER_AUTH` in your `.env` file of your project root with this format :
    ```.env
   ...
    COMPOSER_AUTH='{"http-basic": {"elasticsuite.repo.packagist.com": {"username": "token", "password": "XXX"}}}'
   ...
    ```
1. [Install gally docker project on production](https://github.com/Elastic-Suite/gally/blob/master/INSTALL.md#run-the-application-with-docker-on-production)