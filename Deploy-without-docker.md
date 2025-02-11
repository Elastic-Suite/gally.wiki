# Install

## Prerequisites

> This documentation explains how to deploy Gally on a Linux server without docker. The following commands assume a debian like distribution, but you can adapt them for any Linux distribution.

Gally architecture is composed of 7 services:
- 3 databases:
    - PostgreSQL
    - Opensearch
    - Redis
- 2 webservices
    - Php-fpm
    - NodeJs
- 1 Full page cache
    - Varnish
- 1 Router
    - Nginx

It is up to you to deploy these services on a single server or on multiple one according to your management process.

---

## Databases

### PostgreSQL & Redis

Install redis and postgresql (v16) packages and enable the services:
```shell
apt-get install -y redis postgresql-16
systemctl enable postgresql redis-server
systemctl start postgresql redis-server
```

Then you should create the default user and database in postgres :
```shell
sudo -upostgres psql
```
```sql
CREATE ROLE "api-platform" WITH SUPERUSER LOGIN;
ALTER USER "api-platform" WITH password '!ChangeMe!';
CREATE DATABASE api;
```

### Opensearch

In order to be able to search vector search request, you will need at least two nodes in your opensearch cluster.
- one node `data` node
- one node `ml` node
So you will need to repeat the following steps on two different servers or configure two different services on your server.

Install opensearch 2.16 and the plugins `analysis-icu` and `analysis-phonetic`:
```shell
apt-get install -y openssl libssl3 opensearch=2.16.0
/usr/share/opensearch/bin/opensearch-plugin install analysis-icu
/usr/share/opensearch/bin/opensearch-plugin install analysis-phonetic
```

Get the configuration according to the node you are configuring and put it in `/etc/opensearch/opensearch.yml`:
- [Data node configuration](config_files/without_docker/opensearch.yml)
- [ML node configuration](config_files/without_docker/opensearch-ml.yml)

Adapt the value of the following config according to your architecture and your security settings : 
- network.host
- discovery.seed_hosts
- cluster.initial_cluster_manager_nodes
- plugins.security

Then enable the service:
```shell
systemctl enable opensearch
systemctl start opensearch
```

---

## Webserver

Deploy the gally sources in your server, the following step will assume that gally sources are located in `/var/www/gally` in your server.

### Php & Php-fpm

Install php and all required extension:
```shell
apt-get install -y php8.3 \
php8.3-apcu php8.3-dom php8.3-curl php8.3-intl php8.3-mbstring php8.3-opcache php8.3-pgsql php8.3-redis php8.3-zip \
php8.3-fpm \
composer
```

Copy this [FPM configuration file](config_files/without_docker/app.ini) in /etc/php/8.3/mods-available/
(adapt the `opcache.preload` according to your source location)

Make this configuration available for Cli and Fpm :
```shell
ln -s /etc/php/8.3/mods-available/app.ini /etc/php/8.3/fpm/conf.d/app.ini
ln -s /etc/php/8.3/mods-available/app.ini /etc/php/8.3/cli/conf.d/app.ini
```

Enable & start the service
```shell
systemctl enable php8.3-fpm
systemctl start php8.3-fpm
```

### NodeJs

Install nodejs and npm
```shell
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.1/install.sh | bash
export NVM_DIR="$HOME/.nvm"
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"
nvm install 16
npm install -g yarn
useradd node
```

Create a `gally-next` systemd service by creating the file `/etc/systemd/system/gally-next.service` with [this content](config_files/without_docker/gally-next.service)

Enable & start the service
```shell
systemctl enable gally-next
systemctl start gally-next
```

### Nginx & Varnish

Install nginx and varnish
```shell
apt-get install -y openssl nginx varnish
```

Update your varnish vcl (`/etc/varnish/default.vcl`) according to [this example](config_files/without_docker/default.vcl)
Update your nginx configuration (`/etc/nginx/sites-enabled/default`) according to [this example](config_files/without_docker/nginx-site.conf)

Place your SSL certificate in `/etc/nginx/certs/live/[Your server name]/fullchain.pem` and the key in `/etc/nginx/certs/live/[Your server name]/privkey.pem`

Enable & start the services
```shell
systemctl enable varnish nginx
systemctl start varnish nginx
```

Your webserver should be well configured at this point, you check all the required service status with this command:
```shell
systemctl list-units --type service -q gally-next.service php8.3-fpm.service varnish.service nginx.service
```

-----

## Deployment

Update your gally sources in `/var/www/gally`

Define env var or update the `.env` file with value that match your architecture.
[There is an example](config_files/without_docker/.env) of an `.env` for a gally with every service on the same server (except OpenSearch)

And then run
```shell
cd /var/www/gally/api
composer install --no-cache --prefer-dist --no-dev --no-autoloader --no-scripts --no-progress
composer dump-autoload --classmap-authoritative --no-dev
composer dump-env prod
composer run-script --no-dev post-install-cmd

bin/console lexik:jwt:generate-keypair --skip-if-exists
bin/console doctrine:migrations:migrate --no-interaction --all-or-nothing
bin/console gally:vector-search:upload-model
bin/console hautelook:fixture:load
bin/console doctrine:fixture:load --append

cd /var/www/gally/front
yarn install --frozen-lockfile --network-timeout 120000
yarn cache clean
yarn build
```

