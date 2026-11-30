# Sparta Global ASP.NET API Test Report - Written by Penelope Farquharson 

## Overview
RestAssured API testing framework that automatically tests the API endpoints from Sparta Academy's Docker container and implements CI/CD through GitHub Actions on pull requests or manual runs.
## Endpoints in Scope
### Authentication
| Method | Path        | Description                                                 |
|--------|-------------|-------------------------------------------------------------|
| POST   | /Auth/login | Allows the user to login with a valid username and password |

### Courses
| Method | Path              | Description |
|--------|-------------------|-------------|
| GET    | /api.courses      |       Gets all the information of the courses      |
| GET    | /api/courses/{id} | Gets information of a course based on the ID submitted

### Spartans
| Method | Path | Description |
|--------|------|-------------|
| GET    |   /api/spartans   |       Gets all the current spartans      |
| POST   |    /api/spartans    |         Creates a new spartan    |
| GET    |    /api/spartans/{id}   |            Gets a specific spartan by ID |
| DELETE |  /api/spartans/{id}     |            Deletes a specific spartan by Id |
| PUT    |    /api/spartans/{id}   |             Updates an existing spartan by ID|

## User Stories (Gherkin)

### US1 - Get all Courses 
```java
Feature: Course
As a user,
I want to view courses,
So that I can use the relevant information for training

Scenario: [TC-03] Successfully Check courses
Given I am on the courses api
When I get code 200
Then I should get all the information about the courses
```

### US2 - Get Courses by ID
```java
Feature: Courses by ID
As a user,
I want to find courses by ID,
so that I can find relevant information.

        Scenario: [TC-04] Using letters
Given I am on the courses id api
When  I enter letters
Then I should get an error about invalid input

@defect
Scenario: [TC-05] Using negative number
Given I am on the courses id api
When I enter a negative number in the query
Then An error about negative numbers should appear

Scenario: [TC-06] Using invalid character
Given I am on the courses id api
When  I enter an invalid character
Then An error should appear

Scenario: [TC-07] Find course with invalid ID
Given I am on the courses id api
When I enter an invalid id query
Then I should get a http code 204

Scenario: [TC-08] Find course with valid ID
Given I am on the courses id api
When I enter a valid id query
Then I should get a http code 200
```

### US3 - Authentication 
```java
Feature: Authentication
As a user,
I want to login into my account with the given details,
So I can see and manage Spartan courses


Scenario: [TC-01] Valid details allows login
Given I am on the login endpoint
When I enter valid username "sparta"
And  I enter valid password "global"
Then I get status code 200

Scenario: [TC-02] Invalid details prevents login
Given I am on the login endpoint
When I enter invalid username "test"
And  I enter invalid password "test"
Then I should get an error for invalid login details

```

### US4 - Delete Spartan
```java
Feature: Spartans
As a user,
I want to delete a Spartan,

Scenario Outline: [TC - 009] Deleting a non-existent spartan
Given I am on the sparta api for an id
When I enter an invalid id of a non-existent spartan <id>
Then I should get a <status> code
Examples:
        | id    | status |
        | 99999 | 404    |
        | 0     | 404    |
        | -1    | 404    |


Scenario Outline: [TC - 010] Successfully deleting a spartan
Given I am on the sparta api for an id
And I create a new spartan with the body:
        """
     {
    "id": 0,
    "firstName": "<firstName>",
    "lastName": "<lastName>",
    "university": "<university>",
    "degree": "<degree>",
    "course": {
      "id": 0,
      "name": "<courseName>",
      "stream": {
        "id": 0,
        "name": "<streamName>",
        "courses": []
      },
      "streamId": 0,
      "trainer": "<trainer>",
      "startDate": "<startDate>",
      "endDate": "<endDate>",
      "spartans": []
    },
    "courseId": 0,
    "graduated": <graduated>
  }
    """
And I find the ID of the created Spartan
When I enter a valid id to delete
Then I should get http code 200

Examples:
        | firstName     | lastName                 | university                               | degree                                   | courseName                  | streamName             | trainer                      | startDate                | endDate                  | graduated |
        | Bartholomewzx | QuackenbushFizzlewhomp  | Intergalactic Polytechnic of Lower Mars  | BSc Competitive Spoon Juggling with Honours | Advanced Toaster Diplomacy 9000 | Interdimensional QA    | Sir Reginald Wobblebottom III | 2026-11-25T09:00:00.000Z | 2027-02-14T17:00:00.000Z | false     |
```

### US5 - Get Specifc Spartans Information 
```java
Feature: Spartans
As a user,
I want to be able to get spartan data,
Based off given ID.

Scenario: [TC - 011] Get Spartan information based off valid id
Given I am on the spartan api
When I enter a valid id
Then I should see information about the id

Scenario: [TC - 012] Get error message for invalid id
Given I am on the spartan api
When I enter an invalid id for the spartan api
Then I should get an error about invalid id input

```

