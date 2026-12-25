# Oracle LEGACY_ANALYTICS — Data Model & OLAP Architecture

Документация реальной платформы Oracle LEGACY_ANALYTICS и связанного размерного дизайна Data Modeler. `AnalyticsDemo` — исходное имя дизайна Data Modeler, а не статус проекта.

## Документация

- [Подготовка среды и изменения схемы](LEGACY_ANALYTICS-DEMO-SETUP.md)
- [Проектирование в Oracle SQL Developer Data Modeler — EN](LEGACY_ANALYTICS-DATA-MODELER-DESIGN.md)
- [Проектирование в Oracle SQL Developer Data Modeler — RU](LEGACY_ANALYTICS-DATA-MODELER-DESIGN.ru.md)
- [Документация OLAP](LEGACY_ANALYTICS-OLAP-DOCUMENTATION.md)
- [Финальная спецификация AnalyticsDemo / AnalyticsCube_A](model/CUBE-1111-FINAL-SPECIFICATION.md) — **Documentation Complete; Technical Validation Pending**.
- [Финальная OLAP-схема AnalyticsCube_A](model/olap-diagram.mmd)
- [Реляционная модель GLOBAL](model/LEGACY_ANALYTICS-RELATIONAL-MODEL.md)
- [Географическое измерение GEO_ROLLUP](model/geographical-dimension.md) — **Draft**, ключи и иерархия требуют проверки в Oracle Data Modeler.
- [Заметки по восстановлению модели](model/model-recovery-notes.md)
- [Источники и архив Oracle](sources/ORACLE-LEGACY_ANALYTICS-SOURCES.md)
- [Model Repository LEGACY_ANALYTICS — анализ метаданных](Model Repository-LEGACY_ANALYTICS-analysis.md)
- [Каталог Model Repository metadata tables и hierarchy UUID](Model Repository-metadata-catalog.md)
- [Подробная Model Repository-диаграмма иерархий](model/olap-diagram-Model Repository-source.mmd)
- [Домены и логические типы Model Repository](data-dictionary/Model Repository-domains-logical-types.md)
- [Диаграмма доменов и логических типов Model Repository](model/Model Repository-domains-logical-types.mmd)
- [Черновые материалы claim-domain](claim-domain-draft/index.html) — отдельная доказательная линия; REST/SOAP-контракты не подтверждают развёрнутые endpoint-ы.
- [Исходные PDF LEGACY_ANALYTICS](https://github.com/ekatmoz88-alt/technical-docs-library/tree/main/02_ORACLE) — оригинальные документы и схемы.

## Границы проекта

Этот сайт посвящён только Oracle Global 11g / AnalyticsDemo. External Case Service, Deshifrator, WPF и SQLite документируются в объединённом проектном хабе Reference Platform / «Document Workstation» / External Case Service и не являются компонентами LEGACY_ANALYTICS. External Case Service сохраняет собственную границу системы; WPF и SQLite относятся к компонентам Deshifrator.
