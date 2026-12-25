# Oracle LEGACY_ANALYTICS — архитектура данных и OLAP

[English](README.md) | [Русский](README.ru.md)

**Опубликованная документация:** [Документация LEGACY_ANALYTICS](https://ekatmoz88-alt.github.io/LEGACY_ANALYTICS-demo-data-platform/)

Техническая документация платформы данных **LEGACY_ANALYTICS**, развёрнутой и работавшей на офисном сервере под Oracle Global 11g. Репозиторий описывает реляционную модель, проектные изменения схемы, словарь данных, SQL-материалы и размерное проектирование в Oracle SQL Developer Data Modeler.

## Назначение

Репозиторий посвящён реляционной модели Oracle GLOBAL, изменениям схемы, выполненным в рамках проекта, словарю данных, SQL-скриптам и материалам OLAP-проектирования.

## Состав

- [Документация OLAP](docs/LEGACY_ANALYTICS-OLAP-DOCUMENTATION.md).
- [Финальная спецификация AnalyticsDemo / AnalyticsCube_A](docs/model/CUBE-1111-FINAL-SPECIFICATION.md) — **Documentation Complete; Technical Validation Pending**.
- [Финальная OLAP-схема AnalyticsCube_A](docs/model/olap-diagram.mmd).
- [Настройка схемы LEGACY_ANALYTICS](docs/LEGACY_ANALYTICS-DEMO-SETUP.md).
- [Проектирование в Oracle SQL Developer Data Modeler](docs/LEGACY_ANALYTICS-DATA-MODELER-DESIGN.ru.md) — история проекта, размерная модель, role-playing dimensions, иерархии, меры и экспорт в Oracle AW.
- [Реляционная модель](docs/model/LEGACY_ANALYTICS-RELATIONAL-MODEL.md).
- [Источники Oracle](docs/sources/ORACLE-LEGACY_ANALYTICS-SOURCES.md).
- [Model Repository: анализ метаданных LEGACY_ANALYTICS](docs/Model Repository-LEGACY_ANALYTICS-analysis.md).
- [Model Repository: каталог метаданных](docs/Model Repository-metadata-catalog.md).
- [Model Repository: домены и логические типы](docs/data-dictionary/Model Repository-domains-logical-types.md) и [диаграмма связей](docs/model/Model Repository-domains-logical-types.mmd).
- `data-dictionary/` — извлечённый словарь данных.
- `sql/` — SQL-скрипты и заметки по выполнению.
- `sources/oracle/` — предоставленный архив Oracle Data Modeler.

## Документированные изменения схемы

- В `GLOBAL.UNITS_FACT` добавляются роли временного ключа `SHIP_MONTH_ID` и `DELIVERY_MONTH_ID`; обе заполняются из `MONTH_ID`.
- Таблица `CUST_ACCOUNT` создаётся через CTAS на основе `CUSTOMER_DIM` и `ACCOUNT`; это физическая таблица, а не представление.

## Дополнительные материалы: Claim-domain drafts

В каталоге [`docs/claim-domain-draft/`](docs/claim-domain-draft/README.md) собраны отдельные проектные черновики по предметной области claim:

- [Обзор и границы доказательств](docs/claim-domain-draft/README.md).
- [HTML-обзор](docs/claim-domain-draft/index.html).
- [Анализ архитектуры базы данных](docs/claim-domain-draft/database-architecture-review.md).
- [Черновик руководства администратора](docs/claim-domain-draft/administrator-guide.md).
- [Черновик REST API](docs/claim-domain-draft/rest-api-specification.md) и [OpenAPI 3.1](docs/claim-domain-draft/openapi-draft.yaml).
- [Материалы SOAP-интеграции](docs/claim-domain-draft/soap-integration-specification.md) и [фрагмент XSD запроса](docs/claim-domain-draft/soap-create-claim-request.xsd).
- [Заметки по SQL](docs/claim-domain-draft/sql-design-notes.sql).

**Статус этих материалов — Draft.** Они представляют собой проектные наброски и анализ доступных фрагментов, а не подтверждённую спецификацию работающей системы. В частности, наличие этих документов не доказывает, что claim-domain реализован в той же базе данных или в OLAP-кубе `AnalyticsCube_A`.

Извлечённые метаданные `AnalyticsCube_A` и проектные материалы claim-domain рассматриваются раздельно. Для подтверждения физической модели необходимы DDL или системный каталог Oracle; для REST — первичные сведения о маршрутах, методах и авторизации; для SOAP — WSDL, binding, endpoint и схемы ответов. SQL-фрагменты являются иллюстративными заметками и не предназначены для непосредственного запуска как production migration.

## Тестирование и ограничения доступа

Историческая среда LEGACY_ANALYTICS работала на офисном сервере. Исходная проектная среда сейчас недоступна для разрешённого runtime-тестирования в рамках публичного портфолио. Поэтому сквозное тестирование исходного приложения, сервера БД, фоновых заданий и развёртывания OLAP не заявляется.

Публичная проверка ограничена предоставленными материалами проекта, извлечёнными метаданными, SQL-скриптами, словарём данных и артефактами Data Modeler. Статический анализ SQL и модели, а также проверки документации не доказывают, что исторический сервер сейчас работает или что описанные объекты по-прежнему развёрнуты. Выполнение на отдельно подготовленной демонстрационной схеме, если оно проводится, должно обозначаться именно как проверка демонстрационной среды, а не исходной LEGACY_ANALYTICS.

## Границы и ограничения

Платформа LEGACY_ANALYTICS была развёрнута и работала на офисном сервере. Документация основана на материалах реального проекта, Oracle Global 11g, проектных инструкциях, SQL-скриптах и модели Data Modeler. Текущее состояние исторического сервера и базы данных при подготовке публичной версии портфолио повторно не проверялось.

Реляционная платформа отделена от размерного проектирования и фактического экспорта в Oracle Analytic Workspace. Первоначальная установка схемы прямо исключает создание AW; экспорт из Data Modeler является отдельной операцией. Техническая верификация финальных DDL/SQL и объектов Oracle AW остаётся **Pending**. Перед повторным применением SQL-скриптов необходимо проверить версию БД, объекты, права и факт предыдущего выполнения.

Слой SQLite и C#-компоненты относятся к отдельному проекту Deshifrator и не входят в платформу LEGACY_ANALYTICS.

## Теги

`oracle` · `LEGACY_ANALYTICS` · `data-modeling` · `sql` · `data-dictionary` · `database-documentation`

## Исходные документы

- [AnalyticsDemo.pdf — исходный документ](https://github.com/ekatmoz88-alt/technical-docs-library/blob/main/02_ORACLE/AnalyticsDemo.pdf)
- [LEGACY_ANALYTICSdemo schemes.pdf — исходные схемы](https://github.com/ekatmoz88-alt/technical-docs-library/blob/main/02_ORACLE/LEGACY_ANALYTICSdemo%20schemes.pdf)
- [Детальная Model Repository-диаграмма иерархий](docs/model/olap-diagram-Model Repository-source.mmd)
- [Каталог UUID иерархий Model Repository](docs/Model Repository-metadata-catalog.md)