### US6 - Get all Spartans Information
```java
Feature: Spartans
As a user,
I want to be able to get information about all the spartans

Scenario: [TC - 013] Able to sucessfully get all spartan information
Given I am on the spartan api
When I press enter
Then I should see all the spartan information

```

### US7 - Post Spartan Information 
```java
Feature: Spartans
As a user,
I want to be able to create a new spartan,
so the spartan information can be accessed for training.

@defect
Scenario Outline: [TC - 014] Successfully creates a new spartan
Given I am on the sparta api for an id
When I send over body:
        """
     {
    "id": 0,
    "firstName": "<firstName>",
    "lastName": "<lastName>",
    "university": "<university>",
    "degree": "<degree>",
    "course": {
      "id": 0,
      "name": "<courseName>",
      "stream": {
        "id": 0,
        "name": "<streamName>",
        "courses": []
      },
      "streamId": 0,
      "trainer": "<trainer>",
      "startDate": "<startDate>",
      "endDate": "<endDate>",
      "spartans": []
    },
    "courseId": 0,
    "graduated": <graduated>
  }
    """
Then I should get status 201

Examples:
        | firstName | lastName | university            | degree           | courseName | streamName  | trainer      | startDate                | endDate                  | graduated |
        | Amelia    | Thornton | University of Leeds   | Computer Science | Java SDET  | Engineering | Marcus Hale  | 2026-11-09T09:00:00.000Z | 2027-01-29T17:00:00.000Z | false     |
        | Liampaul  | Okafor   | University of Bristol | Mathematics      | C# Dev     | Engineering | Priya Nandra | 2026-09-07T09:00:00.000Z | 2026-11-27T17:00:00.000Z | false     |
        | Sophie    | Marshall | University of Glasgow | Physics          | Data Eng   | Data        | Tom Ellery   | 2026-03-02T09:00:00.000Z | 2026-05-22T17:00:00.000Z | true      |

@defect
Scenario Outline: [TC - 015] Create a spartan with an already existing id
Given I am on the sparta api for an id
When I send over body:
        """
    {
        "id": <id>,
        "firstName": "<firstName>",
        "lastName": "<lastName>",
        "university": "<university>",
        "degree": "<degree>",
        "course": {
          "id": <courseId>,
          "name": "<courseName>",
          "stream": {
            "id": <streamId>,
            "name": "<streamName>",
            "courses": ["<courseName>"]
          },
          "streamId": <streamId>,
          "trainer": "<trainer>",
          "startDate": "<startDate>",
          "endDate": "<endDate>",
          "spartans": ["<firstName> <lastName>"]
        },
        "courseId": <courseId>,
        "graduated": <graduated>
      }
    """
Then I should get a 409

Examples:
        | id | firstName | lastName | university                | degree             | courseId | courseName     | streamId | streamName  | trainer        | startDate                | endDate                  | graduated | status |
        | 1  | Ethan     | Brooks   | University of Manchester  | Software Eng       | 20       | Java SDET      | 1        | Engineering | Hannah Wells   | 2026-11-09T09:00:00.000Z | 2027-01-29T17:00:00.000Z | false     | 201    |
        | 2  | Maya      | Patel    | University of Warwick     | Economics          | 21       | Business Ana   | 2        | Business    | Daniel Reeve   | 2026-10-05T09:00:00.000Z | 2026-12-18T17:00:00.000Z | false     | 201    |
        | 3  | Oliver    | Kemp     | University of Sheffield   | Electrical Eng     | 22       | DevOps         | 1        | Engineering | Grace Holloway | 2026-06-01T09:00:00.000Z | 2026-08-21T17:00:00.000Z | true      | 201    |
        | 4  | Chloe     | Adeyemi  | University of Nottingham  | Statistics         | 23       | Data Analysis  | 3        | Data        | Ravi Menon     | 2026-04-13T09:00:00.000Z | 2026-07-03T17:00:00.000Z | true      | 201    |
        | 5  | Harry     | Lindqvist| University of Edinburgh   | Computer Science   | 24       | C# Dev         | 1        | Engineering | Hannah Wells   | 2027-01-11T09:00:00.000Z | 2027-04-02T17:00:00.000Z | false     | 201    |
```

