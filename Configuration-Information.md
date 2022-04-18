## Introduction
Configuration is very important when it comes to testing and deploying the API. This wiki will document how the configuration is used and how it is best set up and modified.

## Configuration files
Configuration is stored in `.env` files, I added one for each environment under `/config` such as `staging.env`. `/config/development.env` is used by Docker because there is a slightly different configuration required for using it. There is also an additional file at the root of the project `.env`, this is used to run the project natively and for Prisma migrations. 

## Environments
* **Development**: This is used to develop on your local machine, Smartcar is set to test mode so it connects to fake vehicles
* **Staging**: Deployed environment similar to the development environment
* **Production**: Deployed environment for general users

## Configuration Checking
Almost all variables in the configuration that are used directly by the API are checked on launch. The file `/src/app.module.ts` contains this schema which can be edited using [joi](https://joi.dev/).

## Docker Configuration
Docker will read the `/config/development.env` and import its configuration from there. Changing variables for the Cassandra and Postgres containers may require you to edit the `docker-compose.override.yml` file. `docker-compose.yml` is written so Docker images could be used in a deployment.

## Options
The full list of configuration options is available here: [Configuration Options](https://github.com/maxwillkelly/ev-charging-analyser-api/wiki/Configuration-Options).



