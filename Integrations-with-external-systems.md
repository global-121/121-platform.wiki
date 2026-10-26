This is a diagram that models the third party integrations that are made in the 121-platform in an UML component diagram 3.0:
* Twilio is used for sending messages
* The Kobo integration can be used to load new registrations using survey forms and to update programs in the 121 platform using a kobo form definition
* The EspoCRM integration can be used to 'sync' registration entities between EspoCRM and 121. This can be used when a user wants to manage registrations in EspoCRM instead of 121
* The Financial Service Provider (FSP) integrations are use to provide the cash and voucher assistance. 
  * Some FSPs are connected via an API integration and in others users can download a csv file which has to be manually provided to the FSP
  * Some FSPs provide reconciliation data which provides insight in the status of cash or voucher assistance

[[/images/3d-party-integration-component-diagram.drawio.png|3rd party integrations component diagram 121 Service]]


# API endpoints used by external systems
## General 
- [kobo-connect](https://crm.510.global/#Instance/view/66b32b4190d547363)
  - POST /api/users/login
  - GET /api/programs/{programId}
    - ?formatProgramReturnDto=true
  - GET /api/programs/{programId}/metrics/export-list/{exportType}
    - exportType = registrations
  - POST /api/programs/{programId}/registrations
  - PATCH /api/programs/{programId}/registrations/{referenceId}
  - PATCH /api/programs/{programId}/registrations/status
    - ?dryRun=false&filter.referenceId=$in:{referenceId}
- [AccessRC-Connect](https://crm.510.global/#Instance/view/69c40023cf8b7e435)
  - POST /api/users/login
  - POST /api/programs/{programId}/registrations
  - PATCH /api/programs/{programId}/registrations/status
    - ?filter.referenceId=$in:{referenceIds}&dryRun=false
  - PATCH /api/programs/{programId}/registrations/{referenceId}
  - GET /api/programs/{programId}/payments/{paymentId}/events
  - GET /api/programs/{programId}/payments/{paymentId}/transactions
  - GET /api/programs/{programId}/metrics/export-list/registrations
  - POST /api/programs/{programId}/payments/
    - ?sortBy=registrationProgramId:DESC&filter.status=included&dryRun=false
- [121 Vodacash Converter](https://crm.510.global/#Instance/view/68de768aa8547288e)
  - None
- [121 Invoicing Tool](https://crm.510.global/#Instance/view/68de77277c8121661)
  - POST /api/users/login
  - GET /api/exchange-rates
  - GET /api/programs/{programId}
  - GET /api/programs/{programId}/metrics/program-stats-summary
  - GET /api/programs/{programId}/transactions
- [Scandroid](https://crm.510.global/#Instance/view/68dbca322d3a99c69)
  - POST /api/users/login
  - GET /api/programs/{programId}
  - GET /api/programs/{programId}/fsp-configurations
  - POST /api/programs/{programId}/payments/{paymentId}/excel-reconciliation
  - GET /api/programs/{programId}/payments/{paymentId}/transactions
  - GET /api/programs/{programId}/registrations/{id}
  - GET /api/programs/{programId}/transactions
- [121 Translate program](https://crm.510.global/#Instance/view/68de7d2f21f568c3a)
  - POST /api/users/login
  - GET /api/programs/{programId}
  - PATCH /api/programs/{programId}/registration-attributes/{programRegistrationAttributeName}
- [121 Mass update message templates](https://crm.510.global/#Instance/view/68de7d911a3547bd6)
  - POST /api/users/login
  - GET /api/notifications/{programId}/message-templates
  - POST /api/notifications/{programId}/message-templates
  - PATCH api/notifications/{programId}/message-templates/{type}/{language}
- [121 Calculate Indicators](https://crm.510.global/#Instance/view/696f4202ab46d9b79)
  - POST /api/users/login
  - GET /api/programs/{programId}/metrics/export-list/registrations
    - ?filter.created=$gt:{dateFrom}T00:00:00.000Z&filter.created=$lt:{dateTo}T00:00:00.000Z
  - GET /api/programs/{programId}/transactions
    - ?fromDate={dateFrom}T00:00:00.000Z&toDate={dateTo}T00:00:00.00
- [121 Default Dashboard](https://crm.510.global/#Instance/view/68de35a9d96996728)
  - POST /api/users/login
  - GET /api/programs/{programId}
  - GET /api/programs/{programId}/payments
    - ?limit=100
  - GET /api/programs/{programId}/payments/{paymentId}/transactions
  - GET /api/programs/{programId}/registrations
    - ?limit=40000
- [ODK-to-121](https://github.com/rodekruis/ODK-to-121)
  - POST /api/users/login
  - GET /api/programs/{programId}
  - GET /api/programs/{programId}/attributes
    - ?includeProgramRegistrationAttributes=true
  - POST /api/programs/{programId}/registration-attributes
  - PATCH /api/programs/{programId}/registration-attributes/{programRegistrationAttributeName}
  - GET /api/programs/{programId}/fsp-configurations
  - GET /api/programs/{programId}/registrations
    - ?limit=1000&page={page}&select=referenceId
  - POST /api/programs/{programId}/registrations
- [PAM - 121 Extension Template](https://crm.510.global/#Instance/view/66cd7dee0498d619c)
  - Not set up yet

## NLRC
- [Schoolmaaltijden Programma - OCW](https://crm.510.global/#Instance/view/664cbb4492547d4c8)
  - POST /api/users/login
    - [121 - get auth Cookie](https://ocw.510.global/#BpmnFlowchart/view/644bb0aa895ea0498)
  - PATCH /api/notifications/{programId}/message-templates/{type}/{language}
    - [121 - update message templates](https://ocw.510.global/#BpmnFlowchart/view/657b211623d7a3ae6)
  - POST /api/programs/{programId}/registrations
    - [PA - 2 - Create PA in 121](https://ocw.510.global/#BpmnFlowchart/view/646b376d2842a123e)
  - PATCH /api/programs/{programId}/registrations/{referenceId}
    - [PA - Update 121 - nlrc.121.portal](https://ocw.510.global/#BpmnFlowchart/view/64e334db632c0fbce)
  - PATCH /api/programs/{programId}/registrations/status
    - ?filter.referenceId={$referenceId}
      - [PA - End Inclusion PA in Espo and 121](https://ocw.510.global/#BpmnFlowchart/view/64c7cdf22f08ad588)
      - [PA - Set PA to "included" in 121](https://ocw.510.global/#BpmnFlowchart/view/66cf2501735834939)
    - ?dryRun=false&filter.referenceId=$in:{$referenceId}
      - [Registration - link visa activated date field and boolean field](https://ocw.510.global/#BpmnFlowchart/view/665db1493f1fedd50)
- [Food Program Automation of Processes](https://crm.510.global/#Instance/view/68de7577507a6a1f7)
  - POST /api/users/login
  - GET /api/programs/{programId}/metrics/export-list/{exportType}
    - exportType = unused-vouchers
    - exportType = registrations
    - exportType = intersolve-visa-card-details
  - GET /api/programs/{programId}/registrations
    - ?limit=40000
    - _Still need to be rewritten so that we get the right information in an easier and faster way (not both via export-list and registrations)_
  - GET /api/programs/{programId}/registration-events
    - ?fromDate={fromDate}
  - GET /api/programs/{programId}/registrations/{id}
  - POST /api/programs/{programId}/registrations/message
    - ?filter.referenceId=$in:{referenceIds}
  - PATCH /api/programs/{programId}/registrations/{referenceId}
  - GET /api/programs/{programId}/registrations/{registrationId}/activities
  - PATCH /api/programs/{programId}/registrations/status
    - ?filter.referenceId=$in:{referenceIds}&dryRun=false
  - POST /api/programs/{programId}/registrations/{referenceId}/fsps/intersolve-visa/wallet/cards/{tokenCode}/close
- [121 Mass download paper vouchers](https://crm.510.global/#Instance/view/68de77f9c32e74e74)
  - POST /api/users/login
  - GET /api/programs/{programId}/fsps/intersolve-voucher/voucher/image-paper
    - ?referenceId={referenceId}&paymentId={paymentId}
  - GET /api/programs/{programId}/payments
  - GET /api/programs/{programId}/payments/{paymentId}/transactions
    - ?limit=1000000&filter.status=$ilike:success&filter.fspName=$ilike:paper

## NLRC Dashboards
- [OCW Data Integrity Dashboard](https://crm.510.global/#Instance/view/68de348f831daf117)
  - NLRC semantic model: Directly on database
- [Food Program (BvP) Dashboard](https://crm.510.global/#Instance/view/67f66b7493913b5eb)
  - GET /api/programs/{programId}/payments/{paymentId}/transactions
    - ?limit=100000
  - GET /api/programs/{programId}/registrations
    - ?limit=30000&sortBy=registrationCreated%3ADESC
  - GET /api/programs/{programId}/users
- [Food Program (BvP) Partner Dashboard](https://crm.510.global/#Instance/view/67f67b48b1acdee34)
  - Same as above
- [OCW Monitoring Dashboard](https://crm.510.global/#Instance/view/67f66ce48aa09c0bb)
  - None
- [OCW & BvP CardFinder Dashboard](https://crm.510.global/#Instance/view/67f66e5f4c1338309)
  - Directly on database
- [Redline OCW Dashboard](https://crm.510.global/#Instance/view/66e162449f6e75cdc)
  - None
 
## KRCS
- [121 Create program KRCS](https://crm.510.global/#Instance/view/68f8e389e3c4f6d46)
  - POST /api/users/login
  - POST /api/programs
  - POST /api/programs/{programId}/fsp-configurations
  - PUT /api/programs/{programId}/users/{userId}
  - PUT /api/programs/{programId}/approval-thresholds
- [121-ESR integration](https://crm.510.global/#Instance/view/68dbd457c1606f090)
  - POST /api/users/login
  - GET /api/programs/{programId}
  - GET /api/programs/{programId}/registrations
    - ?limit=40000
  - GET /api/programs/{programId}/registrations
    - ?filter.referenceId=$eq:{referenceId}
  - POST /api/programs/{programId}/registrations
  - GET /api/programs/{programId}/registration-events
  - GET /api/programs/{programId}/transactions
    - ?format=json&fromDate={yesterday}&toDate={today}
  - GET /api/users

## Sri Lanka
- [Sri Lanka Web App](https://crm.510.global/#Instance/view/69a0851e92d569460)
  - POST /api/users/login
  - GET /api/programs/{programId}/users
  - GET /api/programs/{programId}/registrations
    - ?limit=40000
  - PATCH /api/programs/{programId}/registrations/{referenceId}