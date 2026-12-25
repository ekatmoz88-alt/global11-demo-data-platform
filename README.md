# Oracle LEGACY_ANALYTICS — Data Model & OLAP Architecture

[English](README.md) | [Русский](README.ru.md)

**Published documentation:** [LEGACY_ANALYTICS documentation](https://ekatmoz88-alt.github.io/LEGACY_ANALYTICS-demo-data-platform/)

Technical documentation for the real **LEGACY_ANALYTICS** data platform, deployed and operated on an office server using Oracle Global 11g. The repository documents the relational model, project-specific schema changes, data dictionary, SQL materials, and the Oracle SQL Developer Data Modeler dimensional-design workflow.

This repository is dedicated to the Oracle relational model, the schema changes documented for the project, the data dictionary, and OLAP design artefacts. It does not document the separate Deshifrator WPF application suite.

## Scope

- Oracle Global 11g sample schema and the `GLOBAL` relational model.
- Data dictionary extracted from the supplied project materials.
- Role-playing time-key demonstration in `GLOBAL.UNITS_FACT`.
- CTAS creation of `CUST_ACCOUNT`.
- Conceptual OLAP model inventory and diagrams.
- Supplementary claim-domain design drafts, kept separate from the extracted `AnalyticsCube_A` metadata and deployed relational model.

## Repository structure

- `docs/LEGACY_ANALYTICS-OLAP-DOCUMENTATION.md` — OLAP documentation and conceptual patterns.
- `docs/LEGACY_ANALYTICS-DEMO-SETUP.md` — setup sequence and documented schema changes.
- `docs/LEGACY_ANALYTICS-DATA-MODELER-DESIGN.md` — project history, dimensional-model construction workflow, role-playing dimensions, hierarchies, measures, and Oracle AW export behavior.
- `docs/Model Repository-LEGACY_ANALYTICS-analysis.md` — Model Repository `AnalyticsDemo` design metadata, evidence boundaries and recommended extraction sequence.
- `docs/Model Repository-metadata-catalog.md` — catalogue of Model Repository repository metadata tables and their documented fields.
- `sql/01_extract_LEGACY_ANALYTICS_core.sql` — read-only extraction queries for the selected Model Repository design.
- `docs/model/LEGACY_ANALYTICS-RELATIONAL-MODEL.md` — relational tables, relationships, and interpretation boundaries.
- `docs/sources/ORACLE-LEGACY_ANALYTICS-SOURCES.md` — Oracle package inventory and source references.
- `docs/claim-domain-draft/` — separate, explicitly unverified claim-domain design materials: [HTML overview](docs/claim-domain-draft/index.html), database architecture review, draft administrator guide, REST/OpenAPI and SOAP/XSD contract fragments, and SQL notes. These drafts are not treated as proof of deployed endpoints or as part of the `AnalyticsCube_A` metadata.
- `data-dictionary/` — extracted data dictionary.
- `sql/` — reviewed SQL scripts and execution notes.
- `sources/oracle/` — supplied Oracle Data Modeler archive.

## Quick start

1. Prepare the Oracle Global 11g sample schema using the official README and distribution referenced in [sources](docs/sources/ORACLE-LEGACY_ANALYTICS-SOURCES.md).
2. Install the `GLOBAL` schema using its documented installation procedure.
3. For Oracle 12c, apply the additional privileges in [01_oracle12c_privileges.sql](sql/01_oracle12c_privileges.sql).
4. Apply [02_AnalyticsDemo_schema_changes.sql](sql/02_AnalyticsDemo_schema_changes.sql) once.
5. Do not run `global_11g_create_cubes.sql` for this scenario: the project instructions explicitly exclude Analytic Workspace creation.

## Documented schema changes

### Role-playing time keys

Two columns are added to `GLOBAL.UNITS_FACT`:

- `SHIP_MONTH_ID VARCHAR2(7)`
- `DELIVERY_MONTH_ID VARCHAR2(7)`

The supplied instruction populates both from `MONTH_ID`. This demonstrates two roles for one time dimension; it does not provide independent shipment and delivery dates.

### CUST_ACCOUNT

A physical table is created using `CREATE TABLE ... AS SELECT`, joining `CUSTOMER_DIM` and `ACCOUNT` by `ACCOUNT_ID`. This is a CTAS table, not a view.

## Testing scope and access limitations

The historical LEGACY_ANALYTICS environment was deployed on an office server. The original project environment is not available for authorized runtime testing in this public portfolio. Therefore, current end-to-end behavior of the historical application, database server, scheduled jobs, and OLAP deployment is not claimed as tested.

The public review is limited to the supplied project materials, extracted metadata, SQL scripts, data dictionary, and Data Modeler artefacts. Static SQL/model review and documentation checks do not prove that the original server is currently running or that the documented objects remain deployed. Any execution against a separately prepared sample schema must be reported as a sample-environment check, not as a test of the original LEGACY_ANALYTICS environment.

## Evidence and limitations

LEGACY_ANALYTICS was deployed and operated on an office server. The documentation is based on the real project environment, the Oracle Global 11g package, project instructions, SQL scripts, and Data Modeler materials. The historical deployment is a project fact; the current state of that server and database was not rechecked while preparing this public portfolio version.

The documentation distinguishes the deployed relational platform from dimensional-design artefacts and from any Oracle Analytic Workspace export/deployment. The initial schema setup explicitly excludes AW creation; Data Modeler export is a separate operation. See the [Data Modeler design history](docs/LEGACY_ANALYTICS-DATA-MODELER-DESIGN.md). Before reapplying a schema-change script in any environment, verify the database version, object availability, privileges, and whether the change has already been applied.

- The schema-change scripts are intended for one-time application and are not idempotent.
- Both role-playing columns initially receive the same `MONTH_ID`.
- CTAS does not automatically reproduce all constraints, indexes, triggers, or later source-table changes.
- Oracle 12c privileges are separate from the base schema installation.
- OLAP artefacts in the documentation do not mean that an Analytic Workspace is created or deployed.

## Project boundary

Deshifrator, MobileClient, StationaryClient, PassportPaint, SQLite, and their C# source excerpts are documented in the [unified PPO Territory project documentation](https://github.com/ekatmoz88-alt/territory-descriptor-unified/tree/main/materials/deshifrator). They are not components of the Oracle LEGACY_ANALYTICS project.

## Tags

`oracle` · `LEGACY_ANALYTICS` · `data-modeling` · `sql` · `data-dictionary` · `database-documentation`


## Original source documents

- [AnalyticsDemo.pdf — source document](https://github.com/ekatmoz88-alt/technical-docs-library/blob/main/02_ORACLE/AnalyticsDemo.pdf)
- [LEGACY_ANALYTICSdemo schemes.pdf — source diagrams](https://github.com/ekatmoz88-alt/technical-docs-library/blob/main/02_ORACLE/LEGACY_ANALYTICSdemo%20schemes.pdf)
- [Detailed Model Repository hierarchy diagram](docs/model/olap-diagram-Model Repository-source.mmd)
- [Model Repository hierarchy UUID catalogue](docs/Model Repository-metadata-catalog.md)
