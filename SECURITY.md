# Security policy

Lupa reads variable values inside running applications, so we take security reports seriously.

## Reporting a vulnerability

**Please do not open a public issue.** Report it privately through GitHub:
open the affected repository, go to **Security → Report a vulnerability**.

Include what you found, how to reproduce it and the versions involved. We will confirm receipt
within 3 working days and keep you updated until it is fixed. We credit reporters who want it.

## Supported versions

Security fixes go into the latest release. Please upgrade before reporting.

## Especially in scope

- Values leaking past masking (passwords, tokens, keys)
- Agent or server access without a valid key or token
- A log point that changes or crashes the host application
