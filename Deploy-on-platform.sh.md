# Deploy on platform.sh

## Prerequisites

### Create a platform.sh account

First, head to https://console.platform.sh/ and create an account if you don't have one.

The free testing of Platform.sh is suitable enough for testing Gally. Of course, we recommend purchasing a paid plan with them if you want to deploy into production.

### Create a project on platform.sh

Click on **New Project** then **Create from scratch**.

Choose a project Name and a region to deploy, and then click on **Create project**

### Install the platformsh cli

Documentation for installing platformsh cli can be found here : https://docs.platform.sh/administration/cli.html#cli-command-line-interface

### Init your project locally

Follow [this guide to install the project locally](Getting-started#run-the-application-with-docker-on-dev-environment), and [this one to add premium bundles](Getting-started#add-premium-bundles)

## Configure platform.sh deployment

### Set the platform.sh remote 

```
platform project:set-remote <YOUR PSH PROJECT ID>
OR
git remote add platform <YOUR PSH PROJECT ID>@<YOUR PSH GIT REPO>
```

### Add the gally premium bundles credentials

In order to have the premium bundle on platform.sh, you need to add your composer credentials in a platform.sh env var :

```
platform variable:create --level project --name env:COMPOSER_AUTH \
  --json true --visible-runtime false --sensitive true --visible-build true \
  --value '{"http-basic": {"elasticsuite.repo.packagist.com": {"username": "token", "password": "[Your Gally premium token]"}}}'
```

## Deploy

Push on the platform.sh remote

```
platform environment:push --target main
OR
git push -u platform main
```

**On the first deployment**, you need to :

- connect on ssh to the "api" service on platform.sh
  ```
  platform ssh
  ```
  Then select "api" by inputing the proper number.
- Create your Gally user
  ```
  bin/console gally:user:create
  ```
  Your user should have the role : `ROLE_ADMIN`
- Initialize the default catalog structure
  ```
  bin/console hautelook:fixtures:load
  ```

Check your deployment

```
platform url
```