### US8 Update Spartan 
```java
Feature: Spartans
  As an admin,
  I want to be able to update current spartan information,
  So the business is up to date with our employees contacts.

  Scenario Outline: [TC - 016] Update a valid Spartan
  Given I am on the spartan put api with <id>
  When I input valid spartan credentials with body with <id>:
     """
            {
              "id": <id>,
              "firstName": "<firstName>",
              "lastName": "<lastName>",
              "university": "<university>",
              "degree": "<degree>",
              "course": {
                "id": 0,
                "name": "<courseName>",
                "stream": {
                  "id": <streamId>,
                  "name": "<streamName>",
                  "courses": []
                },
                "streamId": <streamId>,
                "trainer": "<trainer>",
                "startDate": "<startDate>",
                "endDate": "<endDate>",
                "spartans": []
              },
              "courseId": 0,
              "graduated": <graduated>
            }
            """
  Then I should get a HTTP code 204
    Examples:
      | id | firstName | lastName | university          | degree      | courseName | streamId | streamName | trainer       | startDate                | endDate                  | graduated |
      | 1  | Sparty    | McFlyer  | University of Rome  | Time Travel | TECH 301   | 1        | C# Dev     | Phil Anderson | 2027-01-11T09:00:00.000Z | 2027-04-02T17:00:00.000Z | false     |
      | 1  | Sparty    | McFlyer  | University of Rome  | Time Travel | TECH 302   | 1        | C# Dev     | Cathy French  | 2027-05-03T09:00:00.000Z | 2027-07-23T17:00:00.000Z | true      |
      | 1  | Martyn     | Sparton  | University of Milan | Physics     | TECH 303   | 1        | C# Dev     | Nish Mandal   | 2027-09-06T09:00:00.000Z | 2027-11-26T17:00:00.000Z | false     |
  Scenario Outline: [TC - 017] Update an invalid Spartan
  Given I am on the spartan put api with <id>
  When I input invalid spartan credentials with body <id>:
      """
            {
              "id": <id>,
              "firstName": "<firstName>",
              "lastName": "<lastName>",
              "university": "<university>",
              "degree": "<degree>",
              "course": {
                "id": 0,
                "name": "<courseName>",
                "stream": {
                  "id": <streamId>,
                  "name": "<streamName>",
                  "courses": []
                },
                "streamId": <streamId>,
                "trainer": "<trainer>",
                "startDate": "<startDate>",
                "endDate": "<endDate>",
                "spartans": []
              },
              "courseId": 0,
              "graduated": <graduated>
            }
            """
  Then I should get a HTTP code 400
    Examples:
      | id | firstName | lastName | university         | degree      | courseName | streamId | streamName | trainer       | startDate                | endDate                  | graduated |
      | 1  | Sparty    | McFly    | University of Rome | Time Travel | TECH 301   | 1        | C# Dev     | Phil Anderson | 2027-01-11T09:00:00.000Z | 2027-04-02T17:00:00.000Z | false     |
```

## Test Results
![img_7.png](img_7.png)
![img_8.png](img_8.png)

## Defect Report
![img_3.png](img_3.png)
![img_4.png](img_4.png)
![img_5.png](img_5.png)
![img_6.png](img_6.png)

## Unit testing Performed including Code Coverage metrics

| Metric | Value |
|:--|:--:|
| Java classes | 11 |
| Java lines of code | 414 |
| Feature files | 8 |
| Gherkin lines | 133 |
| Step definition classes | 8 |
| Helper classes | 2 (`tokenHelper`, `commonStepdefs`) |
| Endpoints covered | 8 / 8 (100%) |

Lines of code exclude comments and blank lines. Measured with the IntelliJ Statistic plugin. The Sparta API source (C#/.NET, ~1,400 lines) is included in the repo for the Docker build but is not part of these metrics. The tool used to get the code metrics was Statistic, a plugin on InteliJ
![img_9.png](img_9.png)


## Issues 
1. Refactor folder system: One of my issues was I create the repository on GitHub first. Because of this, the Maven layout for the folder structure was not present when I cloned the repo. So, I had to remake the whole folder structure to make sure tools like Maven worked.
2. Word issues: At first I started to create the report on Microsoft word but since my Microsoft license has ran out, I had to convert all the words from the document into markdown, which took time to convert.

## Testing Approach
1. Once the Docker container is running with Docker Desktop, I go over the Swagger UI documentation. On the docs, I observe how each endpoint works; what is the expected status code for a valid response? how about the status code for an invalid response?
    2. I also observe the different HTTP request methods associated with the endpoints and made sure that all of the methods are covered in the user stories.
    3. Sometimes Swagger UI will not provide enough information about the API, so I use Postman to futher investigate the behaviour of the APIs.
2. On Intelij, I create seperate files per endpoint. The endpoint file will contain a feature file per HTTP request method.
    3. In these files, the user stories will live here. Each feature file aims to have both HAPPY and SAD paths. In some cases there are endpoints that do not request a parameter or query, so they return a full collection of information.
    4. In the Stepdefs, the logic will be written down using assertEquals. Comparing the actual value and the expected value. If it is the same then it will return True, if not, then false.

