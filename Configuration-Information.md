## Introduction
Configuration is very important when it comes to testing and deploying the API. This wiki will document how the configuration is used and how it is best setup and modified.

## Configuration files
`/config` 
`.env`

## Environments
* **Development**: This is used to develop on your local machine, Smartcar is set to test mode so it connects to fake vehicles
* **Staging**: Deployed environment similar to the development environment
* **Production**: Deployed environment for general users

## Configuration Checking
All variables in the configuration that are used directly by the API are checked on launch. The file  `/src/app.module.ts`

## Docker Configuration

## Options
The full list of configuration options is available here: [Configuration Options](https://github.com/maxwillkelly/ev-charging-analyser-api/wiki/Configuration-Options)



