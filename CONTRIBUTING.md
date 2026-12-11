<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/lupa-dev/lupa/main/docs/brand/lupa-wordmark-dark.svg">
    <img alt="Lupa" src="https://raw.githubusercontent.com/lupa-dev/lupa/main/docs/brand/lupa-wordmark-light.svg" height="48">
  </picture>
</p>

<h1 align="center">Contributing to Lupa</h1>
<p align="center"><i>Every fix, test, doc and idea makes Lupa better. Thank you for being here.</i></p>

<p align="center">
  <a href="#-five-minute-setup">Setup</a> ·
  <a href="#-find-something-to-work-on">Find work</a> ·
  <a href="#-the-three-golden-rules">Golden rules</a> ·
  <a href="#-sending-a-pull-request">Pull requests</a> ·
  <a href="#-commit-messages">Commits</a>
</p>

---

## 🧭 Ways to help

| You have… | Do this |
|---|---|
| **5 minutes** | ⭐ Star the repo, try the demo, tell us where you got stuck |
| **30 minutes** | Fix a typo or unclear sentence in the docs, or answer a question in Discussions |
| **An evening** | Pick a [`good first issue`](https://github.com/lupa-dev/lupa/labels/good%20first%20issue) |
| **A bigger idea** | Open a [feature request](https://github.com/lupa-dev/lupa/issues/new/choose) first, so we agree on the shape before you build |

Found a security problem? **Do not open an issue** — see [SECURITY.md](SECURITY.md).

## ⚡ Five-minute setup

You need **JDK 17+**, **Maven** and **Python 3.12+**.

```bash
git clone https://github.com/lupa-dev/lupa.git && cd lupa
./scripts/build.sh        # builds server, agent and demo into build/
./scripts/test.sh         # unit tests, Java and Python
```

Then run the demo from the README and set your first watch. If that works, you are ready.

<details>
<summary><b>Repository map</b></summary>

| Folder | What lives there |
|---|---|
| `agent-java/` | The Java agent: bytecode instrumentation, masking, the `lupa` CLI |
| `python-agent/` | The Python agent (`lupa_agent`) |
| `server/` | Server and web screen: users, apps, watches, source view |
| `protocol/`, `protocol-java/` | The wire protocol between agents and server |
| `spring-boot-starter/` | Drop-in starter for Spring Boot apps |
| `intellij-plugin/` | IntelliJ IDEA plugin |
| `examples/` | Demo apps and edge cases used by the checks |
| `scripts/` | Build, test and end-to-end checks — the same ones CI runs |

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

- [`good first issue`](https://github.com/lupa-dev/lupa/labels/good%20first%20issue) — small, well-described, a mentor is around
- [`help wanted`](https://github.com/lupa-dev/lupa/labels/help%20wanted) — bigger, and we would love a hand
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

1. Fork, then branch from `main`: `git checkout -b fix/short-description`
2. Keep it focused — one fix or feature per pull request.
3. Add or update tests. A bug fix starts with a test that fails without it.
4. Update the docs when behaviour, options or output change.
5. Run the checks that touch your change.
6. Open the pull request and fill in the template.

A maintainer replies within a few days. Small, focused pull requests are merged fastest.

## ✍️ Commit messages

Short, present tense, says what changes:

```
Mask values of fields named "iban" by default
Fix watch removal on Java records
```

## 📜 License

By contributing, you agree that your contribution is licensed under the
[Apache License 2.0](https://github.com/lupa-dev/lupa/blob/main/LICENSE).

<p align="center"><b>Thank you for making Lupa better. ❤️</b></p>
