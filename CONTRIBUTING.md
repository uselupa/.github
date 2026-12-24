<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/uselupa/lupa/main/docs/brand/lupa-wordmark-dark.svg">
    <img alt="Lupa" src="https://raw.githubusercontent.com/uselupa/lupa/main/docs/brand/lupa-wordmark-light.svg" height="48">
  </picture>
</p>

<h1 align="center">Contributing to Lupa</h1>
<p align="center"><i>Every fix, test, doc and idea makes Lupa better. Thank you for being here.</i></p>

<p align="center">
  <a href="#-five-minute-setup">Setup</a> ·
  <a href="#-find-something-to-work-on">Find work</a> ·
  <a href="#-the-three-golden-rules">Golden rules</a> ·
  <a href="#-sending-a-pull-request">Pull requests</a> ·
  <a href="#-commit-messages">Commits</a> ·
  <a href="#%EF%B8%8F-legal">Legal</a>
</p>

---

## 🧭 Ways to help

| You have… | Do this |
|---|---|
| **5 minutes** | ⭐ Star the repo, try the demo, tell us where you got stuck |
| **30 minutes** | Fix a typo or unclear sentence in the docs, or answer a question in Discussions |
| **An evening** | Pick a [`good first issue`](https://github.com/uselupa/lupa/labels/good%20first%20issue) |
| **A bigger idea** | Open a [feature request](https://github.com/uselupa/lupa/issues/new/choose) first, so we agree on the shape before you build |

Found a security problem? **Do not open an issue** — see [SECURITY.md](SECURITY.md).

## ⚡ Five-minute setup

You need **JDK 17+**, **Maven** and **Python 3.12+**.

```bash
mkdir lupa-workspace && cd lupa-workspace
git clone https://github.com/uselupa/lupa.git && cd lupa
./scripts/workspace.sh    # clones the other Lupa repositories next to this one
./scripts/build.sh        # builds server, agent and demo into build/
./scripts/test.sh         # unit tests, Java and Python
```

Then run the demo from the README and set your first watch. If that works, you are ready.

<details>
<summary><b>Repository map</b></summary>

| Repository | What lives there |
|---|---|
| [`lupa`](https://github.com/uselupa/lupa) | README, docs and `scripts/`: build, test and end-to-end checks, the same ones CI runs |
| [`lupa-agent-java`](https://github.com/uselupa/lupa-agent-java) | The Java agent: bytecode instrumentation, masking, the `lupa` CLI |
| [`lupa-agent-python`](https://github.com/uselupa/lupa-agent-python) | The Python agent (`lupa_agent`) |
| [`lupa-server`](https://github.com/uselupa/lupa-server) | Server and web screen: users, apps, watches, source view |
| [`lupa-protocol`](https://github.com/uselupa/lupa-protocol) | The wire protocol between agents and server |
| [`lupa-spring-boot-starter`](https://github.com/uselupa/lupa-spring-boot-starter) | Drop-in starter for Spring Boot apps |
| [`lupa-intellij-plugin`](https://github.com/uselupa/lupa-intellij-plugin) | IntelliJ IDEA plugin |
| [`lupa-examples`](https://github.com/uselupa/lupa-examples) | Demo apps and edge cases used by the checks |

</details>

<details>
<summary><b>The full check suite (what CI runs)</b></summary>

```bash
./scripts/test.sh && ./scripts/build.sh
./scripts/check.sh            # end to end: add, hit, remove a watch
./scripts/check-agent.sh      # agent attach and detach
./scripts/check-connect.sh    # connect flow from the web screen
./scripts/check-starter.sh    # Spring Boot starter
./scripts/check-python.sh     # Python agent
./scripts/check-python-web.sh # Django / FastAPI
```

Run the ones that touch your change. CI runs them all on every pull request.

</details>

## 🔍 Find something to work on

- [`good first issue`](https://github.com/uselupa/lupa/labels/good%20first%20issue) — small, well-described, a mentor is around
- [`help wanted`](https://github.com/uselupa/lupa/labels/help%20wanted) — bigger, and we would love a hand
- The [roadmap](https://github.com/orgs/uselupa/projects/2) shows what is free to take (**To do**) and who works on what.
- Comment on the issue before you start, so two people do not build the same thing.

## 🛡 The three golden rules

Lupa runs **inside other people's production programs**. That makes three rules non-negotiable:

> **1. Never hurt the host.** A change must never crash, slow down or change the behaviour of the
> program Lupa is attached to. When something goes wrong inside Lupa, fail safe, log, and step aside.
>
> **2. Never leak a secret.** Values that masking should hide must stay hidden. If you touch
> masking, add a test that proves it.
>
> **3. Always leave it as you found it.** Removing a watch must restore the original code exactly.

Pull requests that risk one of these get extra review — that is care, not distrust.

## 🚀 Sending a pull request

1. Star [the project](https://github.com/uselupa/lupa). Lupa is free and open source, and stars are how other people find it.
2. Write a short comment on the issue, for example "I'm on it", so others see it is taken and it can be assigned to you.
   Then fork and branch from `main`: `git checkout -b fix/short-description`
3. Keep it focused — one fix or feature per pull request.
4. Add or update tests. A bug fix starts with a test that fails without it.
5. Update the docs when behaviour, options or output change.
6. Run the checks that touch your change.
7. Sign off every commit with `git commit -s` — see [Legal](#%EF%B8%8F-legal).
8. Open the pull request, fill in the template, say under "How was it tested?" which commands you ran and what you saw, and write which issue it closes, for example
   `Closes uselupa/lupa#40`. If nobody has the issue yet and you commented on it, it is assigned to you automatically.

A pull request without the star, the test result or a comment on its issue gets the label `needs info`, and it
cannot be merged until they are there.

A maintainer replies within a few days. Small, focused pull requests are merged fastest.

**When we ask you for something,** please answer within a week. You get a reminder after one day and after three days.
After seven days without any answer the pull request is closed and the issue is free for others. A short comment such as
"I need until Friday" is enough to start the days anew, and a closed pull request is opened again when you ask for it.

## ✍️ Commit messages

Short, present tense, says what changes:

```
Mask values of fields named "iban" by default
Fix watch removal on Java records
```

## ⚖️ Legal

Short version: **sign off every commit with `git commit -s`**, contribute only code you have the
right to contribute, and keep dependencies under licenses compatible with Apache 2.0.

### Developer Certificate of Origin (DCO)

Lupa does not use a contributor license agreement (CLA). Instead, every commit must carry a
`Signed-off-by` line. By adding it, you certify the
[Developer Certificate of Origin 1.1](https://developercertificate.org/):

<details>
<summary><b>Read the full DCO 1.1 text</b></summary>

```
Developer Certificate of Origin
Version 1.1

Copyright (C) 2004, 2006 The Linux Foundation and its contributors.

Everyone is permitted to copy and distribute verbatim copies of this
license document, but changing it is not allowed.


Developer's Certificate of Origin 1.1

By making a contribution to this project, I certify that:

(a) The contribution was created in whole or in part by me and I
    have the right to submit it under the open source license
    indicated in the file; or

(b) The contribution is based upon previous work that, to the best
    of my knowledge, is covered under an appropriate open source
    license and I have the right under that license to submit that
    work with modifications, whether created in whole or in part
    by me, under the same open source license (unless I am
    permitted to submit under a different license), as indicated
    in the file; or

(c) The contribution was provided directly to me by some other
    person who certified (a), (b) or (c) and I have not modified
    it.

(d) I understand and agree that this project and the contribution
    are public and that a record of the contribution (including all
    personal information I submit with it, including my sign-off) is
    maintained indefinitely and may be redistributed consistent with
    this project or the open source license(s) involved.
```

</details>

**How to sign off.** Add `-s` when you commit. Git adds the line from your `user.name` and
`user.email` settings:

```bash
git commit -s -m "Fix watch removal on Java records"
# adds:  Signed-off-by: Your Name <you@example.com>
```

Use a name you are known by and an e-mail address you can be reached at — no anonymous
sign-offs. If you prefer not to publish your personal e-mail, your GitHub `noreply` address works.

**Forgot to sign off?** Fix it before the pull request is merged:

```bash
git commit --amend --no-edit -s          # only the last commit
git rebase --signoff main                # every commit on your branch
git push --force-with-lease
```

If you work for a company, make sure you are allowed to contribute under these terms — some
employment contracts give the employer rights in code you write.

### Your contribution is licensed under Apache 2.0 (inbound = outbound)

Lupa is licensed under the [Apache License 2.0](https://github.com/uselupa/lupa/blob/main/LICENSE),
and contributions come in under the same license they go out under. Section 5 of the license says:

> Unless You explicitly state otherwise, any Contribution intentionally submitted for inclusion
> in the Work by You to the Licensor shall be under the terms and conditions of this License,
> without any additional terms or conditions.

You keep the copyright in your contribution. You do not transfer it to anyone; you license it to
everyone under Apache 2.0, including its patent license (section 3). Contributions that come with
different or extra terms cannot be accepted.

### Code you did not write yourself

You may only submit code that you have the right to submit — see DCO points (a) to (c). This
applies however the code was produced. By signing off, you certify that you
have the right to submit all of it under Apache 2.0. If you are unsure where a piece of code
comes from or what license it is under, do not include it — ask in the pull request instead.

When you copy code from another open-source project:

- keep its original copyright and license notice in the file,
- say in the pull request where it comes from and under what license,
- and check that its license is on the allowed list below.

### Third-party code and dependencies

Everything Lupa ships — including dependencies bundled or shaded into the agent JARs and the
Python package — must be under a license compatible with Apache 2.0.

| | Licenses |
|---|---|
| ✅ **Allowed** | Apache-2.0 · MIT · BSD-2-Clause · BSD-3-Clause · ISC |
| ❓ **Ask first** | Anything else, for example MPL-2.0, EPL-2.0, CDDL, PSF-2.0, Unlicense, CC0-1.0, or LGPL as a separately installed dependency — open an issue before you add it |
| ❌ **Not allowed** | GPL (any version) · AGPL · LGPL when bundled, shaded or statically linked · SSPL · BSL / Business Source License · Commons Clause · any Creative Commons license with *NonCommercial* (CC BY-NC) or *NoDerivatives* · code with no license at all |

When you add or upgrade a dependency, name it and its license in the pull request. If it has a
`NOTICE` file and we bundle it, its notice must be added to Lupa's `NOTICE` file.

### Copyright and license headers

New source files start with a short header — two lines, in the file's comment style:

```java
// Copyright The Lupa Authors
// SPDX-License-Identifier: Apache-2.0
```

```python
# Copyright The Lupa Authors
# SPDX-License-Identifier: Apache-2.0
```

"The Lupa Authors" means everyone who has contributed to Lupa; the git history records who wrote
what. Do not remove or change existing copyright or license notices, and keep the original header
on any third-party file.

<p align="center"><b>Thank you for making Lupa better. ❤️</b></p>
