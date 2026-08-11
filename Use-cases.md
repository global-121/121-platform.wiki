This page contains documentation for a selection of Use Cases of an [[Elementary Business Process|Elementary Business Processes]] or part of it that can be considered as complex and need more detailed documentation. The conceptual "inner workings" of a Use Case are visualized as a so-called Scenario: a conceptual dialogue between the System (121 Platform) and an Actor. This Scenario is visualized as a UML Activity Diagram. Read more about [UML Activity Diagrams on Wikipedia](https://en.wikipedia.org/wiki/Activity_diagram).

## Test

```uml
@startuml
title scenario Process Al Fouad Transaction Job

start

:System initiates or retries transaction event;
note left
  Handles 2 retry types correctly:
  1. Payment Retry: transaction has status Failed and the
     user retries the payment it belongs to.
  2. Queue Retry: the worker crashed / timed out mid-job
     and the processor picks up the same job again.
  Transaction is set to 'waiting' here so it is not retried
  while we are about to create it at Al Fouad.
end note

:System reads Al Fouad request identity
(account, branch, username, password, public key)
from the program FSP configuration;

:System looks for an existing alfouad_transaction
for this transactionId whose status is null;
note left
  Recovers an in-flight transaction after a crash or a
  timeout during create, so we reuse its ReferenceNumber
  instead of creating a second transaction.
end note

if (Existing transaction with status = null?) then (no)
  :System counts failed transaction attempts
   for this transactionId;
  :System generates ReferenceNumber;
  note right
    ReferenceNumber = generateUUIDFromSeed(
      referenceId + transactionId + failedTransactionAttempts)
    - Payment Retry: attempts++ -> NEW reference.
    - Queue Retry: same attempts -> SAME reference, so
      Al Fouad answers 822 and we reconcile the existing one.
  end note
  :System stores alfouad_transaction
   (ReferenceNumber, status = null);
else (yes)
  :System reuses the stored ReferenceNumber;
endif

:System authenticates and calls
 Al Fouad TransactionCreate;
note right: RSA-encrypted password inside a Base64 <Authentication> Bearer token.

switch (Outcome?)
case (State=1 success)
  :System stores TransactionUID and sets status = created;
  :System leaves transaction on 'waiting'
   and creates a success transaction event;

case (State=0, 822 duplicate or timeout)
  :System calls TransactionByRef
   with the same ReferenceNumber;
  if (Transaction found at Al Fouad?) then (yes)
    :System stores TransactionUID and maps lifecycle state
     (Paid=3 -> success, Canceled=5 -> error, 1/2/4 -> waiting);
    :System leaves transaction on 'waiting'
     and creates a success transaction event;
  else (no)
    if (Reason was 822 duplicate?) then (yes - inconsistent)
      :Duplicate reported but reference not found:
       set transaction 'error' and raise an alert;
    else (timeout - not created)
      :System leaves status = null and transaction on 'waiting';
      note right
        Reconciliation / the next attempt reuses the SAME
        ReferenceNumber to create it (no self-requeue,
        no infinite loop).
      end note
    endif
  endif

case (State=0, other error e.g. 45)
  :System sets alfouad_transaction status = failed;
  :System updates transaction to 'error'
   and creates related event;
endswitch

:System updates Redis in-progress set;
stop
@enduml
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