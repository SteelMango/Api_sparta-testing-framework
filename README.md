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
# Builds the Docker image and then runs the container
docker build -t spartaacademyapi Api-Test-Framework/src/main/resources/SpartaAcademyApp/SpartaAcademyAPI
docker run -d --name spartaacademyapi -p 8080:8080 spartaacademyapi
```
Alternatively, the framework can be tested through GitHub Actions -> https://github.com/SteelMango/Api_sparta-testing-framework/actions/workflows/-api-tests.yml


## Dependancies POM.xml
```
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <groupId>org.example</groupId>
    <artifactId>Api-Test-Framework</artifactId>
    <version>1.0-SNAPSHOT</version>

    <properties>
        <maven.compiler.source>26</maven.compiler.source>
        <maven.compiler.target>26</maven.compiler.target>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
    </properties>

    <dependencyManagement>
        <dependencies>
            <dependency>
                <groupId>org.junit</groupId>
                <artifactId>junit-bom</artifactId>
                <version>5.11.4</version>
                <type>pom</type>
                <scope>import</scope>
            </dependency>
        </dependencies>
    </dependencyManagement>

    <dependencies>
        <dependency>
            <groupId>io.cucumber</groupId>
            <artifactId>cucumber-java</artifactId>
            <version>7.20.1</version>
            <scope>test</scope>
        </dependency>
        <dependency>
            <groupId>io.cucumber</groupId>
            <artifactId>cucumber-junit-platform-engine</artifactId>
            <version>7.20.1</version>
            <scope>test</scope>
        </dependency>
        <dependency>
            <groupId>io.rest-assured</groupId>
            <artifactId>rest-assured</artifactId>
            <version>6.3.0</version>
            <scope>test</scope>
        </dependency>
        <dependency>
            <groupId>org.hamcrest</groupId>
            <artifactId>hamcrest</artifactId>
            <version>2.1</version>
        </dependency>
        <dependency>
            <groupId>io.cucumber</groupId>
            <artifactId>cucumber-picocontainer</artifactId>
            <version>7.20.1</version>
            <scope>test</scope>
        </dependency>
        <dependency>
            <groupId>org.junit.platform</groupId>
            <artifactId>junit-platform-suite</artifactId>
            <version>1.11.3</version>
            <scope>test</scope>
        </dependency>
        <dependency>
            <groupId>org.junit.jupiter</groupId>
            <artifactId>junit-jupiter</artifactId>
            <scope>test</scope>
        </dependency>
        <dependency>
            <groupId>org.junit.platform</groupId>
            <artifactId>junit-platform-suite</artifactId>
            <scope>test</scope>
        </dependency>
        <dependency>
            <groupId>com.fasterxml.jackson.core</groupId>
            <artifactId>jackson-databind</artifactId>
            <version>2.18.2</version>
        </dependency>
    </dependencies>

</project>
```


## Testing Approach 
1. Once the Docker container is running with Docker Desktop, I go over the Swagger UI documentation. On the docs, I observe how each endpoint works; what is the expected status code for a valid response? how about the status code for an invalid response?
   2. I also observe the different HTTP request methods associated with the endpoints and made sure that all of the methods are covered in the user stories.
   3. Sometimes Swagger UI will not provide enough information about the API, so I use Postman to futher investigate the behaviour of the APIs.
2. On Intelij, I create seperate files per endpoint. The endpoint file will contain a feature file per HTTP request method.
   3. In these files, the user stories will live here. Each feature file aims to have both HAPPY and SAD paths. In some cases there are endpoints that do not request a parameter or query, so they return a full collection of information.