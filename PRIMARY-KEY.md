* Primary keys in ClickHouse are not unique for each row in a table
* The primary key of a ClickHouse table determines how the data is sorted when written to disk
* The index created by the primary key does not contain an entry for every row but instead contains an entry for every 8,192 rows (referred to as index granularity)