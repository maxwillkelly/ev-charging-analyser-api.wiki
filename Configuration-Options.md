## Server
### PORT : <code>number</code>
The port the API runs on. 

### API_ENV : <code>'development' || 'staging' || 'production'</code>
This sets the environment of the API. This modifies the behaviour of the Cassandra service: In all environments except development (which is intended to use a Docker container for Cassandra), the certificate `/certificates/sf-class2-root.crt` is used to authenticate with Amazon Keyspaces. 

### JWT_KEY : <code>string</code>
This is the key used for the JSON Web Token, set it to anything secure.

## Smartcar
These values are credentials for Smartcar. After signing up for [Smartcar](https://smartcar.com/) and creating an application, you can find these values on the credentials page of the Smartcar Dashboard.

### SMARTCAR_CLIENT_ID : <code>string</code> _UUID_
### SMARTCAR_CLIENT_SECRET : <code>string</code> _UUID_
### SMARTCAR_MANAGEMENT_API_TOKEN : <code>string</code> _UUID_

### SMARTCAR_TEST_MODE : <code>boolean</code>
This determines if Smartcar is run in test mode. In test mode, you don't connect to real vehicles and all data is faked from the API and you are not charged for API calls.

## Cassandra
### CASSANDRA_CONTACT_POINT : <code>string</code>
This is the hostname used to access the Cassandra Database. In Docker, this is set to `cassandra` because in Docker you can connect to hostnames via the names of their containers.

### CASSANDRA_LOCAL_DATA_CENTER : <code>string</code>
This is the Cassandra Local Data Centre. This is `datacenter1` in the Docker container.

### CASSANDRA_PORT : <code>number</code>
This is the port to access the Cassandra Database. The default port for Cassandra is `9042`, however, for some deployed solutions it can be different e.g.  Amazon Keyspaces uses `9142`.

### CASSANDRA_KEYSPACE : <code>string</code>
The Cassandra Keyspace the API will connect to. 

### CASSANDRA_USER : <code>string</code>
The user for Cassandra's authentication.

### CASSANDRA_PASSWORD : <code>string</code>
The password for Cassandra's authentication.

## Postgres
### POSTGRES_DB : <code>string</code>
The database name the API will connect to.

### POSTGRES_USER : <code>string</code>
The user for Postgres' authentication.

### POSTGRES_PASSWORD : <code>string</code>
The password for Postgres' authentication.

### POSTGRES_PRISMA_URL : <code>string</code>
This is perhaps the most complicated configuration item: This is the Connection URL that is used by Prisma to connect to the database. In general, it is as follows:
```
postgresql://{user is here}:{password in here}@{hostname in here}:{port in here}/{database name in here}
```

If you're using the Docker database you'll need to set a different hostname to run Prisma migrations compared to the one used in the Docker container's environment. You can take advantage of this by copying your development config to `.env`.

You can find more information about it here: [Prisma Connection URLs](https://www.prisma.io/docs/reference/database-reference/connection-urls)

## Heroku
### HEROKU_APP_NAME : <code>string</code>
The application name on Heroku to which the API is deployed to. This variable should be placed in CircleCI's environment variables section or the tool which deploys it to Heroku. 
<br><br>
_Not required in the development environment or checked on launch_

### HEROKU_API_KEY : <code>string</code> _UUID_
A Heroku API Key is used for deployment. This variable should be placed in CircleCI's environment variables section or the tool which deploys it to Heroku. <br><br>
_Not required in the development environment or checked on launch_