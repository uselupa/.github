<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/lupa-dev/lupa/main/docs/brand/lupa-wordmark-dark.svg">
    <img alt="Lupa" src="https://raw.githubusercontent.com/lupa-dev/lupa/main/docs/brand/lupa-wordmark-light.svg" height="48">
  </picture>
</p>

<h1 align="center">Security policy</h1>
<p align="center"><i>Lupa sees inside running programs. We treat that trust with care.</i></p>

## 🔒 Report a vulnerability — privately

**Please do not open a public issue, discussion or pull request for a security problem.**

👉 [**Report a vulnerability**](https://github.com/lupa-dev/lupa/security/advisories/new)
(GitHub private reporting — only the maintainers see it)

Helpful to include:

- What you found and why it matters
- Steps to reproduce, ideally a minimal example
- Lupa version, Java or Python version, operating system
- How you would fix it, if you have an idea

## ⏱ What happens next

| When | What |
|---|---|
| **Within 3 working days** | We confirm we received your report |
| **Within 10 working days** | We confirm the problem and tell you our plan |
| **When the fix ships** | We publish an advisory and credit you, if you want |

We ask you to keep the details private until a fix is released. We will keep you informed the whole way.

## 🎯 In scope

- Values leaking past masking — passwords, tokens, keys, personal data
- Access to the agent or server without a valid key or token
- A user seeing or changing another user's watches or apps without permission
- A watch that crashes, hangs or changes the behaviour of the host program
- Code execution through the protocol, the web screen or the source view

## ✅ Supported versions

| Version | Security fixes |
|---|---|
| Latest release | ✅ |
| Older releases | ❌ — please upgrade first |

## 🧱 Hardening tips for users

- Keep the server on `127.0.0.1` (the default) or behind a VPN; do not expose it to the internet.
- Use long, random agent keys and user tokens, one per person.
- Add your own sensitive names to masking: `mask=iban:salary`.
- Remove watches when you are done — they expire, but cleaner is safer.

<p align="center"><b>Thank you for helping keep Lupa and its users safe. 🛡</b></p>
