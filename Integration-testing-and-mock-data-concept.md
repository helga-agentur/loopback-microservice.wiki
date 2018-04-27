The purpose of this document is to describe an integration testing strategy for microservices solely relying on mocked data _i.e._ fixtures.

## Problem

Our microservices are distributed, containerized loopback applications. We try to achieve a fully automated testing, integrating and deployment workflow. Since these ecosystems are usually growing fast, the orchestration of services as well as the requirements in terms of hardware exceed the available resources (especially in local environments such as our development laptops). Spinning up dozens of containers for testing and seed them with data is a tedious and complex task, leading to an enormous overhead. Nevertheless, working integration tests are crucial to the health of our system. 

## Approach

A first approach to overcome these limitations is to work with completely mocked services. But creating mock data is tedious (and hard to maintain).

### Gather Mock Data

  - **Record mocked data during tests**. Run the tests and record all the request response pairs _e.g._ using an environment specific middleware. The result of the recording will be stored in files which will be exposed as part of the npm package of the microservice. Extending the tests will not only improve the quality of the application, it will also improve the quality as well as the quantity of available requests for the testing of dependent services.
  - **Record data on the staging servers**. Hook in the corresponding middleware on the staging/testing servers.
  - **Crawl API** using a file that specifies the required requests? (Needs seeded data).

### Expose Mock Data to other services

  - Every service will be published as npm package.
  - The remote services a particular service consumes are registered as dev dependency.
  - Every service will expose the request response pairs (load them asynchronously from the file system).
 
```Javascript
  const languageService = require('@joinbox/language-service');
  const availableMockData = await languageService.mock.getApiData();
```

### Update Mock Data

  - Every time the mock data of a service is updated we need to version the package (and upfront regenerate the data, probably via hooks).
  - Every time a service package updates its version (hook in the consuming service), the consuming service needs to check for changes in the mock data of the service it consumes and needs to update its own mock data (we need to prevent cyclic updates). This happens on the ci server.
  - Since the tests on the ci are only triggered if there are changes, we need builds that run on a regular base (or can be triggered manually).

### Mock services

We should provide a way to start up the service as a mock service. 

  - The mock service only serves the requests that were recorded (required requests need to be added to the remote service's test or a registry of files, so they get exposed). 
  - The service either be a simple express application with all endpoints or a simple router.
  - The service could also be mocked using nock

```Javascript
const languageService = require('@joinbox/language-service');
const mockLanguageService = await languageService.mock.start(options);
```