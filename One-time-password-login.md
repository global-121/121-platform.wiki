This page contains information about letting users log in with a one-time password (OTP) sent to their email address, instead of their regular password.

## Usage

1. On the login page of the 121 Portal, the user enters their email address and chooses to log in with a code.
2. A 6-character code is sent to that email address (subject: "Your 121 Portal sign-in code").
3. The user enters or pastes the code. They are logged in automatically once the full code is entered.

Users can switch between logging in with a code and with their password on the login page.

### Rules

- A code consists of 6 characters: digits and letters. It is **not** case sensitive.
- A code expires after **10 minutes**, and can only be used **once**.
- A new code can be requested after **60 seconds**. Requesting a new code invalidates the previous one.
- After **5** wrong attempts, the user is locked out from logging in with a code for **15 minutes**. During that time, no new code can be requested. Logging in with a password is still possible.

### Who can use it?

- All users that log in with a username (email address) and password.
- Users that log in via [[Single Sign-On]] (Microsoft Entra ID) do **not** receive a code. They should keep using SSO.

### Troubleshooting

- **"I didn't receive an email"**
  - Check the spam folder.
  - Check that the email address is exactly the username of the user in the 121 Platform. For security reasons, the portal does not show whether a user exists, so a typo will not result in an error message.
  - Check that the user is not an SSO user (see above).
  - A new code can only be requested 60 seconds after the previous one.
- **"My code doesn't work"**
  - The code may have expired (after 10 minutes), already been used, or been replaced by a newer code. Request a new code.
- **"I'm locked out"**
  - Wait 15 minutes and request a new code, or log in with a password instead.

## Implementation

### API endpoints

- `POST /api/users/one-time-password` - Request a code for a user. Always returns `202 Accepted`, whether the user exists or not.
- `POST /api/users/login/one-time-password` - Log in with a username and code. Returns `401 Unauthorized` for an unknown user, or for an invalid, expired or locked code.

Codes are stored hashed in the `user_one_time_password` table, with at most one active code per user.

---

For more information of the software architecture, see:

[[Software Architecture]]
