This page contains documentation for a selection of Use Cases of an [[Elementary Business Process|Elementary Business Processes]] or part of it that can be considered as complex and need more detailed documentation. The conceptual "inner workings" of a Use Case are visualized as a so-called Scenario: a conceptual dialogue between the System (121 Platform) and an Actor. This Scenario is visualized as a UML Activity Diagram. Read more about [UML Activity Diagrams on Wikipedia](https://en.wikipedia.org/wiki/Activity_diagram).

## Test
```mermaid
flowchart TD
    A([Start]) --> B["Initiate/retry event: transaction set to 'waiting'"]
    B --> C["Read Al Fouad request identity from program FSP config"]
    C --> D["Find alfouad_transaction for transactionId with status = null"]
    D --> E{"Existing transaction with status = null?"}
    E -->|no| F["Count failed transaction attempts"]
    F --> G["Generate ReferenceNumber = UUIDv5(referenceId + transactionId + failedAttempts)"]
    G --> H["Store alfouad_transaction (ReferenceNumber, status = null)"]
    E -->|yes| I["Reuse stored ReferenceNumber"]
    H --> J["Authenticate and POST TransactionCreate"]
    I --> J
    J --> K{"Outcome?"}
    K -->|"State=1 success"| L["Store TransactionUID, status = created"]
    K -->|"822 duplicate / timeout"| M["GET TransactionByRef (same ReferenceNumber)"]
    K -->|"other error e.g. 45"| N["status = failed; transaction to 'error' + event"]
    M --> O{"Found at Al Fouad?"}
    O -->|yes| P["Store TransactionUID; map state (Paid to success, Canceled to error, 1/2/4 to waiting)"]
    O -->|no| Q{"Reason was 822?"}
    Q -->|"yes: inconsistent"| R["Transaction to 'error' + alert"]
    Q -->|"no: timeout, not created"| S["Leave status = null, transaction stays 'waiting'; reconciliation / next attempt reuses same ReferenceNumber"]
    L --> T["Leave transaction 'waiting' + success event"]
    P --> T
    T --> U["Update Redis in-progress set"]
    U --> V([End])
    N --> V
    R --> V
    S --> V
```

## Use case: Log in via multi-tenant SSO

[[/images/use-case-log-in-via-sso-against-multi-tenant-app.drawio.png]]

## Use case: Process Intersolve Voucher Transaction Job

[[/images/use-case-process-intersolve-voucher-transaction-job.drawio.png]]

## Use case: Send status callback Intersolve Voucher

[[/images/use-case-send-status-callback-intersolve-voucher.drawio.png]]

## Use case: Claim digital voucher Intersolve Voucher

[[/images/use-case-claim-digital-voucher-intersolve.drawio.png]]

## Use case: Process Intersolve Visa Transaction Job

[[/images/use-case-process-intersolve-visa-transaction-job.drawio.png]]

## Use case: Link card on site Intersolve Visa

[[/images/use-case-intersolve-visa-link-card-on-site.drawio.png]]

## Use case: Replace card (by mail/on site) Intersolve Visa

[[/images/use-case-intersolve-visa-replace-card.drawio.png]]

## Use case: Process Safaricom Transaction Job

[[/images/use-case-process-safaricom-transaction-job.drawio.png]]

## Use case: Process Safaricom Transfer callback Job

[[/images/use-case-process-safaricom-transfer-callback-job.drawio.png]]

## Use case: Process Onafriq Transaction Job

[[/images/use-case-process-onafriq-transaction-job.drawio.png]]

## Use case: Process Onafriq Callback Job

[[/images/use-case-process-onafriq-callback-job.drawio.png]]

## Use case: Process Commercial Bank of Ethiopia Transaction Job
[[/images/use-case-process-commercial-bank-ethiopia-transaction-job.drawio.png]]

## Use case: Process Cooperative Bank of Oromia Job
[[/images/use-case-process-cooperative-bank-of-oromia-transaction-job.drawio.png]]

## Use case: Process Nedbank Transaction Job

[[/images/use-case-process-nedbank-transaction-job.drawio.png]]

## Use case: Process Airtel Transaction Job

[[/images/use-case-process-airtel-transaction-job.drawio.png]]

## Use case: Process MTN Transaction Job

[[/images/MTN_transaction_flow.png]]

## Use case: Process MTN Transfer callback Job

[[/images/MTN_callback_flow.png]]

## Save Transaction progress and update payment count & registration status

[[/images/use-case-save-transaction-progress-and-update-related-data.drawio.png]]

## Use case: Process Excel Reconciliation

[[/images/use-case-process-excel-reconciliation.png]]

## Use case: Send message to PA

[[/images/use-case-send-message-to-pa.drawio.png]]

## Use case: Do job from Message Queue

[[/images/use-case-do-job-from-message-queue.drawio.png]]