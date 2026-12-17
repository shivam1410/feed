---
title: "datasette 1.0a49"
category: "Other"
source: "Simon Willison"
url: "https://simonwillison.net/2026/Dec/16/datasette/"
authors: []
date: "2026-12-16T05:30:37+00:00"
score: 12
guid: "https://simonwillison.net/2026/Dec/16/datasette/"
image: ""
generated: "2026-12-17T20:32:16+05:30"
---

Release: datasette 1.0a49 I covered the biggest feature in this release in this advent video a couple of days ago: column extraction, allowing you to select one or more columns in a table and extract them out to another table, referenced by a foreign key. The release also features a new API explorer - try that out here - as well as an improved system for tracking and then debugging permission checks. Datasette tracks the 200 most recent permission checks that were performed, so users with the permissions-debug permission can debug permissions policies. This interface was pretty noisy, since a page might run dozens of permission checks just for things like seeing if the user should have a visible "edit" button or not. Datasette core now marks permission checks as "used" when they gate a real action that the user has performed - like updating or deleting a row. Plugins can then use the new request_permission_checks() hook to take custom actions against the list of checks used during a request. Tags: datasette , annotated-release-notes
