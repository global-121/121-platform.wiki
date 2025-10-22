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

## K6 load testing tool
> [!NOTE]
> K6 tests have been reduced to a single test that requires its own isolated environment.
> Full load tests have been removed entirely, along with their associated workflow.

You can execute or add new automated performance/load tests using k6 tool. Documentation and repository you can find here: https://github.com/global-121/121-platform/tree/main/k6

## Jest Performance Test Suite

You can execute or add new performance tests using the Jest framework. Jest is widely used for integration API tests, but with a few extra tweaks it can serve perfectly as a load testing tool. The suite for performance tests is located under `121-platform/services/121-service/test/performance`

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