---
layout: page
title: Software
tagline: Open-source projects I design, build, and maintain.
---

## Query Languages & Data

### <img class="heading-logo" src="/image/logos/wvlet.svg" alt="" width="32" height="32"> [Wvlet](https://wvlet.org/wvlet/)
A flow-style query language and DBMS. Wvlet (pronounced *weave-let*) starts
from a table and pipes it through operators, in the order data flows. Wvlet
runs queries on its own columnar engine, in-process on the JVM, Node.js, or
browsers, or as a native binary. Wvlet can also compile queries to SQL for
DuckDB, Trino, Snowflake, and Hive. Docs: <https://wvlet.org/wvlet/docs/>,
playground: <https://wvlet.org/wvlet/playground/>, source:
<https://github.com/wvlet/wvlet>.

## Scala Ecosystem

### <img class="heading-logo" src="/image/logos/uni.svg" alt="" width="32" height="32"> [Uni](https://wvlet.org/uni/)
Essential Scala 3 utilities for the JVM, Scala.js, and Scala Native: object
wiring, logging, JSON and MessagePack, Rx, HTTP, RPC, MCP servers, web UI,
and testing, with minimal dependencies. Uni is the Scala 3 successor of
Airframe, and Wvlet is built on it. Source: <https://github.com/wvlet/uni>.

### <img class="heading-logo" src="/image/logos/airframe.svg" alt="" width="32" height="32"> [Airframe](https://wvlet.org/airframe)
Essential building blocks for Scala: dependency injection, structured
logging, RPC, HTTP, JSON, MessagePack, and the
[AirSpec](https://wvlet.org/airframe/docs/airspec) testing framework.
Source: <https://github.com/wvlet/airframe>.

## Java Libraries

### [sqlite-jdbc](https://github.com/xerial/sqlite-jdbc)
The JDBC driver for [SQLite](https://sqlite.org), used in thousands of
Java and Scala projects.

### [snappy-java](https://github.com/xerial/snappy-java)
Fast Snappy compressor and decompressor for Java, bundled in many
big-data stacks.

### [msgpack-java](https://github.com/msgpack/msgpack-java)
The [MessagePack](https://msgpack.org/) serializer implementation for Java.

## sbt Plugins

### [sbt-pack](https://github.com/xerial/sbt-pack)
Create distributable Scala application packages from sbt.

### [sbt-sonatype](https://github.com/xerial/sbt-sonatype)
Publish Scala and Java projects to Maven Central directly from sbt.

### [sbt-sql](https://github.com/xerial/sbt-sql)
Generate Scala case classes from `.sql` files at compile time.
