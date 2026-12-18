---
layout: default
title: xerial.org
description: >-
  Personal site of Taro L. Saito, Senior Principal Software Engineer at
  Treasure AI and Ph.D. in Computer Science from the University of Tokyo.
  Creator of Wvlet, Uni, Airframe, sqlite-jdbc, and snappy-java.
redirect_from:
  - /software/
---

<section class="hero">
  <div class="hero-avatar">
    <img src="/image/leo.png" alt="Portrait of Taro L. Saito" width="80" height="80" loading="eager">
  </div>
  <h1 class="hero-name">Taro L. Saito</h1>
  <p class="hero-role">
    Senior Principal Software Engineer at
    <a href="https://www.treasure.ai/">Treasure AI</a> &middot;
    Ph.D., Computer Science &middot; California
  </p>
  <p class="hero-bio">
    I design query languages, query engines, and open-source
    infrastructure for data at scale. I am currently building
    <a href="https://wvlet.org/wvlet/">Wvlet</a>, a flow-style query language
    and DBMS, and <a href="https://wvlet.org/uni/">Uni</a>, the Scala 3
    library that Wvlet is built on.
  </p>
  {% include social.html %}
</section>

<section class="section">
  <header class="section-header">
    <h2>Recent updates</h2>
  </header>
  <ul>
    <li>2026-12-17: Slides: <a href="/slides/2026-12-17-ddia2-in-30min/">30分でわかるデータ指向アプリケーションデザイン 第2版</a> (in Japanese).</li>
    <li>2026-12-14: Updated the <a href="/publication">publication list</a> from DBLP and fixed broken links.</li>
    <li>2026-11: <strong>データ指向アプリケーションデザイン 第2版</strong>, the Japanese translation of <em>Designing Data-Intensive Applications, 2nd Edition</em> by Martin Kleppmann and Chris Riccomini. O&rsquo;Reilly Japan. <a href="https://www.oreilly.co.jp/books/9784814401802/">O&rsquo;Reilly Japan</a> · <a href="https://www.amazon.co.jp/dp/4814401809/">Amazon</a></li>
    <li>2026: <strong>Hard to Read, Hard to Maintain? Refactoring Complex SQL into Wvlet Pipelines.</strong> PVLDB 19(12), 2026. <a href="https://doi.org/10.14778/3827998.3828140">doi:10.14778/3827998.3828140</a></li>
  </ul>
</section>

<section class="section" id="talks">
  <header class="section-header">
    <h2>Talks</h2>
    <p class="section-sub">30分でわかるデータ指向アプリケーションデザイン 第2版 (2026-12-17, in Japanese). <a href="/slides/2026-12-17-ddia2-in-30min/">Open full screen</a></p>
  </header>
  <div style="position: relative; width: 100%; aspect-ratio: 16 / 9;">
    <iframe src="/slides/2026-12-17-ddia2-in-30min/?embed=1" title="30分でわかるデータ指向アプリケーションデザイン 第2版" loading="lazy" allowfullscreen style="position: absolute; inset: 0; width: 100%; height: 100%; border: 0; border-radius: 12px;"></iframe>
  </div>
</section>

<section class="section" id="projects">
  <header class="section-header">
    <h2>Current focus</h2>
    <p class="section-sub">Projects I&rsquo;m actively designing and shipping.</p>
  </header>
  <div class="card-grid card-grid-focus">
    <a class="card" href="https://wvlet.org/wvlet/">
      <h3 class="card-title-logo"><img class="card-logo" src="/image/logos/wvlet.svg" alt="" width="40" height="40">Wvlet</h3>
      <p>A flow-style query language and DBMS. Wvlet runs queries on its own columnar engine and can also compile them to SQL for DuckDB, Trino, Snowflake, and Hive.</p>
      <span class="card-tag">Query language · DBMS</span>
    </a>
    <a class="card" href="https://wvlet.org/uni/">
      <h3 class="card-title-logo"><img class="card-logo" src="/image/logos/uni.svg" alt="" width="40" height="40">Uni</h3>
      <p>Essential Scala 3 utilities for JVM, Scala.js, and Scala Native: object wiring, logging, JSON and MessagePack, Rx, HTTP, RPC, MCP servers, and testing. Uni is the successor of Airframe.</p>
      <span class="card-tag">Scala 3</span>
    </a>
    <a class="card" href="https://wvlet.org/airframe">
      <h3 class="card-title-logo"><img class="card-logo" src="/image/logos/airframe.svg" alt="" width="40" height="40">Airframe</h3>
      <p>Essential building blocks for Scala: dependency injection, logging, RPC, HTTP, JSON, MessagePack, and the AirSpec testing framework.</p>
      <span class="card-tag">Scala</span>
    </a>
  </div>
