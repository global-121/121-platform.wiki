The 121 API-endpoints are protected by specific, program-specific permissions on one hand (see [Roles and permissions in the 121 Platform User Manual](https://manual.121.global/users/description-roles/)), and an "`isAdmin`" user-attribute on the other hand, which is valid across programs and protects sensitive endpoints.

Additionally, there is the "`isOrganizationalAdmin`" user-attribute, which also runs across programs, but has limited access compared to "`isAdmin`". It is meant for an account-manager.

It protects:
- `POST /users`  
  To create additional users.  
  Note: This endpoint can only create users with "`isOrganizationalAdmin=false`". When needed, the user can subsequently be updated to "`isOrganizationalAdmin=true`" (using the `PATCH /users/:userId` endpoint), by an "isAdmin"-user.

- `PATCH /users/password`  
  So the account-manager can reset the password of their own account (only).

- `POST /programs`  
  To create new programs.

- `PATCH programs/:programId/registrations`  
  ...[TBD]

Note: In practice "`isAdmin`"-users should _also_ have the "`isOrganizationAdmin`"-attribute as otherwise they would not have access to above endpoints. This is not enforced in code, but is expected to be handled in each database (handled at release via a one-time migration). 


