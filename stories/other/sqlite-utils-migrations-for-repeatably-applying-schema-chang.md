---
title: "sqlite-utils migrations, for repeatably applying schema changes to a SQLite database (Advent Day 10)"
category: "Other"
source: "Simon Willison"
url: "https://simonwillison.net/2026/Dec/10/sqlite-utils-migrations/"
authors: []
date: "2026-12-10T23:29:13+00:00"
score: 10
guid: "https://simonwillison.net/2026/Dec/10/sqlite-utils-migrations/"
image: ""
generated: "2026-12-17T20:32:16+05:30"
---

sqlite-utils migrations, for repeatably applying schema changes to a SQLite database (Advent Day 10) I added database migrations to sqlite-utils in version 4 in July, then today I extended them to add CLI commands for creating new migrations in version 4.3 . Today's video shows how you can use the CLI tool to create and modify tables, recording those changes in a migrations.py file that can then be applied to other copies of the same database. Here's the relevant documentation . Tags: schema-migrations , sqlite , sqlite-utils
