---
title: "sqlite-utils 4.4"
category: "Other"
source: "Simon Willison"
url: "https://simonwillison.net/2026/Dec/14/sqlite-utils/"
authors: []
date: "2026-12-14T22:41:58+00:00"
score: 10
guid: "https://simonwillison.net/2026/Dec/14/sqlite-utils/"
image: ""
generated: "2026-12-17T20:32:16+05:30"
---

Release: sqlite-utils 4.4 table.transform() and table.extract() now accept a before_swap= callback. You can use this to inspect or modify the replacement table after the rows have been copied but before it takes the place of the original. ( #1064 ) That feature was suggested by GPT-6.3 Astra to help resolve an edge case in the implementation of column extraction for Datasette . Tags: sqlite-utils , annotated-release-notes
