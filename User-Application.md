User Application: [inmyfridge.info](inmyfridge.info):

Username: `capstone`

Password: `capstone`

The angular application is called SmartFridgeDashboard. It makes use of the [AWS Amplify Framework](https://aws.amazon.com/amplify/?nc=sn&loc=0).

[Our Amplify Application](https://console.aws.amazon.com/amplify/home?region=us-east-1#/d690a1wnqq8ej) consists of a frontend and backend environment.

* The frontend environment takes care of building the angular app and deploying it to our domain. It does this using CI/CD tracking the master branch of the main repo.

* The backend environment handles authentication by interfacing with [AWS Cognito](https://us-west-2.console.aws.amazon.com/cognito/home?region=us-west-2#).

* The angular application makes use of the amplify-ui library to handle user login at the app level.