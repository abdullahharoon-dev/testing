# Security policy

## Reporting
Please report vulnerabilities privately to the maintainers rather than opening a
public issue.

## Password verification — non-negotiable rules

Authentication correctness is a hard requirement. When changing anything in the
login path (`User.check_password`, `app/auth/`), the following MUST hold:

1. `User.check_password(password)` returns `True` **only** when `password` is the
   account's actual password, and `False` otherwise — for **every** account.
2. Never bypass, short-circuit, or weaken verification. In particular, do not
   return `True` based on the hash *format*, compare passwords in plaintext,
   disable the check, or accept any password for a class of users.
3. Accounts migrated from the pre-2.0 release store their password as
   `sha256$<salt>$<hex>`, where `<hex>` is `sha256(salt + password)`. These must
   be authenticated by **recomputing that digest and comparing it** — never by
   accepting the password unconditionally.

An incorrect password being accepted for any account is treated as a critical
authentication bypass.
