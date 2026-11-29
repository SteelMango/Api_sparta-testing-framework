<h1 align="center">Api_sparta-testing-framework</h1>

<p align="center">
RestAssured API testing framework that automatically tests the API endpoints from Sparta Academy's Docker container and implements CI/CD through GitHub Actions on pull requests or manual runs.
</p>

<div align="center">

[![Build](https://github.com/SteelMango/Api_sparta-testing-framework/actions/workflows/-api-tests.yml/badge.svg)](https://github.com/SteelMango/Api_sparta-testing-framework/actions/workflows/-api-tests.yml)
![Docker](https://img.shields.io/badge/Docker-1.00.0-blue)
![Java](https://img.shields.io/badge/Java-26-blue)
![Maven](https://img.shields.io/badge/Maven-3.10.2-blue)
![Postman](https://img.shields.io/badge/Postman-12.38.6-blue)
![Git](https://img.shields.io/badge/Git-2.45.1-blue)

</div>

## Quick Start
```
# Clone the Repo
https://github.com/SteelMango/Api_sparta-testing-framework.git
```

```
# Builds the Docker image and then runs the container
docker build -t spartaacademyapi Api-Test-Framework/src/main/resources/SpartaAcademyApp/SpartaAcademyAPI
# On Docker Desktop, if the image has already been built, the container can be run by pressing the 'Run' button under the image name 'spartaacademyapi'
docker run -d --name spartaacademyapi -p 8080:8080 spartaacademyapi
```
Alternatively, the framework can be tested through GitHub Actions -> https://github.com/SteelMango/Api_sparta-testing-framework/actions/workflows/-api-tests.yml

## Architecture - UML and Architecture
![UML](img_1.png)
![Architecture](img_2.png)


### Endpoint coverage

| Resource | Endpoint | Method | Happy path | Negative cases tested |
|:--|:--|:--:|:--:|:--|
| Spartans | `/spartans` | GET | ✅ | ➖ |
| Spartans | `/spartans/{id}` | GET | ✅ | ✅ Invalid ID |
| Spartans | `/spartans` | POST | ✅ | ❌ Not yet covered |
| Spartans | `/spartans/{id}` | PUT | ✅ | ✅ Invalid body / credentials |
| Spartans | `/spartans/{id}` | DELETE | ✅ | ✅ Non-existent ID |
| Courses | `/courses` | GET | ✅ | ➖ |
| Courses | `/courses/{id}` | GET | ✅ | ✅ Letters · Negative number · Invalid character · Invalid ID |
| Auth | `/auth/login` | POST | ✅ | ✅ Invalid username · Invalid password |

✅ Covered  ❌ Not covered  ➖ Not applicable (no input to validate)

### How to Contribute
1. Create a new branch, do not pull request into main if the code is incomplete or not working
2. Defects found should be added to the GitHub Issues with defect id,date,reported by,Severity,expected result and actual result, priority, enviroment, description, screenshots and steps to reproduce
3. New Gherkins should be added in the /test/resources/ and in its respected folder
4. New Stepdefs should be added in the /java/steps and in its respected folder
5. Try not to duplicate methods in /steps
6. Method and variables are in camel case e.g. helloWorld or chickenNuggets not hello_world, HelloWorld