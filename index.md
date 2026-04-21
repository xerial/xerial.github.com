---
layout: default
title: xerial.org
description: >-
  Personal site of Taro L. Saito — Senior Principal Software Engineer at
  Treasure Data, Ph.D. in Computer Science from the University of Tokyo.
  Creator of Wvlet, Airframe, sqlite-jdbc, and snappy-java.
---

<section class="hero">
  <div class="hero-avatar">
    <img src="/image/leo.png" alt="Portrait of Taro L. Saito" width="160" height="160" loading="eager">
  </div>
  <h1 class="hero-name">Taro L. Saito</h1>
  <p class="hero-role">
    Senior Principal Software Engineer at
    <a href="https://www.treasuredata.com/">Treasure Data</a> &middot;
    Ph.D., Computer Science &middot; Cupertino, CA
  </p>
  <p class="hero-bio">
    I design query languages, distributed query engines, and open-source
    infrastructure for data at scale. Currently building
    <a href="https://wvlet.org/wvlet/">Wvlet</a> — a flow-style query language
    for SQL engines — alongside the
    <a href="https://wvlet.org/airframe">Airframe</a> ecosystem for Scala.
  </p>
  {% include social.html %}
</section>

<section class="section">
  <header class="section-header">
    <h2>Current focus</h2>
    <p class="section-sub">Projects I&rsquo;m actively designing and shipping.</p>
  </header>
  <div class="card-grid">
    <a class="card card-featured" href="https://wvlet.org/wvlet/">
      <h3>Wvlet</h3>
      <p>A flow-style query language that compiles to SQL for DuckDB, Trino, Hive, and other engines. Designed for composable, reproducible data pipelines.</p>
      <span class="card-tag">Scala · Query Language</span>
    </a>
    <a class="card" href="https://wvlet.org/airframe">
      <h3>Airframe</h3>
      <p>Essential building blocks for Scala — DI, logging, RPC, HTTP, JSON, MessagePack, AirSpec testing framework.</p>
      <span class="card-tag">Scala</span>
    </a>
    <a class="card" href="https://wvlet.org/uni/">
      <h3>uni</h3>
      <p>Essential Scala utilities refined for Scala 3 with minimal dependencies — design, logging, JSON, Rx, HTTP.</p>
      <span class="card-tag">Scala 3</span>
    </a>
    <a class="card" href="https://github.com/wvlet/runi">
      <h3>Runi</h3>
      <p>A curated collection of small, composable Rust libraries for reliable infrastructure and CLI tools.</p>
      <span class="card-tag">Rust</span>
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
      <p>The JDBC driver for SQLite — embedded in thousands of Java and Scala projects across the ecosystem.</p>
      <span class="card-tag">Java</span>
    </a>
    <a class="card" href="https://github.com/xerial/snappy-java">
      <h3>snappy-java</h3>
      <p>Fast Snappy compression and decompression for Java. A standard dependency in many big-data stacks.</p>
      <span class="card-tag">Java</span>
    </a>
    <a class="card" href="https://github.com/xerial/larray">
      <h3>LArray</h3>
      <p>Large off-heap arrays and memory-mapped files for Java and Scala, beyond the 2 GB JVM array limit.</p>
      <span class="card-tag">Scala</span>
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
  </div>
  <p class="section-footer">
    <a href="/software" class="link-arrow">See all software &rarr;</a>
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
      <h3>Genome Science</h3>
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
    I&rsquo;m based in Cupertino, California, originally from Tokyo. I earned
    my Ph.D. from the Department of Computer Science at the University of
    Tokyo, and spent seven years as an assistant professor in computational
    biology before joining Treasure Data in 2014. My work spans query
    languages, query optimization, transaction processing, cluster computing,
    and genome informatics.
  </p>
  <p>
    <a class="link-arrow" href="/leo">Full bio and CV &rarr;</a>
    &middot;
    <a href="/leoj">日本語</a>
  </p>
</section>
