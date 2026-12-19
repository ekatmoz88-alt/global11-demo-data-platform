<div class="case-study-page">

  <nav class="case-study-nav" aria-label="Project navigation">
    <a class="case-study-brand" href="../index.html">GLOBAL11 Documentation</a>
    <a href="../index.html">Data Model &amp; OLAP</a>
    <a href="database-architecture-review.html">Architecture Review</a>
    <a href="openapi-draft.yaml">OpenAPI Draft</a>
  </nav>

  <header class="case-study-hero">
    <p class="case-study-eyebrow">Oracle Architecture · Design Case Study</p>
    <h1>Claim Domain Architecture &amp; API Design</h1>
    <p class="case-study-lead">A structured review of a conceptual Oracle claim-domain model, its data-management design, and draft REST/SOAP integration contracts — presented alongside a separate set of extracted Oracle OLAP metadata.</p>
    <div class="case-study-tags">
      <span>Oracle Database</span><span>Data Architecture</span><span>OpenAPI 3.1</span><span>SOAP / XML</span><span>OLAP Metadata</span>
    </div>
  </header>

  <section class="case-study-panel case-study-status">
    <div>
      <p class="case-study-kicker">Evidence status</p>
      <h2>Design draft · Technical validation pending</h2>
      <p>The relational claim-domain and API materials are design drafts. The <code>Cube_1111</code> section records extracted OLAP metadata. Neither evidence track proves that the claim-domain design was deployed or implemented in the same database or cube.</p>
    </div>
    <span class="case-study-status-label">Not production-verified</span>
  </section>

  <section class="case-study-panel">
    <p class="case-study-kicker">01 · Project overview</p>
    <h2>Two separate evidence tracks</h2>
    <div class="case-study-grid">
      <article class="case-study-track">
        <span class="case-study-track-number">A</span>
        <h3>Relational claim-domain design</h3>
        <p>Conceptual Oracle entities, candidate indexes, partitioning, materialized-view design, and incomplete REST/SOAP contract drafts.</p>
        <p class="case-study-muted">Not verified against a live database or deployed services.</p>
      </article>
      <article class="case-study-track">
        <span class="case-study-track-number">B</span>
        <h3>Oracle OLAP metadata — <code>Cube_1111</code></h3>
        <p>Metadata observations extracted from the analytic workspace, including fact entities, time roles, measures, and aggregation settings.</p>
        <p class="case-study-muted">Does not establish implementation of the separate claim-domain design.</p>
      </article>
    </div>
  </section>

  <section class="case-study-panel">
    <p class="case-study-kicker">02 · Documentation set</p>
    <h2>Project documents</h2>
    <div class="case-study-doc-list">
      <a class="case-study-doc" href="database-architecture-review.html"><span class="case-study-doc-type">ARCHITECTURE</span><strong>Database architecture review</strong><small>Claim-domain entities, index strategy, partitioning, materialized-view grain, and open design decisions.</small></a>
      <a class="case-study-doc" href="administrator-guide.html"><span class="case-study-doc-type">OPERATIONS</span><strong>Administrator guide</strong><small>Draft procedures for partition inspection, archival, materialized-view refresh, and statistics.</small></a>
      <a class="case-study-doc" href="rest-api-specification.html"><span class="case-study-doc-type">REST</span><strong>REST API specification</strong><small>Known fields, conceptual mappings, and unresolved contract decisions.</small></a>
      <a class="case-study-doc" href="openapi-draft.yaml"><span class="case-study-doc-type">OPENAPI 3.1</span><strong>OpenAPI draft</strong><small>Reusable request and response schemas. Operation paths and HTTP methods are intentionally not invented.</small></a>
      <a class="case-study-doc" href="soap-integration-specification.html"><span class="case-study-doc-type">SOAP / XML</span><strong>SOAP/XML integration specification</strong><small>Request example, field mapping, and WSDL prerequisites.</small></a>
      <a class="case-study-doc" href="soap-create-claim-request.xsd"><span class="case-study-doc-type">XSD</span><strong>SOAP CreateClaim request schema</strong><small>Request payload structure only; not a complete WSDL contract.</small></a>
      <a class="case-study-doc" href="sql-design-notes.sql"><span class="case-study-doc-type">SQL</span><strong>SQL design notes</strong><small>Reviewed illustrative SQL fragments; not a migration script.</small></a>
    </div>
  </section>

  <section class="case-study-panel">
    <p class="case-study-kicker">03 · Extracted metadata</p>
    <h2><code>Cube_1111</code> — OLAP observations</h2>
    <p>The available metadata records the following properties. These are observations from the inspected metadata, not proof of query performance or successful production execution.</p>
    <div class="case-study-table-wrap">
      <table class="case-study-table">
        <thead><tr><th>Property</th><th>Recorded observation</th><th>Evidence boundary</th></tr></thead>
        <tbody>
          <tr><td>Model type</td><td>Dimensional / Multidimensional</td><td>Extracted model metadata</td></tr>
          <tr><td>Primary fact entity</td><td><code>UNITS FACT</code></td><td>Identified in extracted metadata</td></tr>
          <tr><td>Additional fact entity</td><td><code>PRICE FACT</code></td><td>Appears in raw logs; active model membership is not confirmed</td></tr>
          <tr><td>Time roles</td><td><code>Order_Month</code>, <code>Shipped_month</code>, <code>Delivery_month</code></td><td>Three role-playing uses of the Time dimension</td></tr>
          <tr><td>Measures</td><td><code>MSR_1</code>, <code>MSR_2</code>, <code>CALC_MSR1</code></td><td>Extracted measure metadata; <code>CALC_MSR1</code> uses <code>RANKOVER(H)</code></td></tr>
          <tr><td>Default aggregation</td><td><code>SUM</code></td><td>Recorded default</td></tr>
          <tr><td>Aggregation target</td><td><code>AGGREGATE CUBE_1111</code></td><td>Recorded aggregation metadata</td></tr>
          <tr><td>Sparsity</td><td>Not marked as sparse</td><td>Limited to the inspected metadata</td></tr>
        </tbody>
      </table>
    </div>
  </section>

  <section class="case-study-panel">
    <p class="case-study-kicker">04 · Relational design scope</p>
    <h2>Claim-domain model</h2>
    <p>The supplied materials describe a conceptual Oracle schema containing claim, person, branch, employee, document, insurance, and reference-data entities. The proposed analytical view joins claims, persons, branches, and claim details.</p>
    <div class="case-study-note">
      <strong>Not confirmed against a live Oracle instance</strong>
      <ul>
        <li>Oracle version, edition, installed options, and licensing.</li>
        <li>Actual table and column names, keys, constraints, and data types.</li>
        <li>Production query workload and execution plans.</li>
        <li>Successful creation and FAST refresh of <code>ARF_CASE_VIEW</code>.</li>
        <li>Actual REST routes, HTTP methods, authentication, and error payloads.</li>
        <li>SOAP namespace, binding, service address, response, and fault definitions.</li>
      </ul>
    </div>
  </section>

  <section class="case-study-panel case-study-release">
    <p class="case-study-kicker">05 · Release gate</p>
    <h2>Before implementation</h2>
    <p><strong>Do not run the SQL fragments as a production migration.</strong> Confirm the target Oracle version and compare the design with the database data dictionary before implementation.</p>
    <p>Oracle 11g does not support identity columns. If Oracle 11g is the target, use sequences and triggers or application-generated keys.</p>
  </section>

  <footer class="case-study-footer">
    <span>GLOBAL11 · Oracle Data Architecture &amp; OLAP</span>
    <a href="../index.html">← Back to GLOBAL11 documentation</a>
  </footer>

</div>
