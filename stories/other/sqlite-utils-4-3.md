---
title: "sqlite-utils 4.3"
category: "Other"
source: "Simon Willison"
url: "https://simonwillison.net/2026/Dec/10/sqlite-utils/"
authors: []
date: "2026-12-10T23:17:18+00:00"
score: 8
guid: "https://simonwillison.net/2026/Dec/10/sqlite-utils/"
image: ""
generated: "2026-12-19T08:48:32+05:30"
---

Release: sqlite-utils 4.3 As is increasingly the case this month, recording an advent calendar video about migrations in sqlite-utils inspired me to add a new feature: you can now create and update migration files using the CLI . Here's an example: sqlite-utils create-table creatures.db \ creatures id integer name text --pk id -R sqlite-utils add-column creatures.db \ creatures weight float --record -R is short for --record - in both cases it means that instead of applying the specified change to the database that change should instead be written to a migrations.py file. Having constructed that file, you can apply those migrations to a database like this: sqlite-utils migrate creatures.db Tags: sqlite-utils , schema-migrations , sqlite
