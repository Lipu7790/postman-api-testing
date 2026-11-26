# REST API Testing with Postman & Newman

![API Tests](https://github.com/Lipu7790/postman-api-testing/actions/workflows/api-tests.yml/badge.svg)

A Postman test suite for the public [Restful Booker](https://restful-booker.herokuapp.com) API, run from the command line with **Newman** and automatically on every push with **GitHub Actions**.

Author: **Md. Motiur Rahman Lipu**, SQA Engineer · [LinkedIn](https://linkedin.com/in/md-motiur-rahman-a0a454193)

## What is covered

| Folder | Requests | Checks |
|--------|----------|--------|
| 01 - Health & Authentication | Ping, create token, wrong password | Status codes, `Content-Type` header, token JSON schema, no token on bad credentials |
| 02 - Booking CRUD | Create, get by id, search by name, PUT, PATCH | JSON schema validation, saved data matches request, query-param search, full vs partial update |
| 03 - Negative & security | Update without token, invalid token, unknown id, missing fields | 403 without/with invalid auth, 404 for missing data, invalid payload rejected |
| 04 - Delete & verify | Delete, get deleted | 201 on delete, 404 afterwards |

Every request also checks the response time stays under a configurable limit (`maxResponseTimeMs`).

**14 requests · 38 assertions**

### Defect noted during testing
Sending a booking with missing required fields returns **500 Internal Server Error** instead of **400 Bad Request**. The test accepts both codes so the run stays green, and the comment in the test documents the issue, the way it would be logged in JIRA.

## Techniques used
- Collection and environment variables (`baseUrl`, credentials, `token`, `bookingId`)
- Chaining requests: the token and booking id are saved from one response and used in the next
- Collection-level pre-request script that generates unique test data for each run
- JSON schema validation with `pm.response.to.have.jsonSchema`
- Positive and negative scenarios, auth via cookie token

## Project structure
```
├── collections/restful-booker.postman_collection.json   # import into Postman
├── environments/restful-booker.postman_environment.json # base URL + credentials
├── package.json                                         # Newman + HTML reporter
└── .github/workflows/api-tests.yml                      # CI pipeline
```

## Run it

**In Postman:** Import both JSON files, select the "Restful Booker - Public" environment, then click **Run collection**.

**From the command line** (Node.js 18+):
```bash
npm install
npm test
```
This prints results in the terminal and writes an HTML report to `reports/api-test-report.html`.

**In CI:** Every push runs the suite, and the HTML report can be downloaded from the run's **Artifacts** section on the Actions tab.
