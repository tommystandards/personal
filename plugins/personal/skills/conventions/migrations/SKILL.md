---
name: migrations
description: Use when changing a database's schema in the user's own projects, or adding, generating, editing, squashing, rewriting, resetting or reviewing its migration files, history or baseline.
metadata:
  covers-files: ["**/migrations/**/*.sql", "**/migrations/**/*.rs", "**/migrations/**/*.py", "**/migrations/**/*.cs", "**/migrations/**/*.ts", "**/migrations/**/*.js", "**/migrations/**/*.mjs", "**/migrations/**/*.cjs", "**/migrations/**/*.mts", "**/migrations/**/*.cts", "**/migrations/**/*.jsx", "**/migrations/**/*.tsx", "**/migrations/**/*.go", "**/migrations/**/*.rb", "**/migrations/**/*.java", "**/migrations/**/*.kt", "**/migrations/**/*.php", "**/migrations/**/*.ex", "**/migrations/**/*.exs", "**/migrations/**/*.psql", "**/migrations/**/*.sh", "**/migrations/**/*.ps1", "**/migrations/**/*.toml", "**/migrations/**/*.json", "**/migrations/**/*.yaml", "**/migrations/**/*.yml", "**/migrations/**/*.xml", "**/Migrations/**/*.sql", "**/Migrations/**/*.rs", "**/Migrations/**/*.py", "**/Migrations/**/*.cs", "**/Migrations/**/*.ts", "**/Migrations/**/*.js", "**/Migrations/**/*.mjs", "**/Migrations/**/*.cjs", "**/Migrations/**/*.mts", "**/Migrations/**/*.cts", "**/Migrations/**/*.jsx", "**/Migrations/**/*.tsx", "**/Migrations/**/*.go", "**/Migrations/**/*.rb", "**/Migrations/**/*.java", "**/Migrations/**/*.kt", "**/Migrations/**/*.php", "**/Migrations/**/*.ex", "**/Migrations/**/*.exs", "**/Migrations/**/*.psql", "**/Migrations/**/*.sh", "**/Migrations/**/*.ps1", "**/Migrations/**/*.toml", "**/Migrations/**/*.json", "**/Migrations/**/*.yaml", "**/Migrations/**/*.yml", "**/Migrations/**/*.xml"]
  loads-on: {write: migrations/0001/up.sql}
  not-on: {write: docs/migrations/README.md}
---

# Migrations

Owns how a schema changes once its records are in use, when its migration baseline may be rewritten instead, and what is preserved and backed up first.

Establish which databases depend on the migration history and which records must survive. Once a database holds records someone uses, however young the project, or the owner has declared the schema stable, make each schema change a new migration that keeps the records, added after the last, and test it and the application on a representative copy. A replacement built as `personal:implementation` says may instead start its own baseline and convert the records once, tested the same way. Otherwise, such as before the schema is merged or installed anywhere, rewrite the baseline and rebuild or reset the databases that depend on it in place of carry-forward migrations. Either way, verify the application against a fresh database built from the whole history. Before a reset or delete, save the records that must survive as [personal:approval](../approval/SKILL.md) keeps and checks a backup, even when no backup of the rest is wanted, and check that they load into the new baseline. Then reset or delete as [personal:approval](../approval/SKILL.md) says, and restore those records.

## Check

Check which databases depend on the history, that a schema with records in use or declared stable changed only by a new migration, or a replacement's one-time conversion, that kept them on a representative copy, any other baseline was rewritten rather than carried forward, the application works against a fresh database built from the whole history, any data reset or deleted was backed up first unless [personal:approval](../approval/SKILL.md) waives it, and the records that must survive are back.
