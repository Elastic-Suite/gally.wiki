# Create a platform.sh account

First, head to https://console.platform.sh/ and create an account if you don't have one.

The free testing of Platform.sh is suitable enough for testing Gally. Of course, we recommend purchasing a paid plan with them if you want to deploy into production.

# Create a project on platform.sh

Click on **New Project** then **Create from scratch**.

Choose a project Name and a region to deploy, and then click on **Create project**

# Init your project locally and follow the platform.sh guide

## Install the platformsh cli 

Documentation for installing platformsh cli can be found here : https://docs.platform.sh/administration/cli.html#cli-command-line-interface

## Clone the Gally repository on your computer.

```git clone git@github.com:Elastic-Suite/gally.git```

## Set the platformsh remote 

```platform project:set-remote <YOUR PSH PROJECT ID>```

OR

```git remote add platform <YOUR PSH PROJECT ID>@<YOUR PSH GIT REPO>```

## Optional step : Add the Gally Premium modules (if you have access to it)

Add them via composer 

```composer config -d api repositories.elasticsuite composer https://elasticsuite.repo.packagist.com/yourcustomername/```

```composer config -d api --auth http-basic.elasticsuite.repo.packagist.com yourcustomername yourpassword```

```composer require -d api gally/gally-premium --ignore-platform-reqs```

And commit the auth.json, composer.json and composer.lock files.

```git add api/composer.lock api/composer.json api/auth.json api/symfony.lock api/config/bundles.php```

```git commit -m 'Adding Gally Premium packages'```

## Push on the platformsh remote

```git push -u platform main```

## Check your deployment 

```platform url```

# Create your Gally user

First, connect on ssh to the "api" service on platform.sh

```platform ssh```

Then select "api" by inputing the proper number.

And once you're connected to the SSH console, just create your Gally admin user : 

```bin/console gally:user:create```

You user should have the role : "ROLE_ADMIN"

# Initialize the default catalog structure

```php bin/console hautelook:fixtures:load```