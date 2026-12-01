# Installation

Kumbuka requires PostgreSQL 17 or newer. PDF export optionally uses the separate `html2pdf` service configured in the administration UI or with `KUMBUKA__PDF_URL`.

The project provides a Docker Compose stack for development and small self-hosted setups, Kustomize manifests for Kubernetes, and release binaries for running Kumbuka directly.

## PostgreSQL versions

| Requirement                    | Version                      |
| ------------------------------ | ---------------------------- |
| Minimum required major version | **17**                       |
| Recommended deployment version | **18**                       |
| Maximum tested major version   | **19, provisionally tested** |

PostgreSQL 17 is the minimum because the current baseline migration executes `SET transaction_timeout = 0`. PostgreSQL introduced that setting in version 17, so initializing a database on PostgreSQL 16 or older fails. See the [PostgreSQL 17 release notes](https://www.postgresql.org/docs/17/release-17.html).

The supplied Docker Compose, Kubernetes, and database test configurations use PostgreSQL 18. Use the latest maintenance release for your selected major version.

There is no enforced maximum server version. PostgreSQL versions above 19 have unverified compatibility.

### Compatibility validation

On 2026-11-20, the PostgreSQL package's 69 top-level test cases were exercised against disposable databases on PostgreSQL 17, 18, and 19. Each test used a separate database because the consolidated baseline explicitly targets the `public` schema. The current migrations, concurrent startup, and database reopen checks passed.

Each version passed 67 cases and failed the same two cases: a page-status assertion compares different Go types, and a legacy migration test references a removed migration file. PostgreSQL 19 compatibility remains provisional until those test issues are resolved and the complete suite passes.

### Upgrading PostgreSQL

Back up the database before a major-version upgrade and follow PostgreSQL's `pg_upgrade` or dump/restore procedure. Changing a container image tag alone does not upgrade an existing data directory. See [PostgreSQL upgrade procedures](https://www.postgresql.org/docs/19/upgrading.html).

{{subpages}}
