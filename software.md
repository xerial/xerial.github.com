---
layout: page
title: Software
tagline: Open-source projects I design, build, and maintain.
---

## Query Languages & Data

### [Wvlet](https://wvlet.org/wvlet/)
A flow-style query language for SQL engines. Wvlet (pronounced *weave-let*)
compiles to SQL for DuckDB, Trino, Hive, and other engines, making data
pipelines composable and reproducible. Source:
<https://github.com/wvlet/wvlet>.

## Scala Ecosystem

### [Airframe](https://wvlet.org/airframe)
Essential building blocks for Scala — dependency injection, structured
logging, RPC, HTTP, JSON, MessagePack, and the
[AirSpec](https://wvlet.org/airframe/docs/airspec) testing framework.
Source: <https://github.com/wvlet/airframe>.

### [uni](https://wvlet.org/uni/)
Essential Scala utilities, refined for Scala 3 with minimal dependencies —
Design (DI), logging, JSON, MessagePack, Rx, HTTP client, control flow.
Source: <https://github.com/wvlet/uni>.

### [LArray](https://github.com/xerial/larray)
Large off-heap arrays and memory-mapped files for Java and Scala, beyond
the 2 GB JVM array limit.

## Rust

### [Runi](https://github.com/wvlet/runi)
A curated collection of small, composable Rust libraries for building
reliable infrastructure and CLI tools.

## Java Libraries

### [sqlite-jdbc](https://github.com/xerial/sqlite-jdbc)
The JDBC driver for [SQLite](https://sqlite.org). Embedded in thousands of
Java and Scala projects; one of the most widely used JDBC drivers in the
ecosystem.

### [snappy-java](https://github.com/xerial/snappy-java)
Fast Snappy compressor and decompressor for Java, bundled in many
big-data stacks.

## sbt Plugins

### [sbt-pack](https://github.com/xerial/sbt-pack)
Create distributable Scala application packages from sbt.

### [sbt-sonatype](https://github.com/xerial/sbt-sonatype)
Publish Scala and Java projects to Maven Central directly from sbt.

### [sbt-sql](https://github.com/xerial/sbt-sql)
Generate Scala case classes from `.sql` files at compile time.
