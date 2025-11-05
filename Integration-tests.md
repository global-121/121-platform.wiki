## What are Integration tests?
Integration tests are a type of software testing that evaluates how multiple software components work together in an application or system. They test the interactions between different modules, components, or services to ensure that they function correctly and produce the expected results.

In an integration test, the individual components are combined and tested as a group, rather than tested individually in isolation. Integration tests are often conducted after unit testing to verify that the different units or modules work correctly when integrated together.

We use a form of integration tests called API tests. API tests can be used to ensure that APIs work as expected and that they meet the specifications and requirements of the application. API tests can verify that the API functions correctly, handles inputs and outputs properly, and returns the expected results.

## How to describe Integration (API) tests?
We use SuperAgent for these API tests:

https://ladjs.github.io/superagent/

## How to write Integration tests

The test files can be found in the `/test` folder of the 121-service. You can make a new `*.test.ts` file to create a new test.  

(The `.test.` part in the name is required, as this is used to 'find' all relevant files by the test-runner.)

## How to run Integration tests

All configuration/set-up to run the integration-tests is contained in the Docker-container of the 121-service.  
So be sure to run all commands below within the shell of the Docker-container, or prefixed with `docker exec 121-service `

- To run all integration tests once: `npm run test:integration:all`
- To watch for changes on all test-files: `npm run test:integration:watch`
- To run all tests in a specific file: (in this example it will run `update-pa.test.ts`): `npm run test:integration:all 'update-pa'`
- Other options are in the Jest CLI docs: https://jestjs.io/docs/cli

## Exception: Running `retryFailedJobsOnStartupDuringQueueProcessing.test.ts`

This test requires a special setup because it must remain active while the 121-service restarts.

### Requirements

1. Run 121-service in production mode:
```bash
   npm run start:services:ci:production
```

2. Execute the test using:
```bash
   npm run test:integration:local
```

### Why this setup is needed

- **Production mode** ensures that 121-service properly restarts during the test's 'reset' process
- **Running outside Docker** (`npm run` instead of `docker exec 121-service`) keeps the test process active while the service restarts inside its container
- **The `:local` variant** includes the `--env-file=../.env` flag, which imports environment variables that are not accessible from within the Docker container
