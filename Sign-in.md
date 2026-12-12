# Sign-in

FamilyOS has no passwords.

- **Magic link:** enter your email on `/login`. If the address may sign in, a link arrives that is valid for 15 minutes and works once. Opening it shows a button; only pressing it signs you in (mail scanners open links in advance). The answer on the page is always the same, whether the address exists or not.
- **Passkey:** after the first sign-in by link, the app offers to set up a passkey (fingerprint, face or device PIN). Next time, "Sign in with passkey" or the email field's autofill signs you in directly.
- **Registration:** with `REGISTRATION_OPEN=true` every address can create an account. With `false` only the `ADMIN_EMAIL` address and people with an invitation can.
- **Admin:** the account with the `ADMIN_EMAIL` address becomes admin on its first sign-in and can open `/admin`.

Limits: 5 link requests per minute and 30 per hour per IP address, 3 per address in 10 minutes, 10 link openings per minute per IP address.
