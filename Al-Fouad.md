# Al Fouad

This page contains information about configuring the Al Fouad FSP integration in a 121 Platform Instance.

## Environment Variables

| Variable                     | Required when         | Description                                        |
| ----------------------------- | ---------------------- | --------------------------------------------------- |
| `ALFOUAD_MODE`                 | Always                 | `EXTERNAL` to call the real Al Fouad API, `MOCK` otherwise |
| `ALFOUAD_API_URL`              | `ALFOUAD_MODE=EXTERNAL` | Base URL of Al Fouad's API                          |
| `CRON_ALFOUAD_RECONCILIATION`  | No (optional)          | Enables the nightly reconciliation cronjob          |

## Per-Program FSP Configuration

Each program using Al Fouad must have its own FSP configuration with these properties, set via the 121 portal or API:

| Property                | Required | Description                                  |
| ------------------------ | -------- | --------------------------------------------- |
| `accountAlfouad`          | **Yes**  | Account used for the Al Fouad integration     |
| `branchIdAlfouad`         | **Yes**  | Al Fouad branch ID                            |
| `usernameAlfouad`         | **Yes**  | Username for authentication                   |
| `passwordAlfouad`         | **Yes**  | Password for authentication                   |
| `publicKeyAlfouad`        | **Yes**  | Public key used to encrypt requests           |
| `senderFullNameAlfouad`   | **Yes**  | Full name of the sender                       |
| `senderPhoneNumberAlfouad`| **Yes**  | Phone number of the sender                    |

## Payment flow

When a payment is made to a registration with the Al Fouad FSP, a money transfer is created that the recipient can collect at an Al Fouad branch. Transactions are created with status `waiting`. A nightly reconciliation cronjob (`CRON_ALFOUAD_RECONCILIATION`) checks the status of waiting transactions with the Al Fouad API and updates them accordingly.
