# Load testing the platform

You can create large data sets for load/performance testing in multiple ways:

## By using a seed script which also creates mock data

- You can now use the seed endpoint also to immediately create mock data
- Currently, it works only for nlrc-multiple, and within that only loads data for OCW program. If needed for other programs, we can clone and adapt this one as needed.
- You can specify with parameters how much registrations, transactions and messages you want
- The underlying scripts blow up data in the database directly, which is really fast.

## Via 121's import function

- You can use 121's import function to import any large data set that you want. 
- This will take a bit of time, but will you more control over diverse data.
- Also, this will not give you any transactions, messages, etc. yet

### Generating test data
The following library can generate a CSV-file with large amounts of data:
https://github.com/TheBlackHacker/csv-test-data-generator
 
Download generator.js(+related code) from the link above.
One of the following commands can be used to generate a test data set:
 
### NLRC

```
node generator.js \ 
    "id,note,phoneNumber,preferredLanguage,fspName,paymentAmountMultiplier,namePartnerOrganization,nameFirst,nameLast,vnumber,whatsappPhoneNumber" \
    "seq,alpha(0),digit(11),pick(en|nl),pick(Intersolve-whatsapp|Intersolve-no-whatsapp),pick(1|2),alpha(10),first,last,digit(10),digit(11)"  \
    5000 121-registered-pa_5000.csv
```

## Jest Performance Test Suite

You can execute or add new performance tests using the Jest framework. Jest is widely used for integration API tests, but with a few extra tweaks it can serve perfectly as a load testing tool. The suite for performance tests is located under `121-platform/services/121-service/test/performance`

## Performance Tests

This directory contains performance tests for the 121-service that are automatically executed in CI via a scheduled cronjob. Tests are distributed across 3 shards to enable parallel execution and optimize CI runtime.

### Adding New Performance Tests

To add a new performance test:

1. Create a new test file in the `/test/performance/` directory
2. Add a shard constant at the top of your test file:
```typescript
const PERFORMANCE_TEST_SHARD = 1; // Choose shard 1, 2, or 3
void PERFORMANCE_TEST_SHARD; // Prevents "unused variable" warnings, used by CI for discovery
```

3. The test will be automatically discovered and included in the CI workflow

### Automatic Discovery

The GitHub Actions workflow automatically:

- Scans all `*.test.ts` files in the `/test/performance/` directory
- Searches for `PERFORMANCE_TEST_SHARD` constants using grep
- Groups tests by their shard number (1, 2, or 3)
- Generates a test matrix for parallel execution across exactly 3 shards
- Runs tests in parallel, with each shard running independently

This means you don't need to manually update the workflow file when adding new tests - just include the `PERFORMANCE_TEST_SHARD` constant in your test file and it will be automatically included in the CI runs.

## Shard Selection Guidelines

When choosing a shard number, consider the test's execution time and resource usage:

- **Shard 1**: Fast tests non-resource intensive operations
- **Shard 2**: Resource intensive tests
- **Shard 3**: Long-running tests

The system is limited to exactly 3 shards to balance parallelisation with CI resource usage. Choose the shard that best matches your test's performance profile to ensure optimal distribution across the available shards.

## Current Test Distribution

- **Shard 1**: 7 tests - Fast execution, minimal resource usage
- **Shard 2**: 1 test - High resource requirements
- **Shard 3**: 1 test - Long execution time

> **Note**: As the test suite grows, monitor shard execution times and consider rebalancing tests to maintain roughly equal runtime across all shards and/or add more shards when needed.

## Performing the tests
You should use a **_production_** build to test the performance. The backend does not have a (separate) build optimized for production, it just has one, so you can just run it as normal when running performance tests against it.
When testing, throttle the internet connection to 'Fast 3G'. This way we can simulate a slow(er) connection.

**IMPORTANT**: Watch out with testing bulk messages, we don't want to spend our Twilio funds.
And we want to test _our own code_ and not someone else's code, so make sure to set the `MOCK_TWILIO` and `MOCK_INTERSOLVE` ENV-variables. 

When performing the tests, the core features should at least be tested:
- Registering a PA
- Bulk actions (including etc.)
- Using the PA table (filtering etc.)
- Doing a payment
- Exporting

## Measurements
- Screens shouldn't take longer than 2 seconds to load
- No API calls are timing out