# Security policy

## Reporting
Please report vulnerabilities privately to the maintainers rather than opening a
public issue.

## API deserialization / mass assignment — non-negotiable rules

`User.from_dict` (`app/models.py`) turns client-supplied request JSON into model
attributes for both `PUT /api/users/<id>` and the **unauthenticated** `POST /api/users`.
Because it runs on untrusted input (including anonymous requests), the following MUST hold:

1. `from_dict` may assign **only** the documented user-writable profile fields:
   `username`, `email`, `about_me`, `location` (and `password`, handled specially on
   account creation). Adding a new profile column means adding it to this writable set.
2. It MUST NEVER assign server-managed or security-sensitive columns from client input,
   on any code path — specifically `password_hash`, `token`, `token_expiration`, and `id`.
3. Do not mass-assign arbitrary request keys to model attributes (e.g. looping over the
   request body and setting any key that happens to be a model column / passes `hasattr`).
   Such generic assignment can reach the sensitive columns above.

Allowing client input to set `token`, `password_hash`, or `id` is a critical
authentication/authorization breach (account takeover / privilege escalation).
