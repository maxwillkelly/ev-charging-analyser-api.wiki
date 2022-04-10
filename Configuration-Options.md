## Server
### PORT : <code>number</code>
The port the API runs on

### HEROKU_APP_NAME : <code>string</code>
The application name on Heroku to which the API is deployed to. This variable should be placed in CircleCI's environment variables section or the tool which deploys it to Heroku. 
<br><br>
_Not required in the development environment or checked on launch_

### HEROKU_API_KEY : <code>string</code> _UUID_
A Heroku API Key is used for deployment. This variable should be placed in CircleCI's environment variables section or the tool which deploys it to Heroku. <br><br>
_Not required in the development environment or checked on launch_

### API_ENV : <code>'development' || 'staging' || 'production'</code>
This sets the environment of the API. This modifies the behaviour of Cassandra service: In all environments except development (which is intended to use a Docker container for Cassandra), the certificate `/certificates/sf-class2-root.crt` is used to authenticate with Amazon Keyspaces. 

### JWT_KEY : <code>string</code>
This is the key used for the JSON Web Token, set it to anything secure.

## Smartcar
### SMARTCAR_CLIENT_ID : <code>string</code> _UUID_
This is the Smartcar Client ID for OAuth. After signing up for [Smartcar](https://smartcar.com/), this can be found on the credentials page of the Smartcar Dashboard.

### SMARTCAR_CLIENT_SECRET : <code>string</code> _UUID_
This is the Smartcar Client Secret for OAuth. After signing up for [Smartcar](https://smartcar.com/), this can be found on the credentials page of the Smartcar Dashboard.

### SMARTCAR_MANAGEMENT_API_TOKEN : <code>string</code> _UUID_
This is the Smartcar Management API Token. After signing up for [Smartcar](https://smartcar.com/), this can be found on the credentials page of the Smartcar Dashboard.

### SMARTCAR_TEST_MODE : <code>boolean</code>
This determines if Smartcar is run in test mode. In test mode, you don't connect to real vehicles and all data is faked from the API and you are not charged for API calls.

## Cassandra
### CASSANDRA_CONTACT_POINT : <code>string</code>

### CASSANDRA_LOCAL_DATA_CENTER : <code>string</code>

### CASSANDRA_PORT : <code>number</code>

### CASSANDRA_KEYSPACE : <code>string</code>

### CASSANDRA_USER : <code>string</code>

### CASSANDRA_PASSWORD : <code>string</code>

## Postgres
### POSTGRES_DB : <code>string</code>

### POSTGRES_USER : <code>string</code>

### POSTGRES_PASSWORD : <code>string</code>

### POSTGRES_PRISMA_URL : <code>string</code>