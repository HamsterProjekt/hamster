# Contributing to hamster

Thanks for helping. This repository has the Hamster service, the GTK windows, the SQLite and Markdown storage, and `hamster-mcp`. It is part of
[HamsterProjekt](https://github.com/HamsterProjekt), a fork of
[Project Hamster](https://github.com/projecthamster/hamster), and is not an
official Project Hamster release. The organization-wide guide is
[HamsterProjekt/.github](https://github.com/HamsterProjekt/.github/blob/main/CONTRIBUTING.md);
this file adds what is particular to this repository.

## Reporting problems

Open an issue in this repository's
[Issues](https://github.com/HamsterProjekt/hamster/issues). Say which version
or commit you run, and how you installed it. Problems with the Plasma widget or the Qt windows belong in [hamster-kde](https://github.com/HamsterProjekt/hamster-kde/issues).

Security problems are not reported in issues: see [SECURITY.md](SECURITY.md).

## Sending changes

1. Fork the repository and make a branch: `feat/<topic>` or `fix/<topic>`.
2. Keep the change small. One fix or feature per pull request.
3. Add or update tests, and run them (below).
4. Sign off every commit (`git commit -s`), see [Signing off](#signing-off).
5. Explain in the pull request what changes and why.

`main` only takes pull requests, and only those that pass the checks:
the tests, the DCO check, and the code scanning (SonarQube Cloud, CodeQL,
OpenSSF Scorecard). A pull request should not add new findings.

Commit subjects name the area and say what changes, for example
`Service: tell which storage it uses (GetStorage)`. The body says why, in
plain sentences, wrapped at 72 characters.

## Building and testing

```bash
python3 ./waf configure build
```

```bash
dbus-launch python3 -m unittest
```

```bash
flake8 --count --show-source --statistics
```

The tests run on Ubuntu 22.04 and the latest Ubuntu in CI. The code must keep
working on Python 3.10.

## Rules

- SQLite stays the default storage. The Markdown backend is opt-in.
- The GTK windows stay as they are.
- Do not change Hamster's data model, its D-Bus methods and signals, or the
  `activity@category, description, #tag` input syntax without a stated
  reason and the maintainer's decision.
- Use HamsterProjekt's names, `io.github.HamsterProjekt.*`, never
  upstream's `org.gnome.Hamster`, in new code.
- `src/hamster/storage/markdown.py` defines the Markdown format. When it
  changes, hamster-kde and hamster-android must follow; say so in the pull
  request.
- Add a line to `NEWS.md` under "Unreleased changes" for a change users
  notice.

## Upstream

Keep fixes that are useful to everyone apart from fork-specific work, in
their own commits or pull requests, so they can be offered to
[projecthamster/hamster](https://github.com/projecthamster/hamster).

## Signing off

Every commit must be signed off. By signing off you certify the
[Developer Certificate of Origin](https://developercertificate.org/): that you
wrote the change, or otherwise have the right to submit it under the
repository's licence. `git commit -s` adds the line, with the name and e-mail
of the commit's author:

    Signed-off-by: Your Name <you@example.org>

The "DCO" check of a pull request fails if a commit lacks it. To sign off the
commits already on your branch:

```bash
git rebase --signoff main
```

```bash
git push --force-with-lease
```

## Licence

Contributions are licensed under the GNU GPL, version 3 or later, like the
rest of the project.
