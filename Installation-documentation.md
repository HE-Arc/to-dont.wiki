# Building for development

- Clone the project, install required dependencies (java and maven) and then run `mvn package`.
- This will run the project using an in-memory Database.

## Testing the app
You can manually test the app using the following commands :
- `mvn checkstyle:check`
- `mvn clean test`

There are tests related to SonarCloud but it requires creating an account and setting up the token. Check the Jenkinsfile to see how to run it.

# Building for production

1. Clone the project, install required dependencies (java and maven) and then run `mvn package`.
2. Open `src/main/resources/application.properties`, uncomment and configure the database
3. Execute the generated jars