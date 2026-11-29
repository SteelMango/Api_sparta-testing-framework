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

## Testing Approach 
1. Once the Docker container is running with Docker Desktop, I go over the Swagger UI documentation. On the docs, I observe how each endpoint works; what is the expected status code for a valid response? how about the status code for an invalid response?
   2. I also observe the different HTTP request methods associated with the endpoints and made sure that all of the methods are covered in the user stories.
   3. Sometimes Swagger UI will not provide enough information about the API, so I use Postman to futher investigate the behaviour of the APIs.
2. On Intelij, I create seperate files per endpoint. The endpoint file will contain a feature file per HTTP request method.
   3. In these files, the user stories will live here. Each feature file aims to have both HAPPY and SAD paths. In some cases there are endpoints that do not request a parameter or query, so they return a full collection of information.
   4. In the Stepdefs, the logic will be written down using assertEquals
