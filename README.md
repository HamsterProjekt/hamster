# Hamster - Time Tracker, with a Markdown backend for KDE

[![Testing](https://github.com/HamsterProjekt/hamster/actions/workflows/testing.yml/badge.svg?branch=main)](https://github.com/HamsterProjekt/hamster/actions/workflows/testing.yml?query=branch%3Amain)
[![Flatpak](https://github.com/HamsterProjekt/hamster/actions/workflows/flatpak.yml/badge.svg?branch=main)](https://github.com/HamsterProjekt/hamster/actions/workflows/flatpak.yml?query=branch%3Amain)
[![Quality gate status](https://sonarcloud.io/api/project_badges/measure?project=HamsterProjekt_hamster&metric=alert_status)](https://sonarcloud.io/summary/new_code?id=HamsterProjekt_hamster)
[![AI Code Assurance](https://sonarcloud.io/api/project_badges/ai_code_assurance?project=HamsterProjekt_hamster)](https://sonarcloud.io/summary/new_code?id=HamsterProjekt_hamster)
[![Coverage](https://sonarcloud.io/api/project_badges/measure?project=HamsterProjekt_hamster&metric=coverage)](https://sonarcloud.io/summary/new_code?id=HamsterProjekt_hamster)
[![Security Rating](https://sonarcloud.io/api/project_badges/measure?project=HamsterProjekt_hamster&metric=security_rating)](https://sonarcloud.io/summary/new_code?id=HamsterProjekt_hamster)
[![Reliability Rating](https://sonarcloud.io/api/project_badges/measure?project=HamsterProjekt_hamster&metric=reliability_rating)](https://sonarcloud.io/summary/new_code?id=HamsterProjekt_hamster)
[![Maintainability Rating](https://sonarcloud.io/api/project_badges/measure?project=HamsterProjekt_hamster&metric=sqale_rating)](https://sonarcloud.io/summary/new_code?id=HamsterProjekt_hamster)
[![CodeQL](https://github.com/HamsterProjekt/hamster/actions/workflows/github-code-scanning/codeql/badge.svg)](https://github.com/HamsterProjekt/hamster/actions/workflows/github-code-scanning/codeql)
[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/HamsterProjekt/hamster/badge)](https://scorecard.dev/viewer/?uri=github.com/HamsterProjekt/hamster)

This is the [HamsterProjekt](https://github.com/HamsterProjekt) fork of
[Project Hamster](https://github.com/projecthamster/hamster), the time
tracker for individuals. It is the backend of a port of Hamster to KDE
Plasma, and is not an official Project Hamster release.

What the fork adds:

- **A Markdown storage backend.** Facts, activities, categories and tags are
  kept in plain Markdown files instead of the SQLite database. They can be
  read and edited by hand, and synchronised between computers.
- **A service that runs without GTK**, so it can serve other interfaces than
  Hamster's GTK windows.

The KDE side is in the separate
[hamster-kde](https://github.com/HamsterProjekt/hamster-kde) repository: a Plasma 6 panel
widget, and the overview, edit and settings windows written with Qt Quick and
Kirigami. They talk to the Hamster service of this repository over D-Bus, as
Hamster's own windows do.

Everything of Hamster is still here and works as before: the SQLite storage
stays the default, and the GTK windows are untouched.

The fork has its own names, so it no longer claims upstream Hamster's:
the D-Bus services, the settings schema, the application and the icon are
`io.github.HamsterProjekt.Hamster` (and `.GUI`, `.WindowServer`) instead of
upstream's `org.gnome.Hamster`. Clients written for upstream, such as the
GNOME shell extension, do not see the fork's service.

To install the fork, see [INSTALL.md](INSTALL.md). The packages named
further down are those of upstream Hamster, without the Markdown backend.

## Screenshots

Hamster's GTK windows, with sample data: the overview, and the window for
adding an activity.

![The overview: today's activities with their times, tags and descriptions, and the total per category](docs/screenshots/overview.png)

![Adding an activity: a timeline of the day, the command line, and fields for the start, end, category, activity and tags](docs/screenshots/add.png)

The Plasma widget and the Qt Quick windows are shown in
[hamster-kde](https://github.com/HamsterProjekt/hamster-kde#screenshots).

## Security

Please report vulnerabilities privately, as [SECURITY.md](SECURITY.md) says,
not in public issues.

These checks run on every pull request and on `main`; the badges at the
top show their current state.

| Check | What it looks at | Results |
|---|---|---|
| [SonarQube Cloud](https://sonarcloud.io/summary/overall?id=HamsterProjekt_hamster) | bugs, vulnerabilities, security hotspots, coverage, duplication | public |
| CodeQL, GitHub code scanning (extended queries) | Python, GitHub Actions workflows | [code scanning](https://github.com/HamsterProjekt/hamster/security/code-scanning) (maintainers) |
| [OpenSSF Scorecard](https://scorecard.dev/viewer/?uri=github.com/HamsterProjekt/hamster) | how the repository is run: branch protection, pinned actions, token permissions, reviews | public; findings also in code scanning |
| Dependabot | known vulnerabilities in dependencies, and update pull requests for them | [Dependabot alerts](https://github.com/HamsterProjekt/hamster/security/dependabot) (maintainers) |
| Secret scanning, with push protection | credentials committed by mistake; pushes that contain one are refused | maintainers |
| DCO | a `Signed-off-by:` line on every commit | each pull request |

Every action in the workflows is pinned to a commit, and the workflows get a
read-only token unless a job needs more.

### Scan results, 7 December 2026

SonarQube Cloud, whole code base:

| Quality gate | Lines | Bugs | Vulnerabilities | Hotspots | Code smells | Coverage | Duplication |
|---|---|---|---|---|---|---|---|
| Passed | 19,862 | 1 | 2 | 0 | 0 | 27.6 % | 0.2 % |

Open findings of all scanners. Dependabot and secret scanning have none.

| Scanner | Severity | Where | What |
|---|---|---|---|
| SonarQube Cloud | major | `.github/workflows/testing.yml` | `pip install flake8`: version not pinned, may run a setup script. Fixed: pinned, wheels only |
| SonarQube Cloud | major (bug) | `data/report_template.html` | a table without `<th>` headers |
| CodeQL | medium | `.github/workflows/testing.yml` (3) | no `permissions:` for the token. Fixed: read-only |
| CodeQL | high | `waf`, `waflib/` (8) | file permissions, regular expressions, tar extraction in the bundled waf build tool; reported to waf, not changed here |

These are a snapshot; the badges and the linked pages are current.

## Choosing the storage: SQLite or Markdown

The service has two storage backends. Which one it uses is decided by the
`HAMSTER_STORAGE` environment variable when the service starts:

| `HAMSTER_STORAGE` | Storage | Where the data is |
|---|---|---|
| not set, or anything but `markdown` | SQLite (the default, as upstream) | `~/.local/share/hamster/hamster.db` |
| `markdown` | Markdown files | `~/.local/share/hamster/markdown/` |

```bash
python3 src/hamster-service.py                            # SQLite
```

```bash
HAMSTER_STORAGE=markdown python3 src/hamster-service.py   # Markdown
```

On startup the service prints which one it uses, for instance
`storage: SQLite database '/home/you/.local/share/hamster/hamster.db'`.

Normally you do not start the service yourself: D-Bus starts it on demand
from the `Exec` line of a service file. The installer of
[hamster-kde](https://github.com/HamsterProjekt/hamster-kde) and the
per-user steps in [INSTALL.md](INSTALL.md) write that file with
`HAMSTER_STORAGE=markdown`. See
[Switching between SQLite and Markdown](INSTALL.md#switching-between-sqlite-and-markdown)
to change it.

The two backends do not share data, and there is no migration in either
direction: switching starts you on an empty (or the other) set of facts.
Nothing is deleted, so switching back brings the old data back.

## The Markdown backend

The files are in `~/.local/share/hamster/markdown`:

    2026-11.md      facts, one file per month
    activities.md   categories, activities and tags

A month file has one section per hamster day and one list item per fact,
written as on the hamster command line:

    # 2026-11

    ## 2026-11-11

    - 09:00 - 10:30 coding@work,, login bug, #backend #billable
    - 10:30 - 11:00 email@work
    - 11:00 meeting@work

Lines that are not facts are kept where they are. The format, and how the
backend differs from the SQLite one, is described at the top of
[`src/hamster/storage/markdown.py`](src/hamster/storage/markdown.py).

### Another folder, several computers

The folder is the `markdown-directory` key of the `io.github.HamsterProjekt.Hamster`
settings (the tracking settings of `hamster-kde` have a button for it); the
`HAMSTER_MARKDOWN_DIR` environment variable overrides it. It can be a folder
synchronised by OneDrive, Dropbox, Nextcloud or the like.

The running service follows the files: when another program changes them,
for instance a sync client bringing in what was tracked on another computer,
the clients are told and show the new state. Files are written atomically
and read again before each change.

There is no locking. Change things on one computer at a time: if two of them
write the same month before the sync client has caught up, entries of one
can be lost, or end up in a conflict copy that Hamster does not read.

### Limitations

- There is no migration from an existing SQLite database.
- Fact ids are not kept across restarts of the service.
- Hamster's GTK preferences window has no control for the folder.

### Tests

```bash
python3 -m unittest tests.test_markdown_storage
```

## AI assistants: the MCP server

`hamster-mcp` is a [Model Context Protocol](https://modelcontextprotocol.io)
server, so that an AI assistant (Claude Code, Claude Desktop, or any MCP
client) can read and change your time tracking. It speaks MCP on stdio and
talks to the running service over D-Bus, like the command line does: it
works with either storage, and the open windows show the changes at once.
It needs nothing beyond Hamster's own dependencies.

| | Tools |
|---|---|
| Facts | `list_facts`, `get_fact`, `add_fact`, `update_fact`, `delete_fact`, `stop_tracking` |
| Activities | `list_activities`, `add_activity`, `update_activity`, `delete_activity` |
| Categories | `list_categories`, `add_category`, `update_category`, `delete_category` |

Times are local, as `YYYY-MM-DD HH:MM`; `HH:MM` alone is today and `-15`
is a quarter of an hour ago. A fact without an end is the one being
tracked. `update_fact` gives the fact a new id, which it returns.
Deleting an activity keeps its facts; deleting a category moves its
activities to no category.

Register it with your client, for instance with Claude Code:

```bash
claude mcp add hamster -- hamster-mcp
```

or in the `mcpServers` of a JSON configuration (Claude Desktop and others):

```json
{"mcpServers": {"hamster": {"command": "hamster-mcp"}}}
```

From the sources, use `python3 /path/to/hamster/src/hamster-mcp.py` as the
command, and with the Flatpak
`flatpak run --command=hamster-mcp io.github.HamsterProjekt.Hamster`.
`--log DEBUG` logs to stderr. With the Markdown storage, fact ids change
when the service restarts, so list the facts again rather than reusing old
ids.

```bash
python3 -m unittest tests.test_mcp_server
```

---

The rest of this README is that of Project Hamster.

# Hamster - The Gnome Time Tracker

Hamster is time tracking for individuals. It helps you to keep track of how
much time you have spent during the day on activities you choose to track.

This is the main repo. It is standalone (single module).  
All other repositories -`hamster-lib/dbus/cli/gtk`- are part of the separate rewrite effort.  
More context is given in the history section below.

Some additional information is available in Project Hamster's
[wiki](https://github.com/projecthamster/hamster/wiki).

## Bugs and questions

Report bugs in the fork, and in the KDE port's backend, in this repository's
[Issues](https://github.com/HamsterProjekt/hamster/issues). Ask questions and
share ideas in its [Discussions](https://github.com/HamsterProjekt/hamster/discussions).
Problems with the Plasma widget or the Qt windows belong in
[hamster-kde](https://github.com/HamsterProjekt/hamster-kde/issues).

Upstream's issue tracker is for upstream Project Hamster; please don't report
problems with this fork there.

## Installation

### Backup database

This legacy hamster should be stable, and keep database compatibility with previous versions.  
It should be possible to try a new version and smoothly roll back to the previous version if preferred.  
Nevertheless, things can always go wrong. It is strongly advised to backup the database before any version change !

##### Locate the latest db

```bash
ls --reverse -clt ~/.local/share/hamster*/*.db
```
Backup the last file in the list. 


### Kill hamster daemons

When trying a different version, make sure to kill the running daemons:

```bash
# either step-by-step, totally safe
pkill -f hamster-service
pkill -f hamster-windows-service
# check (should be empty)
pgrep -af hamster

# or be bold and kill them all at once:
pkill -ef hamster
```

### Install from packages

##### Debian and Ubuntu

Package status Debian: https://tracker.debian.org/pkg/hamster-time-tracker
Package status Ubuntu: https://launchpad.net/ubuntu/+source/hamster-time-tracker

Installation:
```sudo apt install hamster-time-tracker```
(or graphical package installer).

##### OpenSUSE
https://software.opensuse.org/package/hamster-time-tracker

##### Fedora and EPEL

Package status: https://src.fedoraproject.org/rpms/hamster-time-tracker

As of November 2023, hamster has only been packaged up to fc30 (with hamster version 2.0).

Installation (on releases with existing package):
```sudo dnf install hamster-time-tracker```
(or graphical package installer).

For more recent releases, refer to compilation from sources above.

##### Arch Linux

Project status: https://archlinux.org/packages/extra/any/hamster-time-tracker/

Installation:
```sudo pacman -S hamster-time-tracker```

##### Snap

Easy installation on any distribution supporting snap:  
https://snapcraft.io/hamster-snap

##### Flatpak

[Flatpak](https://flatpak.org/) enables you to install Hamster in a versioned
environment and then run it inside a sandbox. It is a method independent from
your distribution-specific packaging system, ensuring that the application can
always be reproducibly built, even without hunting down all of the dependencies
yourself. Debugging is made easier as every user has the exact same environment
at runtime. Permissions are limited to what the application really needs to
function properly.

You can install the Hamster Flatpak from [Flathub](https://flathub.org/apps/details/org.gnome.Hamster) via:

```bash
flatpak install flathub org.gnome.Hamster
```

If you would like to install Hamster only for your user, simply pass the
`--user` option to the above command.

To invoke Hamster from the command line, use:

```bash
flatpak run org.gnome.Hamster [args...]
```

### Install from sources

#### Dependencies
Hamster needs python 3.6 or newer (not included in below install
commands). Older versions are not supported.

##### Debian-based

###### Ubuntu (tested in 19.04 and 18.04)

```bash
sudo apt install gettext intltool python3-gi python3-cairo python3-gi-cairo python3-distutils python3-dbus libglib2.0-dev libglib2.0-bin gir1.2-gtk-3.0 gtk-update-icon-cache
# and for documentation
sudo apt install itstool yelp
```

##### openSUSE

Leap-15.0 and Leap-15.1:
```bash
sudo zypper install intltool python3-cairo python3-gobject-Gdk
sudo zypper install itstool yelp
```

##### Fedora

```bash
sudo dnf install gettext intltool python3-pyxdg python3-cairo python3-gobject
sudo dnf install python3-dbus itstool yelp
```

##### Help reader
If the hamster help pages are not accessible ("unable to open `help:hamster-time-tracker`"),
then a [Mallard](https://en.wikipedia.org/wiki/Mallard_(documentation))-capable help reader is required,
such as [yelp](https://wiki.gnome.org/Apps/Yelp/).

#### Download source

##### Git clone

If familiar with github, just clone the repo and `cd` into it.

##### Download

Otherwise, to get the `main` development branch (intended to be quite stable):
```bash
wget https://github.com/HamsterProjekt/hamster/archive/main.zip
unzip main.zip
cd hamster-main
```
or a specific [release](https://github.com/projecthamster/hamster/releases):
```bash
# replace 2.2.2 by the release version
wget https://github.com/projecthamster/hamster/archive/v2.2.2.zip
unzip v2.2.2.zip
cd hamster-2.2.2
```

#### Build and install

```bash
./waf configure build
# thanks to the parentheses the umask of your shell will not be changed
( umask 0022 && sudo ./waf install; )
```
The `umask 0022` is safe for all, but important for users with more restrictive umask,
as discussed [here](https://github.com/projecthamster/hamster/pull/421#issuecomment-520167143).

Now restart your panels/docks and you should be able to add Hamster!

##### Flatpak

Alternatively, you can build a sandboxed [flatpak](https://www.flatpak.org/)
yourself. It needs `flatpak-builder`; the GNOME SDK is downloaded from
Flathub on the first build. Execute:

```bash
flatpak/build.sh
```

This builds in ``~/.cache/hamster-flatpak`` and installs the flatpak for your
user. `flatpak/build.sh --bundle` also writes `hamster.flatpak`, a single
file to install on another computer; `flatpak/build.sh --help` lists the
options.

Every merge to `main` also builds the flatpak on GitHub and publishes it as a
release. The latest one installs with:

```bash
wget https://github.com/HamsterProjekt/hamster/releases/latest/download/hamster.flatpak
flatpak install --user hamster.flatpak
```

The same bundle is also published under the repository's
[Packages](https://github.com/HamsterProjekt/hamster/pkgs/container/hamster-flatpak),
as `ghcr.io/hamsterprojekt/hamster-flatpak`, tagged `latest` and with each
release's version. Fetch it with [oras](https://oras.land/):

```bash
oras pull ghcr.io/hamsterprojekt/hamster-flatpak:latest
flatpak install --user hamster.flatpak
```

The flatpak built from this repository is `io.github.HamsterProjekt.Hamster`.
The commands below that name `org.gnome.Hamster` are for upstream's
Flathub package; use the fork's id instead for the one you built.

#### Uninstall

To undo the last install, just
```bash
sudo ./waf uninstall
```
Afterwards `find /usr -iname hamster` should only list unrelated files (if any).
Otherwise, please see the [upstream wiki section](https://github.com/projecthamster/hamster/wiki/Tips-and-Tricks#uninstall)

##### Flatpak

To remove the installed flatpak, just run:

```bash
flatpak uninstall org.gnome.Hamster
```

#### Troubleshooting

See the [upstream wiki section](https://github.com/projecthamster/hamster/wiki/Tips-and-Tricks#troubleshooting).
If that does not help, open an [issue](https://github.com/HamsterProjekt/hamster/issues)
or ask in [Discussions](https://github.com/HamsterProjekt/hamster/discussions).

#### Development

During development (As explained above, backup `hamster.db` first !),
if only python files are changed 
(*deeper changes such as the migration to gsettings require a new install*)
the changes can be quickly tested by
```
# either
pgrep -af hamster
# and kill them one by one
# or be bold and kill all processes with "hamster" in their command line
pkill -ef hamster
python3 src/hamster-service.py &
python3 src/hamster-cli.py
```
Advantage: running uninstalled is detected, and windows are *not* called via
D-Bus, so that all the traces are visible.

Note: You'll need recent version of hamster installed on your system (or 
[this workaround](https://github.com/projecthamster/hamster/issues/552#issuecomment-585166000)).

#### Running tests

Hamster has a limited test suite, that can be run using Python's builtin
unittest module. From the top-level directory, just run:

    python3 -m unittest

This will let unittest automatically find all testcases in all files
called `test_*.py`, and runs them.

To run a subset of tests, specify the import path towards it. For
example, to run just a single test file, class or method respectively
run:

    python3 -m unittest tests.test_stuff
    python3 -m unittest tests.test_stuff.TestFactParsing
    python3 -m unittest tests.test_stuff.TestFactParsing.test_plain_name

##### Flatpak

To run the tests inside the flatpak, use:

```bash
flatpak/build.sh --test
```

#### Migrating

##### Migrating data to flatpak

If you would like to retain your data from a non-flatpak installation,
you can do so by running:

```bash
gio copy -b \
    ~/.local/share/hamster/hamster.db \
    ~/.var/app/org.gnome.Hamster/data/hamster/
```

After checking everything works, you can remove the original database.

##### Migrating from hamster-applet

Previously Hamster was installed everywhere under `hamster-applet`. As
the applet is long gone, the paths and file names have changed to
`hamster`. To clean up previous installs follow these steps:

```bash
git checkout d140d45f105d4ca07d4e33bcec1fae30143959fe
./waf configure build --prefix=/usr
sudo ./waf uninstall
```

## Contributing

1. [Fork](https://github.com/HamsterProjekt/hamster/fork) this project
2. Create a topic branch - `git checkout -b my_branch`
3. Commit with a sign-off - `git commit -s`; every commit needs one (the
   [Developer Certificate of Origin](https://developercertificate.org/))
4. Push to your branch - `git push origin my_branch`
5. Submit a [Pull Request](https://github.com/HamsterProjekt/hamster/pulls) with your branch
6. That's it!

See [How to contribute](https://github.com/HamsterProjekt/.github/blob/main/CONTRIBUTING.md) for more information.


## History

During the period 2015-2017 there was a major effort to
[rewrite hamster](https://github.com/projecthamster/hamster-gtk)
(repositories: `hamster-lib/dbus/cli/gtk`).
Unfortunately, after considerable initial progress the work has remained in alpha state
for some time now. Hopefully the effort will be renewed in the future.

In the meantime, this sub-project aims to pursue development of the "legacy" Hamster
code base, maintaining database compatibility with the widely installed
[v1.04](https://github.com/projecthamster/hamster/releases/tag/hamster-time-tracker-1.04),
but migrating to `Gtk3` and `python3`.  
This will allow package maintainers to provide
new packages for recent releases of mainstream Linux distributions for which the old
1.04-based versions are no longer provided.

With respect to 1.04, some of the GUI ease of use has been lost, especially for handling
tags, and the stats display is minimal now. So if you are happy with your hamster
application and it is still available for your distribution, upgrade is not recommended
yet.

In the meantime recent (v2.2+) releases have good backward data compatibility and are
reasonably usable. The aim is to provide a new stable v3.0 release in the coming
months (i.e. early 2020).
