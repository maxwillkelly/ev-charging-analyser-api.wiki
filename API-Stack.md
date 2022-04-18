## JavaScript
Everything in this stack is built on [JavaScript](https://www.javascript.com/).

## TypeScript
Everything in this project is written in [TypeScript](https://www.typescriptlang.org/). TypeScript is a strongly typed language and compiler that extends JavaScript. 

## NestJS
[NestJS](https://nestjs.com/), not to be confused with Next.js is "a progressive Node.js framework for building efficient, reliable and scalable server-side applications". Under the hood, we use [Express.js](https://expressjs.com/), however, Nest provides a level abstraction above this layer. Nest provides us with our project scaffolding, a CLI and many features that allow us to write API code to conform to design patterns.

Nest has architecture that is heavily inspired by the front-end JavaScript framework Angular, however, it is very similar to other MVC frameworks such as Spring Boot in Java and ASP.Net MVC in C#. MVC architecture can feel a little limited and even boilerplatey at first compared to more lightweight alternatives like vanilla Express but it allows for some clever trickery such as automatic integration with Swagger for debugging.

To gain familiarity with Nest, I recommend reading some of the starting documentation [NestJS Docs](https://docs.nestjs.com/first-steps) and watching some tutorials.

## Smartcar
[Smartcar](https://smartcar.com/) is the API we use to connect, control and get data from vehicles. We make use of the [Smartcar Node SDK](https://github.com/smartcar/node-sdk) to integrate with them. 

### Additional Typing
The Node SDK doesn't contain TypeScript types so I have written an additional TypeScript Module file under /src/smartCar/smartCar.d.ts which is solely for typing the package. I might be tempted to release this as a separate package after I've concluded this project.

## Databases
In this project we use two different databases:
* a [PostgresSQL](https://www.postgresql.org/) database for storing relational data such as users and vehicles
* a [Cassandra](https://cassandra.apache.org/_/index.html) database for storing big data such as location data

### PostgresSQL
By default we use [PostgresSQL](https://www.postgresql.org/) as our main relational database however, we're not particularly coupled to this (more on that later). PostgresSQL is a fairly standard SQL database which can be easily hosted on a variety of platforms.

#### Prisma
[Prisma](https://www.prisma.io/) is a Node.js and TypeScript ORM (Object-relational mapping). Its job is to translate the database models, queries and mutations into raw SQL that our database which is [PostgresSQL](https://www.postgresql.org/) can understand. It might be my favourite tool in my entire project! Its excellent API and top quality documentation make birds sing and flowers blossom.

There is a dedicated Prisma directory in the project under `/prisma`. Our Database schema is written in Prisma Schema Language under `/prisma/schema.prisma`. You use this file to edit the database model and then run `yarn prisma migrate dev` to run the migration and `yarn prisma generate` will generate a custom Prisma Client application to view the data. The service to access Prisma is already written under `/src/prisma/prisma.service` and shouldn't need to be modified. 

### Cassandra
[Cassandra](https://cassandra.apache.org/_/index.html) is a NoSQL distributed database. It uses CQL a SQL-like language to query and mutate data. It allows you to easily integrate time-series data and perform highly optimised query operations. 

## Passport
[Passport](https://www.passportjs.org/) is authentication middleware for Node.js. It allows us to handle login and registering users from a security perspective. It also can be extended with strategies for credential management with other methods such as Google.

## Swagger
[Swagger](https://swagger.io/) is a set of tools for helping you build and test APIs. It provides a user interface that can be accessed at the root URL of the API e.g. `http://localhost:5000`. It allows you to easily document and test API routes and make sure they are performing correctly. 

## Docker
[Docker](https://www.docker.com/) is a development tool that takes away configuration tasks that occur on different machines. It does this by setting up containers (similar to Virtual Machines) for infrastructure in an application. The `Dockerfile` is the script that is used to build the API. The `docker-compose.yml` is a base file that could be adapted to configure a Docker deployment in an environment such as AWS EC2. The `docker-compose-override.yml` is the main file that is used to orchastrate the containers and run them locally.