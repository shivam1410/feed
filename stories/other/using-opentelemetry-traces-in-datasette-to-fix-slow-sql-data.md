---
title: "Using OpenTelemetry Traces in Datasette to fix slow SQL (Datasette Advent Day 22)"
category: "Other"
source: "Simon Willison"
url: "https://simonwillison.net/2026/Dec/22/opentelemetry-traces/"
authors: []
date: "2026-12-22T23:58:27+00:00"
score: 12
guid: "https://simonwillison.net/2026/Dec/22/opentelemetry-traces/"
image: ""
generated: "2026-12-23T19:04:38+05:30"
---

Using OpenTelemetry Traces in Datasette to fix slow SQL (Datasette Advent Day 22) Alex Garcia added OpenTelemetry support to Datasette earlier this year. In today's Datasette Advent video he uses it to track down a slow SQL query in a dashboard built on 7 million flights, then fixes it with indexes. The video features these plugins, all created by Alex: datasette-otel-viewer for debugging traces locally datasette-otel-otlp-exporter for sending them to OTLP endpoints datasette-otel-file-exporter for exporting traces to JSON or Parquet, locally or in S3 Tags: youtube , datasette , alex-garcia , opentelemetry
