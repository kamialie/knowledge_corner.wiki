# Introduction

[Intro to data warehousing, Oracle](https://docs.oracle.com/database/121/DWHSG/concept.htm)

Data warehouse is a databse designed to enable business intelligent activities.
The goal is to consolidate data from all sources and become _single source of
truth_. DW is much more read oriented (query and analysis) as opposed to
write/update (transactions). In addition to relational database includes
extraction, transportation, transformation, loading (ETL), statistical
analysis, reporting, data mining and other activities. Key characteristics of
DW are subject oriented, integrated (resource naming conflicts and
inconsistencies), nonvolatile (once entered data should not change), time
varient (focus on change over time). ETL is the main focus of modern DW; most
or all transformation is performed on the host database.

Data mart is a limited score DW that may serve 1 department or line of business
(much faster than fill warehouse). There are two types:
+ independent (directly from source data) - might be inconsistent across
several marts
+ dependent (fed from warehouse) - no inconsistencies, but requires
pre-existing warehouse

Operational data store (ODS) is clean and validated data, but not historically
deep (f.e. 1 day). ODS supports daily operations and can be used are source to
load DW.

_Dimension_ represents a different category, such as region, time, product type,
etc. _Fact_ contains measurements (mostly numeric data like grade, wages, etc)
and is related to _dimenstion_. _Cube_ is a multi-dimensional matrix of data
that has multiple dimentions (independent variables) and measures (dependent
variables) that are created by an  OLAP system.

Online transaction processing (OLTP) vs data warehouse (online analytical
processing, OLAP)
| Subject				| OLTP	| Data warehouse	|
|:----------------------|-------|-------------------|
| Source of data		| operational data	| consolidated data, data coming from various OLTP databases	|
| Workload				| supports only predefined operations, application might be tuned or configured to support only these operations	| designed to accomodate add hoc queries, because data might not be known in advance	|
| Schema design			| often use fully normalized schemas to optimize update/insert/delete performance and quarantee data consistency	| often use partially denormolized schemas to optimize query and analytical performance	|
| Data modification		| end users routinly make modifications; is always up-to-date and reflects current state of business	| update regularly, f.e.  nightly or weekly, using bulk data modification techniques, end users do not update data except when analytical tools	|
| Typical operations	| handful or records, short and fast inserts and updates initialized by end users	| scanning of thousands or millons of rows, perioduc long-running batch jobs refreshing the data	|
| Historical data		| usually store data for weeks or months, store historical data as needed to meet the requirements of the current transaction | usually store data for months or years	|

### Architectures

Enterprise Data Warehouse (EDW) is consolidated storage of raw data as the center of data warehousing
architecture.

| Type	| Description	|
|:------|---------------|
| basic	| simple architecture keeps all data (metadata, raw data, summary data) in the middle between data sources and end users. Summaries are pre-computed common expensive and long-running operation results	|
| with a staging area	| data is cleaned and processed from data sources before it's put into warehouse; can be done programatically, altough many DWs use staging area	|
| with a staging area and data marts	| further customization using data marts to separate data betwen end users based on line of business or other criterias	|
