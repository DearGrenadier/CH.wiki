https://clickhouse.com/docs/en/optimize/sparse-primary-indexes

* Primary keys in ClickHouse are not unique for each row in a table
* The primary key of a ClickHouse table determines how the data is sorted when written to disk
* The index created by the primary key does not contain an entry for every row but instead contains an entry for every 8,192 rows (referred to as index granularity)

This granularity concept creates a [sparse](https://yetanotherdevblog.com/dense-vs-sparse-indexes/) index that can easily fit in memory. The granules represent a stripe of the smallest amount of column data which gets processed during SELECT queries.
