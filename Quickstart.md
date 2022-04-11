## Introduction
This article will teach you how to set up and build the API for general development.

## Getting started
### Clone the Github
You can use many tools to clone the Github for this repository, my favourite is a tool called [Gitkraken](https://www.gitkraken.com/) which you can download for free with a [Github Student](https://education.github.com/pack) account. However, for the purposes of this tutorial you can just run:
```
git clone https://github.com/maxwillkelly/ev-charging-analyser.git
```

## Two methods
There are two main ways of running and building the API for general development: Docker and Native. Docker launches the application in a Node.js container along with additional containers for Cassandra and Postgres DBs. This simplifies setting up the API on your local machine and using multiple machines for development, however, this can come with high memory requirements. Native requires you to set up and configure infrastructure that will be used in the application such as Cassandra and Postgres DBs. I'd recommend starting with Docker at first.

## Docker
### Prerequisites
* [Docker Desktop/Engine](https://www.docker.com/)

### Starting the Docker containers
To start the API using Docker run:
```
docker-compose up --build -d
```

## Native
### Prerequisties
* [Node.js LTS](https://nodejs.org/en/)
* [Yarn v1](https://classic.yarnpkg.com/lang/en/)

### Install dependencies
To install the dependencies of our application.
```
yarn install
```

### Start API
To start the API for development you run:
```
yarn start:dev
```

## Visit API Url
If the API has been set up correctly, you should be able to access the API's Swagger page at (localhost:5000)[localhost:5000].