</section>

<section class="section">
  <header class="section-header">
    <h2>Widely used libraries</h2>
    <p class="section-sub">Long-running open-source projects with broad adoption.</p>
  </header>
  <div class="card-grid">
    <a class="card" href="https://github.com/xerial/sqlite-jdbc">
      <h3>sqlite-jdbc</h3>
      <p>The JDBC driver for SQLite, used in thousands of Java and Scala projects.</p>
      <span class="card-tag">Java</span>
    </a>
    <a class="card" href="https://github.com/xerial/snappy-java">
      <h3>snappy-java</h3>
      <p>Fast Snappy compression and decompression for Java. A standard dependency in many big-data stacks.</p>
      <span class="card-tag">Java</span>
    </a>
    <a class="card" href="https://github.com/msgpack/msgpack-java">
      <h3>msgpack-java</h3>
      <p>The MessagePack serializer implementation for Java.</p>
      <span class="card-tag">Java</span>
    </a>
    <a class="card" href="https://github.com/xerial/sbt-pack">
      <h3>sbt-pack</h3>
      <p>Create distributable Scala application packages from sbt.</p>
      <span class="card-tag">sbt</span>
    </a>
    <a class="card" href="https://github.com/xerial/sbt-sonatype">
      <h3>sbt-sonatype</h3>
      <p>Publish Scala and Java projects to Maven Central directly from sbt.</p>
      <span class="card-tag">sbt</span>
    </a>
    <a class="card" href="https://github.com/xerial/sbt-sql">
      <h3>sbt-sql</h3>
      <p>Generate Scala case classes from SQL files at compile time.</p>
      <span class="card-tag">sbt</span>
    </a>
  </div>
  <p class="section-footer">
    <a href="https://github.com/xerial" class="link-arrow">More projects on GitHub &rarr;</a>
  </p>
</section>

<section class="section">
  <header class="section-header">
    <h2>Research &amp; writing</h2>
  </header>
  <div class="card-grid card-grid-compact">
    <a class="card card-minimal" href="/publication">
      <h3>Publications</h3>
      <p>Peer-reviewed papers on databases, query processing, and genome informatics.</p>
    </a>
    <a class="card card-minimal" href="/genome-science">
      <h3>Genome Sciences</h3>
      <p>Personal genome analysis, genome browsers, and sequence alignment.</p>
    </a>
    <a class="card card-minimal" href="https://medium.com/@taroleo">
      <h3>Articles on Medium</h3>
      <p>Essays on Scala, databases, engineering, and working in tech.</p>
    </a>
    <a class="card card-minimal" href="https://xerial.org/scala-cookbook/">
      <h3>Scala Cookbook (JP)</h3>
      <p>Tutorial for the Scala programming language, in Japanese.</p>
    </a>
  </div>
</section>

<section class="section section-about">
  <header class="section-header">
    <h2>About</h2>
  </header>
  <p>
    I&rsquo;m based in California, originally from Tokyo. I earned
    my Ph.D. from the Department of Computer Science at the University of
    Tokyo, and spent seven years as an assistant professor in computational
    biology before joining Treasure Data, now Treasure AI, in 2014. My work spans query
    languages, query optimization, transaction processing, cluster computing,
    and genome informatics.
  </p>
  <p>
    <a class="link-arrow" href="/leo">Full bio and CV &rarr;</a>
    &middot;
    <a href="/leoj">日本語</a>
  </p>
</section>
