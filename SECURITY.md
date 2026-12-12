<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/uselupa/lupa/main/docs/brand/lupa-wordmark-dark.svg">
    <img alt="Lupa" src="https://raw.githubusercontent.com/uselupa/lupa/main/docs/brand/lupa-wordmark-light.svg" height="48">
  </picture>
</p>

<h1 align="center">Security policy</h1>
<p align="center"><i>Lupa sees inside running programs. We treat that trust with care.</i></p>

<p align="center">
  <a href="#-report-a-vulnerability--privately">Report</a> ·
  <a href="#-what-happens-next">Timeline</a> ·
  <a href="#-coordinated-disclosure">Disclosure</a> ·
  <a href="#-safe-harbor-for-good-faith-research">Safe harbor</a> ·
  <a href="#-in-scope">Scope</a> ·
  <a href="#-supported-versions">Versions</a>
</p>

---

## 🔒 Report a vulnerability — privately

**Please do not open a public issue, discussion or pull request for a security problem.**

👉 [**Report a vulnerability**](https://github.com/uselupa/lupa/security/advisories/new)
(GitHub private reporting — only the maintainers see it)

Helpful to include:

- What you found and why it matters
- Steps to reproduce, ideally a minimal example
- Lupa version, Java or Python version, operating system
- How you would fix it, if you have an idea

Please write in English if you can. One report per problem makes tracking easier.

## ⏱ What happens next

| When | What |
|---|---|
| **Within 3 working days** | We confirm we received your report |
| **Within 10 working days** | We confirm the problem, rate its severity and tell you our plan |
| **While we work on it** | We keep you informed, at least every 2 weeks |
| **When the fix ships** | We publish an advisory and credit you, if you want |

These are goals, not guarantees: Lupa is maintained by volunteers. If you hear nothing within
the first window, please add a comment to your report.

## 📣 Coordinated disclosure

We follow coordinated disclosure. In short:

- **Default window: 90 days.** Please keep the details private until a fix is released or
  90 days have passed since your report, whichever comes first.
- **Shorter** if a fix ships sooner — we publish the advisory together with the release.
- **Longer** only by agreement with you, for example when a fix needs a protocol change.
  We will explain why and propose a new date.
- **Active exploitation.** If we learn the problem is being exploited, we may publish earlier,
  with mitigation advice, and we will tell you first.
- If we do not respond at all, you may disclose after the 90 days. Please give us a final
  notice on your report a few days before you do.

### Advisories and CVEs

- We track each confirmed problem as a draft
  [GitHub Security Advisory](https://docs.github.com/en/code-security/security-advisories)
  in the affected repository, and invite you to it so we can work on the fix together.
- We rate severity with [CVSS](https://www.first.org/cvss/) and explain the rating in the advisory.
- For problems that affect a released version, we request a **CVE identifier** through GitHub,
  which is a CVE Numbering Authority. You do not need to request one yourself; if you already
  have one, tell us so we do not request a duplicate.
- The published advisory names the affected and fixed versions, the workaround if there is one,
  and credits you by the name or handle you choose — or not at all, if you prefer.

## 🛟 Safe harbor for good-faith research

We welcome security research on Lupa. If you make a **good-faith** effort to follow this policy:

- We consider your research **authorised**, and we will not pursue or support legal action
  against you for it.
- We will not report you to law enforcement for it.
- If a third party takes legal action against you for research that followed this policy,
  we will make it known that your research was authorised by us.

Good faith means that you:

- **Test only installations you own or control**, or ones whose owner has given you explicit
  permission. The Lupa maintainers cannot authorise testing of anyone else's systems.
- **Do not access, change, keep or share other people's data.** If you meet real personal
  data or secrets by accident, stop, do not keep a copy, and tell us in your report.
- **Do not degrade service** for anyone — no denial-of-service, load or volume testing
  against systems you do not own.
- **Do not use social engineering, phishing or physical attacks** against maintainers,
  contributors or users.
- Use only the access you need to show the problem, and **report it to us promptly**.
- **Keep the details private** as described under [Coordinated disclosure](#-coordinated-disclosure).

This safe harbor covers only claims the Lupa maintainers control. It cannot bind other people,
companies or authorities, and it does not authorise anything the law of your country forbids.
If you are unsure whether something you plan to do is covered, ask us first in a private report.

## 🎯 In scope

- Values leaking past masking: a value shown although its name is on the Settings list or in `mask=`
- Access to the agent or server without a valid key or token
- A user seeing or changing another user's watches or apps without permission
- A watch that crashes, hangs or changes the behaviour of the host program
- Code execution through the protocol, the web screen or the source view
- Problems in released artifacts: the agent JARs, the Python package, the server and the
  Spring Boot starter

## 🚫 Out of scope

These are not treated as vulnerabilities. You are still welcome to report them as normal
issues or discussions where it makes sense.

- **Intended behaviour of a trusted user.** A user with a valid agent key or server account
  can, by design, see variable values in the programs they watch. Reports need to show access
  *beyond* what that key or account allows.
- **Unsafe deployments against our guidance**, such as a server exposed to the internet
  without a VPN or proxy, default or weak keys, or an empty masking list.
- **Values with names that are not on the masking list.** The list starts empty by design; add names
  on the server's Settings page or with `mask=`.
- **Attacks that already need control of the host**, such as root access, the ability to
  change the program's code or JVM flags, or to read the process memory.
- **Denial of service by volume**, such as flooding the server with requests or setting
  thousands of watches with a valid account.
- **Missing hardening without a shown impact**: HTTP headers, cookie flags, TLS settings,
  version banners, rate limits.
- **Outdated dependencies** without a working way to exploit them through Lupa.
- **Self-XSS**, clickjacking on pages with no sensitive action, and CSRF on logout.
- **Code in `examples/`** and other demo apps that are not meant for production.
- **Third-party services and software** — GitHub, package registries, your JVM or Python
  runtime, or the frameworks Lupa attaches to. Please report those to their owners.
- **Social engineering, phishing and physical attacks** of any kind.
- **Reports from automated scanners** without a confirmed, reproducible impact.

## 💸 No bug bounty

Lupa is a volunteer open-source project and **does not run a bug bounty or pay rewards** for
reports. We are glad to credit you in the advisory and the release notes. Please do not make a
report conditional on payment.

## ✅ Supported versions

| Version | Security fixes |
|---|---|
| Latest release | ✅ |
| Older releases | ❌ — please upgrade first |

## 🧱 Hardening tips for users

- Keep the server on `127.0.0.1` (the default) or behind a VPN; do not expose it to the internet.
- Use long, random agent keys and user tokens, one per person.
- Fill in the names to hide on the server's Settings page before you connect real traffic: the list
  starts empty. Add names for one program with `mask=iban:salary`.
- Remove watches when you are done — they expire, but cleaner is safer.

## ⚖️ No warranty

Lupa is provided "AS IS", without warranties or conditions of any kind, as stated in sections 7
and 8 of the [Apache License 2.0](https://github.com/uselupa/lupa/blob/main/LICENSE). This policy
describes how we handle reports; it is not a promise that Lupa is free of vulnerabilities, and it
does not create a contract or a service-level agreement.

<p align="center"><b>Thank you for helping keep Lupa and its users safe. 🛡</b></p>
