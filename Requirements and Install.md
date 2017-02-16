# Server Requirements

screeenly is a PHP application and therefore needs a PHP to run. The following are the basic server requirements you need to run the application:

- PHP 7.0 or newer
- MySQL 5.6 or newer (or any other SQL server)
- Shell Access
- Access to [`composer`](https://getcomposer.org)

If you would like to update the CSS and Javascript of the application you also need the following tools installed:

- `node` 6.0 or newer
- `node`, `npm` / `yarn` to install Frontend dependencies
- `webpack` to build CSS and Javascript assets

--------------------

# Installation

## Get the code

You can get the latest version by cloning the repository. Run `composer install` to install necessary php dependencies.

```shell
cd /path/to/web/server
git clone https://github.com/stefanzweifel/screeenly.git .
composer install
```

## Initial setup and configuration

All configuration options are stored in an `.env` file. You can copy the example file and adjust it to your needs.

```shell
cp .env.example .env
php artisan key:generate
```

### Migrate your database

screeenly stores it's data in a database. After defining the database connection in your `.env` file you can migrate your database with the following command.

```shell
php artisan migrate --force
```

# (Optional) Install Frontend dependencies

screeenly uses [Laravel Mix](http://github.com/laravel/mix) to build its CSS and Javascript assets. In order to build those artifacts you have to install various `node`-modules with the following commands

```shell
yarn install
npm install
```

## Compile assets for local development

When you're working on screeenly localy you don't want to minify your CSS and Javascript (It helps when debugging your code).
By running the following code `webpack` compiles the SASS and Javascript files.

```shell
npm run dev
```

If you don't want to run this command over and over again when you're making changes to your CSS and Javascript you can also run the following command.

```shell
npm run watch
```

Webpack will then watch for file changes and run the necessary commands on its own.

## Compile assets for production

In production your CSS and Javascript files should be minified.
Run the following command to minify and uglify the CSS and Javascript files.

```shell
npm run production
```