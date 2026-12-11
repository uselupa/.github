<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/lupa-dev/lupa/main/docs/brand/lupa-wordmark-dark.svg">
    <img alt="Lupa" src="https://raw.githubusercontent.com/lupa-dev/lupa/main/docs/brand/lupa-wordmark-light.svg" height="48">
  </picture>
</p>

<h1 align="center">Governance</h1>
<p align="center"><i>How Lupa is run, who decides, and how you can help steer it.</i></p>

---

## 🧭 Principles

- **Open by default.** Plans, design discussions and decisions happen in public issues,
  pull requests and Discussions. Only security reports, conduct reports and private
  personal matters are handled in private.
- **Users first.** Lupa runs inside other people's production programs. The
  [three golden rules](CONTRIBUTING.md#-the-three-golden-rules) come before features.
- **Merit, not affiliation.** Influence comes from sustained, good work for the project —
  not from employer, money or status.

## 👥 Roles

| Role | Who | What they do |
|---|---|---|
| **Contributor** | Anyone who opens an issue, answers a question, reviews or sends a pull request | Everything in the [contributing guide](CONTRIBUTING.md) |
| **Maintainer** | People with maintainer (write) access to the repositories of the `lupa-dev` GitHub organisation | Review and merge pull requests, triage issues, handle security and conduct reports, cut releases |
| **Lead maintainer** | One of the maintainers | Has the final say when the maintainers cannot agree, and manages the project's name, logo and accounts |

Lupa currently has a single lead maintainer. As the project grows, this document will be
updated to share these responsibilities more widely.

## 🗳 How decisions are made

**Lazy consensus.** Most decisions are made in the open on the relevant issue or pull request.
A proposal is accepted when a maintainer approves it and nobody raises a reasoned objection
within a reasonable time — usually 3 working days for ordinary changes, and at least 7 days for
large ones.

**Large changes** — new features with a public interface, wire-protocol changes, breaking
changes, new dependencies with a licence on the "ask first" list, or changes to this document —
start as an issue or Discussion with a short proposal, so people can comment before work begins.

**When there is no agreement,** the maintainers discuss it and try to find common ground. If
that fails, the lead maintainer makes the final decision and writes down the reasons on the issue.

## 🌱 Becoming a maintainer

There is no fixed formula, but we look for people who, over several months:

- have contributed good code, reviews, docs or support,
- understand and respect the golden rules,
- are helpful and kind to other contributors, in line with the
  [code of conduct](CODE_OF_CONDUCT.md).

Any maintainer can nominate a contributor, and contributors may ask to be considered. The
maintainers decide by lazy consensus; the lead maintainer confirms. New maintainers start with
review rights and receive merge and release rights over time.

Maintainers who have been inactive for six months, or who ask to step down, become
**emeritus maintainers**: they are thanked publicly and their access is removed.
They can return through the normal process. A maintainer may also be removed for a serious or
repeated breach of the code of conduct.

## 🚢 Releases

- Releases follow [Semantic Versioning](https://semver.org): breaking changes only in a new
  major version, and they are called out in the release notes.
- Any maintainer with release rights may cut a release once all CI checks pass on `main`.
- Each release has a git tag, a GitHub release with notes, and the published artifacts
  (agent JARs, Python package, server).
- Security fixes may be released outside the normal rhythm, as described in the
  [security policy](SECURITY.md).

## ⚖️ Conflicts of interest

Maintainers act in the interest of the project and its users, even when their employer,
customers or own products have a different interest.

- A maintainer with a personal or commercial interest in a decision — for example a feature that
  mainly benefits their employer or a product they sell — **says so** on the issue or pull
  request before taking part in the decision.
- Where the interest is significant, that maintainer **does not approve or merge** the change
  alone; another maintainer must approve it.
- Maintainers do not use private security or conduct reports for any purpose other than handling
  them.

## 🔑 Project assets

The project's GitHub organisation, package-registry accounts, domain names, and the name and
logos (see the [trademark policy](TRADEMARKS.md)) are held by the lead maintainer on behalf of
the project, and are used only for the project. At least two people should have recovery access
to critical accounts once the project has more than one maintainer.

## 📝 Changing this document

Changes to this governance document are made by pull request, are open for comment for at least
7 days, and need approval from the lead maintainer.
