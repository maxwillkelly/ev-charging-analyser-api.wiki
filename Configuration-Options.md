## Server
### PORT : <code>number</code>
The port the API runs on

### HEROKU_APP_NAME : <code>string</code>
The application name on Heroku to which the API is deployed to. This variable should be placed in CircleCI's environment variables section or the tool which deploys it to Heroku. 
<br><br>
_Not required in development environment or checked on launch_

### HEROKU_API_KEY : <code>string</code> _UUID_
A Heroku API Key is used for deployment. This variable should be placed in CircleCI's environment variables section or the tool which deploys it to Heroku. <br><br>
_Not required in development environment or checked on launch_

### API_ENV : <code>'development' || 'staging' || 'production'</code>

### JWT_KEY : <code>string</code>

## Smartcar
### SMARTCAR_CLIENT_ID : <code>string</code> _UUID_

### SMARTCAR_CLIENT_SECRET : <code>string</code> _UUID_

### SMARTCAR_MANAGEMENT_API_TOKEN : <code>string</code> _UUID_

### SMARTCAR_TEST_MODE : <code>boolean</code>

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