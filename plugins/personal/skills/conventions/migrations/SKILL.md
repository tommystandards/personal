---
name: migrations
description: Use when adding, generating, editing, squashing, rewriting, resetting or reviewing a database's migration files, history or baseline while its schema is still in development.
---

# Migrations

Owns when a development migration baseline may be rewritten and what is preserved and backed up first.

Establish which databases depend on the migration history and which records must survive. Once a database holds records someone uses, however young the project, or the owner has declared the schema stable, make each schema change a new migration that keeps the records, added after the last, and test it on a representative copy. Otherwise, such as before the schema is merged or installed anywhere, rewrite the baseline and rebuild or reset the databases that depend on it in place of carry-forward migrations, then verify the application against a fresh database built from the baseline. Before a reset or delete, save the records that must survive as [personal:approval](../approval/SKILL.md) keeps and checks a backup, even when no backup of the rest is wanted, and check that they load into the new baseline. Then reset or delete as [personal:approval](../approval/SKILL.md) says, and restore those records.

## Check

Check which databases depend on the history, that a schema with records in use or declared stable changed only by a new migration that kept them on a representative copy, any other development baseline was rewritten rather than carried forward and the application works against a fresh database built from it, any data reset or deleted was backed up first unless [personal:approval](../approval/SKILL.md) waives it, and the records that must survive are back.
