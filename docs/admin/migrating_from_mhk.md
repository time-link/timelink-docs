# Migrating from MHK

Older installations use MHK (MySQL/MariaDB at the home level, projects
under `sources/`, users under `users/`). Since timelink 1.4.0 the
command line tool can migrate an MHK home to a modern multi-project
Timelink home (see [Timelink home](../reference/timelink_home.md)) in
one staged operation:

* each project under the MHK home's `sources/` gets a project directory
under `<to>/projects/` with the
[standard layout](../tutorial/setting_up_a_project/create_a_new_project.md),
and its Kleio sources and structures are copied there;
* the linking information — real entities and the links that glue
  duplicate persons together, which lives in the MHK database and *not*
  in the source files — is exported and re-imported, so it survives the
  migration;
* the databases are rebuilt from the sources by a Kleio server;
* the MHK users are migrated **with their old passwords**: a user keeps
  typing the same password, and it is transparently upgraded on first
  login.

## Before you start

* A working `timelink` installation (see
  [installing timelink](../introduction/installing_timelink.md)).
* [Docker](https://www.docker.com/) running — rebuilding the databases
  starts a Kleio server container.
* If some projects have no linking exports yet (below), the MHK
  MariaDB/MySQL server must be up so they can be generated during the
  migration.

Nothing in the MHK home is modified: the migration reads from it and
writes only to the target home.

## Step 1 — review the plan

```shell
timelink migrate mhk --from ~/mhk-home --to ~/timelink-home --dry-run
```

prints, for every project: whether identification exports exist, which
link-migration strategy applies, and which users would come across —
and changes nothing.

If you work with an AI agent connected to the
[Timelink MCP server](../ai_agents/mcp_server.md), the agent can do the
same inspection with the read-only `scan_mhk_home` tool and advise on
the plan.

## Step 2 — migrate one pilot project

Start small, with a project that has linking exports:

```shell
timelink migrate mhk --from ~/mhk-home --to ~/timelink-home --projects ilhavo
```

then check the result: the new project appears in
`timelink db list`, the web interface, and `list_projects` of the MCP
server; entity counts look sane; real entities and links are present.

## Step 3 — migrate the rest

Omit `--projects` to migrate everything, or repeat with explicit names.
`--with-extras` also copies `notebooks/`, `inferences/`, `extras/`,
`etc/` and `mappings/` directories when they exist.

## How the linking information migrates

Real entities and links are restored through Kleio identification files
(authority registers). Two sources are possible, selected by
`--links-from`:

| Strategy | What happens |
|---|---|
| `exports` | reuse the `mhk_identification_*.cli` files already in the project's `identifications/` directory |
| `mariadb` | regenerate the identification files from the live MHK database (needs MariaDB up) |
| `auto` (default) | `exports` when files exist, otherwise `mariadb`; projects where neither is possible are migrated without linking information and reported |
| `none` | skip linking migration entirely |

The identification files are imported after the sources, recreating the
real entities and their links; links created in MHK keep their `MHK`
status. If MariaDB is down, projects without exports are still migrated
— the linking information is simply reported as not migrated, and can
be added later by re-running the migration for those projects.

## Users and passwords

Users under the MHK home's `users/` directory are recreated in the
target home's user database (`system/database/sqlite/`). Their MHK
password hashes are carried over, so **the old MHK password keeps
working**: on first successful login it is verified with the legacy
algorithm and immediately re-stored with the modern one (argon2).
Access levels map MHK level 3 → admin and level 2 → manager.

Use `--skip-users` to leave users out (they can be added later by hand).

## Options overview

| Option | Purpose |
|---|---|
| `--from`, `--to` | MHK home (default: the installed one) and target Timelink home |
| `--projects` | comma-separated project names; default: all |
| `--dry-run` | show the plan, change nothing |
| `--links-from` | `auto` (default), `exports`, `mariadb` or `none` |
| `--with-extras` | also copy notebooks/inferences/extras/etc/mappings |
| `--skip-users` | do not migrate users |
| `--skip-rebuild` | copy files but do not rebuild databases |
| `--db-type` | `sqlite` (default) or `postgres` for the rebuilt databases |

## What is not migrated

* Kleio byproducts (`.xml`, `.rpt`, `.err`, …) — they are regenerated
  from the sources on import.
* Git submodule relationships between nested projects: each nested
  project becomes a plain project directory of its own.
* The MySQL/MariaDB databases themselves stay untouched; the new home
  uses its own databases rebuilt from the sources.
