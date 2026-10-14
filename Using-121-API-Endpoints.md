## 1. Authentication

- **Login:**
  - Before using the API endpoints, log in as an admin. This can be done using the `POST/api/users/login` endpoint with credentials from Bitwarden.

## 2. Execution Process

1. **Select the API Endpoint:**
   - Click on the desired API endpoint.
2. **Try It Out:**
   - Select the `Try it out` option.
3. **Input Data:**
   - Enter the required data fields. You may use the default input in the request body as an example.
4. **Execute and Review:**
   - Click `Execute` to run the request.
   - **Response Codes:**
     - [Informational responses (100 – 199)](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status#information_responses)
     - [Successful responses (200 – 299)](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status#successful_responses)
     - [Redirection messages (300 – 399)](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status#redirection_messages)
     - [Client error responses (400 – 499)](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status#client_error_responses)
     - [Server error responses (500 – 599)](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status#server_error_responses)
   - **Response Body:** Contains detailed information depending on the endpoint used.

## 3. HTTP Request Methods Used by 121 API Endpoints

- **`GET`**: Retrieve data from a specified resource.
- **`POST`**: Submit an entity to a specified resource, potentially altering the server's state.
- **`PATCH`**: Apply partial modifications to a resource.
- **`PUT`**: Replace all current representations of the target resource with the request payload.
- **`DELETE`**: Remove the specified resource.

## 4. Highlighted 121 API Endpoints Used by Cash-IM

> **Important:** To get the ID of the program, go to the program in the portal and check the URL, e.g., `https://portal.demo.121.global/program/[id]/payment`.

<details>
  <summary><strong>fsps</strong></summary>
  
  - `GET /api/fsps` - Get all enabled Financial Service Providers.
  - `GET /api/fsps/{fspName}` - Get Financial Service Provider (Fsp) by name.

</details>

<details>
  <summary><strong>fsps/intersolve-voucher</strong></summary>
  
  - `GET /api/programs/{programId}/fsps/intersolve-voucher/instructions` - Get Intersolve voucher instructions image for use in WhatsApp messages via Twilio.
  - `POST /api/programs/{programId}/fsps/intersolve-voucher/instructions` - Upload Intersolve voucher instructions image.

</details>

<details>
  <summary><strong>instance</strong></summary>
  
  - `POST /api/scripts/reset` - Reset the instance database. _Details about seed scripts and other inputs to follow._

</details>

<details>
  <summary><strong>notifications</strong></summary>

- `GET /api/notifications/{programId}/message-templates` - Retrieve all message templates for a program.
- `POST /api/notifications/{programId}/message-templates` - Create a message template.
- `DELETE /api/notifications/{programId}/message-templates/{type}` - Delete message template(s) by type and optionally by language.
- `PATCH /api/notifications/{programId}/message-templates/{type}/{language}` - Update message template.

</details>

<details>
  <summary><strong>programs</strong></summary>
  
  - `POST /api/programs` - Create a new program. _Details on Kobo creation to follow._
  - `GET /api/programs/{programId}` - Retrieve program details by ID.
  - `DELETE /api/programs/{programId}` - Delete a program and all related data.
  - `PATCH /api/programs/{programId}` - Update program details.
  - `GET /api/programs/{programId}/fsp-configuration` - Retrieve all ProgramFspConfigurationEntity for a specific program.
  - `POST /api/programs/{programId}/fsp-configuration` - Create a ProgramFspConfigurationEntity for a program.
  - `PUT /api/programs/{programId}/fsp-configuration/{programFspConfigurationId}` - Update ProgramFspConfigurationEntity.
  - `POST /api/programs/{programId}/program-questions` - Create program questions.
  - `PATCH /api/programs/{programId}/program-questions/{programQuestionId}` - Update a program question.
  - `DELETE /api/programs/{programId}/program-questions/{programQuestionId}` - Delete a program question and associated answers.

</details>

<details>
  <summary><strong>programs/registrations</strong></summary>
  
  - `PATCH /api/programs/{programId}/registrations` - Bulk update registrations via a CSV file.

</details>

<details>
  <summary><strong>roles</strong></summary>
  
  - `GET /api/roles` - Retrieve all user roles.
  - `POST /api/roles` - Create a custom user role. Default role names are reserved and return `400 Bad Request`.
  - `PUT /api/roles/{userRoleId}` - Update a custom user role. Default roles cannot be updated and return `400 Bad Request`.
  - `DELETE /api/roles/{userRoleId}` - Delete a custom user role. Default roles cannot be deleted and return `400 Bad Request`.

Default roles are synchronized to their standard labels and permissions on startup. Create a separate custom role when a different permission set is needed.
During upgrade, existing permission differences on default roles are migrated to custom roles so affected users keep their effective permissions.

</details>

<details>
  <summary><strong>users</strong></summary>
  
  - `GET /api/programs/{programId}/users/search` - Search for a user based on their username.
  - `POST /api/users` - Register a new user.
  - `DELETE /api/users/{userId}` - Delete a user by their user ID.
  - `POST /api/users/login` - Log in an existing user.
  - `PATCH /api/users/password` - Reset a user password without needing the current password.

</details>

## 5. Tips

- For `PATCH` endpoints, you do not need to fill all the fields in the body; you can provide input only for the fields you want to change.
- Some FSPs can be configured per program using the FSP configuration _(only Excel?)_. For more information on using the API endpoint with Excel, refer to the documentation here: [Excel Payment Instructions FSP](https://github.com/global-121/121-platform/wiki/Excel-payment-instructions-FSP).

[Home Page](./Home)
