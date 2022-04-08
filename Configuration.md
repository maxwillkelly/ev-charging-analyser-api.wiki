## Introduction
Configuration is very important when it comes to testing and deploying the API. This wiki will document how the configuration is used and how it is best setup and modified.

## Configuration files
`/config` 
`.env`

## Environments
* Development - This is used to develop on your local machine, Smartcar is set to test mode so it connects to fake vehicles
* Staging - Deployed environment similar to the development environment
* Production - Deployed environment for general users

## Configuration Checking
All variables in the configuration that are used directly by the API are checked on launch. The file  `/src/app.module.ts`

## Docker Configuration

## Options

### SMARTCAR_CLIENT_ID
`SMARTCAR_CLIENT_ID=00000000-0000-0000-0000-000000000000`

### SMARTCAR_CLIENT_SECRET
`SMARTCAR_CLIENT_SECRET=00000000-0000-0000-0000-000000000000`

### SMARTCAR_MANAGEMENT_API_TOKEN
`SMARTCAR_MANAGEMENT_API_TOKEN=00000000-0000-0000-0000-000000000000`

### PORT : <code>number</code>
The port the API runs on

### HEROKU_APP_NAME : <code>string</code>
The application name on Heroku to which the API is deployed to. This variable should be placed in CircleCI's environment variables section or the tool which deploys it to Heroku. <br>
_Not required in development environment_

### HEROKU_API_KEY : <code>string</code> _UUID_
A Heroku API Key is used for deployment. This variable should be placed in CircleCI's environment variables section or the tool which deploys it to Heroku. <br>
_Not required in development environment_

### API_ENV : <code>'development' || 'staging' || 'production'</code>

### JWT_KEY : <code>string</code>



