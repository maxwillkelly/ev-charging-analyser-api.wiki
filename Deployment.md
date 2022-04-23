## Introduction
To deploy the back-end API, two tools are used. CircleCI is used to handle the building and testing process, while Heroku is used to host the API.

## Environments
* **Development:** This is used when the application is launched in development mode which is configured by a .env file.
* **Staging:** This is a deployed environment which is designed to test the application before release, it uses Smartcar in test mode which uses falsified vehicles and data.
* **Production:** This is a deployed environment which is designed for general users.

## More information
The deployment procedure was setup with some additions using this article: [Continuous deployment of Node apps to Heroku](https://circleci.com/blog/continuous-deployment-to-heroku/)