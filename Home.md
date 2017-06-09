Let's see what we've got here!
```
show databases;
```

Create a database where you'll store your tables. We'll refer to this as `myname`.
```
create database myname;
```

Be careful not to disturb others. It's quite simple to drop a database:
```
drop database yourname cascade;
```

From now on, we'll be using our own `myname` database.
```
use play;
```

It should be empty.
```
show tables;
```

...


```
create table books(id int, title string, author_id int);
create table authors(id int, name string);

insert into authors values (1, 'J. K. Rouling'), (2, 'J. R. R. Jr. R. C. S. Tolkien'), (3, 'Steven Hawkings'), (4, 'Virginia Woolf');

insert into books values (10, 'The Hobbit', 2), (20, 'The Ring', 2), (30, 'The return of the Ring', 2), (40, 'The return of the Hobbit', 2), (50, 'Fantastic Quiddtich Players and Where toFind Them', 1), (60, 'Adventures of the young Dumbledore', 1), (70, 'A Brief History of Time', 3), (80, 'Extremly Brief History of Time', 3), (90, 'Even Shorter History of Time', 3), (100, 'Star Wars MMXLIV', 5);


select * from authors;
select count(*) from authors;
select * from books;
select count(*) from books;

select * from books where id = 10;
select * from books where author_id = 2;
select count(*), author_id from books group by author_id;

select count(*) from (select count(*) c, author_id from books group by author_id) t;

select a.name, b.title from books b left outer join authors a on b.author_id = a.id;
select a.name, b.title from books b right outer join authors a on b.author_id = a.id;
select a.name, b.title from books b full outer join authors a on b.author_id = a.id;
select a.name, b.title from books b inner join authors a on b.author_id = a.id;
select a.name, b.title from books b join authors a on b.author_id = a.id;

select a.name, b.title from books b, authors a where b.author_id = a.id;

select a.name, count(*) c from books b, authors a where b.author_id = a.id group by b.author_id, a.name;

select a.name, count(*) c from books b, authors a where b.author_id = a.id group by b.author_id, a.name order by c;

select a.name, b.title from books b, authors a where b.author_id = a.id and a.name='J. K. Rouling';

select a.name, count(*) c from books b, authors a where b.author_id = a.id group by b.author_id, a.name having c >=3 ;

-- Where are the data, how to load, how is it stored?
-- 
-- HDFS: distributed filesystem (not only a blob store), replication, designed for frequent failures
-- 
-- Frequently list hdfs
-- 
create database testdb;
use testdb;

create table t1(id int);

insert into t1 values (11), (22), (33);
insert into t1 values (44), (55);
insert into t1 values (66), (77);

create table t2 (id int, name string, salary double);
insert into t2 values (1, 'aaa', 2.3), (2, 'bbb', 1000000000);

create table t3 (id int, name string, salary double) row format delimited fields terminated by '|';
insert into t3 values (1, 'aaa', 2.3), (2, 'bbb', 1000000000);

-- should we demo this?
insert into t3 values (1, 'vvv|bbb', 2.3), (2, 'bbb', 1000000000);

-- We can look at the csv file;
-- 
-- Let's load data from a csv file.

CREATE TABLE b1 (id int, fname string, lname string, salary double) row format delimited fields terminated by '|';
LOAD DATA INPATH 'hdfs:///user/hive/data/b.csv' OVERWRITE INTO TABLE b1;

CREATE TABLE b2 (id int, fname string, lname string, salary double) row format delimited fields terminated by '|';
LOAD DATA LOCAL INPATH 'file:///home/hive/b.csv' OVERWRITE INTO TABLE b2;
-- !!! error hiveser2's machine...

-- External tables:
-- TODO it is meaning less just create with the right lcation
CREATE EXTERNAL TABLE b3 (id int, fname string, lname string, salary double) row format delimited fields terminated by '|' LOCATION 'hdfs:///user/hive/data/ext';
LOAD DATA INPATH 'hdfs:///user/hive/data/b.csv' OVERWRITE INTO TABLE b3;

-- A about metastore: if we store the data in the filesystem where are the metadata stored? Hive Metastore!

show databases;
use tpcds_bin_partitioned_orc_1000;
show tables;
describe customer;
describe extended customer;
describe formatted customer;

show create table b1;

-- Ok, but how hive works?

explain select a.name, count(*) c from books b, authors a where b.author_id = a.id group by b.author_id, a.name having c >=3 ;

explain extended select a.name, count(*) c from books b, authors a where b.author_id = a.id group by b.author_id having c >=3 ;

explain analyze select a.name, count(*) c from books b, authors a where b.author_id = a.id group by b.author_id having c >=3 ;

-- Let's try:

set hive.explain.user=false;

-- and run explain commands again.

set hive.explain.user=true;

-- Let's try to understand:

explain select * from books;
explain select * from books where id = 10;
explain select title from books where id = 10;
explain select count(*), author_id from books group by author_id;

-- What is map-reduce?
-- Slides...

use tpcds_bin_partitioned_orc_1000;

create table cx as select * from customer; 

-- look at files
-- more files -> because more (map) processes
-- tez on/off

set hive.execution.engine=mr;
set hive.execution.engine=tez;

select count(*), c_birth_month from customer group by c_birth_month;
explain select count(*),c_birth_month from customer group by c_birth_month;
select count(*) from customer where c_birth_month = 6;
explain select count(*) from customer where c_birth_month = 6;

-- tez is always faster, mr will be deprecated
-- hive was designed for querying large datasets (petabyte scale)
-- (later: db functionalities)

-- vectorization

set hive.vectorized.execution.enabled = true;
set hive.vectorized.execution.reduce.enabled = true;

set hive.vectorized.execution.enabled = false;
set hive.vectorized.execution.reduce.enabled = false;

drop table tx;
create table tx as select (x+100)/(x-100)*x*(x+23) / ((x -1) /100) / (x-1234) from (select c_customer_sk x from customer) t;

-- * check: off-on, performance
-- * we can see in plan
-- 
-- this should be turned on always
-- 
-- # count(*) - metastore, analyse compute statistics
-- 
-- let's try a simple count(*), 
-- fast
-- and explain
-- 
-- it comes from metastore
select count(*) from customer;

set hive.stats.autogather=false;
create table ccc as select * from customer; 
select count(*) from ccc;
analyze table ccc compute statistics;
select count(*) from ccc;
set hive.stats.autogather=true;

analyze table ccc compute statistics for columns;

-- in case of load it will be empty
-- TODO
-- statistincs are needed for cbo
-- look at a plan, what is CBO?
-- 
-- demo with select distinct

SET hive.cbo.enable=false;
SELECT count(DISTINCT c_birth_month) FROM customer;
SELECT count(*) FROM (select distinct c_birth_month from customer) t;
SET hive.cbo.enable=true;
SELECT count(DISTINCT c_birth_month) FROM customer;
SELECT count(*) FROM (select distinct c_birth_month from customer) t;

-- explain the differend plans with 1 or more reducer
-- no no no

-- ok, now we now about metastore, mr/tez, vectorization, cbo, hdfs
-- data are stored in file in some binary format, csv
-- 
-- orc format
-- 
-- The smallest, fastest columnar storage for Hadoop workloads
-- 
-- Facebook forked their own ORC format and then contributed features back into Apache Hive: https://code.facebook.com/posts/229861827208629/scaling-the-facebook-data-warehouse-to-300-pb/
-- 
-- IDEA: show some nice stats from Owen's presentation and/or Cloudera's article
-- 
-- ## Creating

create table police_orc stored as orc as select * from police;

-- Results in 10 files on HDFS.

-- If we insert into the table with

INSERT INTO police_orc VALUES (999, "category", "description", "Sunday", "date", "time", "district", "resolution", "address", "x", "y", "location", "pdid");

-- it gets written into a new file.

-- Selecting rows (form the end of the original file)

select * from police_orc where incidntnum = 991008997;

-- If we create another table sorted by this column, performance is way better:

create table police_orc_sorted stored as orc as select * from police_orc2 order by incidntnum;
select * from police_orc_sorted where incidntnum = 991008997;

-- * create...
-- * check ppd (csv vs orc) in case of a simple where
-- * cbo check ppd into a subquery
-- * predicate inference in a join...
-- 
-- column pruning,
-- 
-- sorted orc (complete block can be skipped)

select c_first_name, c_birth_month,c_customer_sk from customer order by c_birth_month,c_customer_sk limit 10;
select c_first_name, c_birth_month,c_customer_sk from customer distribute by c_birth_month sort by c_customer_sk limit 10;
create table tmp1 as select c_first_name, c_birth_month,c_customer_sk from customer order by c_birth_month,c_customer_sk;

select * from (select c_first_name, c_birth_month,c_customer_sk from customer order by c_birth_month,c_customer_sk) t where c_birth_month=2 limit 10;
select * from (select c_first_name, c_birth_month,c_customer_sk from customer distribute by c_birth_month sort by c_customer_sk) t where c_birth_month=2 limit 10;
create table tmp2 as select c_first_name, c_birth_month,c_customer_sk from customer distribute by c_birth_month sort by c_customer_sk;

-- why orc is important: acid, llap 
-- 
-- LLAP: hiveserver interactive
-- on/off see performance
-- we can see the diff in explain
-- 
-- acid: 
-- 
-- TODO: what does it mean, what are the capabilities
-- 
-- A table must
--  - be stored as ORC
--  - be bucketed
--  - have transactional=true table property
-- to enable ACID (updates, deletes).
-- 
-- Limitations:
--  - Can't update bucketing column
-- 
-- ### Enabling ACID
-- 
-- Changed parameters when turning on ACID (from Ambari):
-- 
--   Property	Service	Config Group	File Name	Current Value	Recommended Value
--   hive.support.concurrency	Hive	Default	hive-site	false	true
--   hive.txn.manager	Hive	Default	hive-site	org.apache.hadoop.hive.ql.lockmgr.DummyTxnManager	org.apache.hadoop.hive.ql.lockmgr.DbTxnManager
--   hive.exec.dynamic.partition.mode	Hive	Default	hive-site	strict	nonstrict
--   hive.enforce.bucketing	Hive	Default	hive-site	false	true
--   hive.compactor.worker.threads	Hive	Default	hive-site	0	1
--   hive.compactor.initiator.on	Hive	Default	hive-site	false	true
-- 
-- Create a minimal ACID table:

CREATE TABLE t1_acid (a int, b string)
CLUSTERED BY (a) INTO 2 BUCKETS STORED AS ORC
TBLPROPERTIES ("transactional"="true");

--  - how is it implemented?
--  - delta files are ORC tables with extra columns
--  - show ACID table (extra columns)
--  - Info: https://orc.apache.org/docs/acid.html
-- 
-- 
-- again: hive was no designed for this originally
-- with acid + llap it can be used as a db
-- 
-- orc is the best format but we can work with others:
-- 
-- other formats, mention parquette, avro
-- 
-- common data formats: xml, json
-- 

select get_json_object('{"a":123, "b": [1,"x", null]}', '$.b[1]');
select xpath ('<a><b id="1"><c/></b><b id="2"><c/></b></a>','/descendant::c/ancestor::b/@id');

-- common pattern that "let's transorm the original json data into orc nightly"
-- 
-- what did we learn: architecture, thumb rules: vect, tez, llap, cbo, orc
-- add this good sql (use explain, explain analyze,...) !!!

-- partitioning, count(*)

create table c1 as select c_customer_sk, c_birth_month from customer;

create table c1 stored as orc as select c_customer_sk, c_birth_month from customer;
--- create table c2 partitioned by (c_customer_sk int) stored as orc;

create table c2(c_customer_sk bigint) partitioned by (c_birth_month int) stored as orc;
create table c3(c_customer_sk bigint) partitioned by (c_birth_month int) stored as orc;

insert overwrite table c2 PARTITION (c_birth_month=1) select c_customer_sk from c1 where c_birth_month=1;

insert into table c2 PARTITION (c_birth_month=2) select c_customer_sk from c1 where c_birth_month=2;
insert into table c2 PARTITION (c_birth_month=3) select c_customer_sk from c1 where c_birth_month=3;

insert into table c3 PARTITION (c_birth_month) select c_customer_sk,c_birth_month from c1;

set hive.exec.dynamic.partition.mode=nonstrict;
insert into table c3 PARTITION (c_birth_month) select c_customer_sk,c_birth_month from c1;

-- ls /apps/hive/warehouse/tpcds_bin_partitioned_orc_1000.db/c3/
-- ls /apps/hive/warehouse/tpcds_bin_partitioned_orc_1000.db/c3/c_birth_month=6

select count(*) from c3 where c_birth_month=8;

explain select count(*) from c2 where c_birth_month=2;
select count(*) from c2 where c_birth_month=2;

-- how many partitions? around 1000 (no more than 10000)
-- 
-- bucketing
-- 
-- this is the other way to distribut the data, the difference is that it is base on a hashing
-- 
-- hash(int)=int so let's try

create table t2(int) ....
insert 1
insert 5
insert 11

create table myc1(c_customer_sk int, c_birth_month int) clustered by (c_customer_sk) into 256 buckets stored as orc;
create table myc2(c_customer_sk int, c_first_name string) clustered by (c_customer_sk) into 256 buckets stored as orc;

insert into myc1 select c_customer_sk, c_birth_month from customer;
insert into myc2 select c_customer_sk, c_first_name from customer;

select myc1.c_customer_sk,  myc1.c_birth_month, myc2.c_first_name from myc1 left outer join myc2 on myc1.c_customer_sk=myc2.c_customer_sk limit 10;


create table myc3(c_customer_sk int, c_birth_month int) stored as orc;
create table myc4(c_customer_sk int, c_first_name string) stored as orc;

insert into myc3 select c_customer_sk, c_birth_month from customer;
insert into myc4 select c_customer_sk, c_first_name from customer;

select myc3.c_customer_sk,  myc3.c_birth_month, myc4.c_first_name from myc3 left outer join myc4 on myc3.c_customer_sk=myc4.c_customer_sk limit 10;


create table myc5(c_customer_sk int, c_birth_month int) clustered by (c_customer_sk) sorted by (c_customer_sk) into 256 buckets stored as orc;
create table myc6(c_customer_sk int, c_first_name string) clustered by (c_customer_sk) sorted by (c_customer_sk) into 256 buckets stored as orc;

insert into myc5 select c_customer_sk, c_birth_month from customer order by c_customer_sk;
insert into myc6 select c_customer_sk, c_first_name from customer order by c_customer_sk;

select myc5.c_customer_sk,  myc5.c_birth_month, myc6.c_first_name from myc5 left outer join myc6 on myc5.c_customer_sk=myc6.c_customer_sk limit 10;
-- !?!?!?!? exception !?!?!?

-- why is it good?
-- 
-- in itself the tables are stored in blocks...
-- 
-- but joins
-- 
-- what kind of joins do we have?
-- 
-- * shuffle join
-- * merge join (smb)
-- * mapjoin
-- 
-- skews
-- 
-- * Avoid skewed datasets
-- * use skews 

select count(*) c, c_first_name from customer group by c_first_name order by c desc limit 20;

create table cskew(c_customer_sk bigint, c_first_name string) skewed by (c_first_name) on ('', 'James', 'John', 'Robert', 'Michael', 'William', 'David', 'Richard', 'Charles', 'Joseph') stored as orc;

insert into table cskew select c_customer_sk, c_first_name from customer;

select count(*) from cskew where c_first_name='';
select count(*) from cskew where c_first_name='Robert';
select count(*) from cskew where c_first_name='Donald';

-- it was not faster...
-- 
-- TODO?? skew join??
-- 
-- what type data we have...
-- 
-- denormalize, lateral view

create table tt1 (id int, arr array<int>);
insert into table tt1 select 20, array(5,6,7,8,9);
insert into table tt1 select 10, array(1,2,3);
select * from tt1;
select id, arr[0], arr[2] from tt1;

select id, a from tt1 lateral view explode (arr) aaa as a;

create table tt2 (id int, s string);
insert into tt2 values (1, "a,b,c"), (2, "x,y,z,w");
select id, split(s,",") from tt2;
select id, a from tt2 lateral view explode (split(s,",")) bbb as a;

-- winwdowing 
--
-- query with join:

select t.sk, c.c_first_name, t.c_birth_month from (select c_birth_month, max(c_customer_sk) sk from customer group by c_birth_month) t left outer join customer c on t.sk = c.c_customer_sk;
-- it is nulpointerexception, (related to https://issues.apache.org/jira/browse/HIVE-15904 ?)
select t.sk, c.c_first_name, t.c_birth_month from (select c_birth_month, max(c_customer_sk) sk from customer group by c_birth_month) t inner join customer c on t.sk = c.c_customer_sk;

-- TODO debug, repro with small data, repro with ptest

-- rewritten query, using windowin (analitical funtctions)

select * , rank() over (partition by c_birth_month order by c_customer_sk desc) as rank from customer limit 10;
select * from (select c_first_name, c_birth_month, c_customer_sk , rank() over (partition by c_birth_month order by c_customer_sk desc) as rank from customer) ranked where ranked.rank =1

-- but the self-join is faster :(
-- it is not realy predictable which solution perform better (for example because of LLAP caching, CBO)

-- q3

select
       dt.d_year, item.i_brand_id brand_id, item.i_brand brand, sum(ss_ext_sales_price) sum_agg
from
       date_dim dt, store_sales, item
where
       dt.d_date_sk = store_sales.ss_sold_date_sk
       and store_sales.ss_item_sk = item.i_item_sk
       and item.i_manufact_id = 436
       and dt.d_moy = 12
group by dt.d_year , item.i_brand , item.i_brand_id
order by dt.d_year , sum_agg desc , brand_id
limit 10;

-- 73049
select count(*) from date_dim;

-- 2879987999
select count(*) from store_sales;

-- 300000
select count(*) from item;

select
       dt.d_year, item.i_brand_id brand_id, item.i_brand brand, ss_ext_sales_price
from
       date_dim dt, store_sales, item
where
       dt.d_date_sk = store_sales.ss_sold_date_sk
       and store_sales.ss_item_sk = item.i_item_sk
limit 10;

-- too long
select
       dt.d_year, item.i_brand_id brand_id, item.i_brand brand, sum(ss_ext_sales_price) sum_agg
from
       date_dim dt, store_sales, item
where
       dt.d_date_sk = store_sales.ss_sold_date_sk
       and store_sales.ss_item_sk = item.i_item_sk
group by dt.d_year , item.i_brand , item.i_brand_id
limit 10;

select
       dt.d_year, item.i_brand_id brand_id, item.i_brand brand, ss_ext_sales_price
from
       date_dim dt, store_sales, item
where
       dt.d_date_sk = store_sales.ss_sold_date_sk
       and store_sales.ss_item_sk = item.i_item_sk
       and item.i_manufact_id = 436
       and dt.d_moy = 12
limit 10;

-- 494256
select count(*) from (
select
       dt.d_year, item.i_brand_id brand_id, item.i_brand brand, ss_ext_sales_price
from
       date_dim dt, store_sales, item
where
       dt.d_date_sk = store_sales.ss_sold_date_sk
       and store_sales.ss_item_sk = item.i_item_sk
       and item.i_manufact_id = 436
       and dt.d_moy = 12
) t;

-- 587
select count(*) from (
select
       dt.d_year, item.i_brand_id brand_id, item.i_brand brand, sum(ss_ext_sales_price) sum_agg
from
       date_dim dt, store_sales, item
where
       dt.d_date_sk = store_sales.ss_sold_date_sk
       and store_sales.ss_item_sk = item.i_item_sk
       and item.i_manufact_id = 436
       and dt.d_moy = 12
group by dt.d_year , item.i_brand , item.i_brand_id
order by dt.d_year , sum_agg desc , brand_id
) t;

-- ## Pengcheng's query optimization
-- this is a the q3 tpc-ds query, on 1T tpc-ds data...

select
       dt.d_year, item.i_brand_id brand_id, item.i_brand brand, sum(ss_ext_sales_price) sum_agg
from
       date_dim dt, store_sales, item
where
       dt.d_date_sk = store_sales.ss_sold_date_sk
       and store_sales.ss_item_sk = item.i_item_sk
       and item.i_manufact_id = 436
       and dt.d_moy = 12
group by dt.d_year , item.i_brand , item.i_brand_id
order by dt.d_year , sum_agg desc , brand_id
limit 10;

set hive.auto.convert.join.noconditionaltask.size=1000;

SET hive.cbo.enable=false;
SET hive.cbo.enable=true;

set hive.tez.dynamic.partition.pruning=false;
set hive.tez.dynamic.partition.pruning=true;

explain Select dt.d_year, item.i_brand_id brand_id, item.i_brand brand, sum(ss_ext_sales_price) sum_agg from date_dim dt, store_sales, item where        dt.d_date_sk = store_sales.ss_sold_date_sk        and store_sales.ss_item_sk = item.i_item_sk       and item.i_manufact_id = 436       and dt.d_moy = 12 group by dt.d_year , item.i_brand , item.i_brand_id order by dt.d_year , sum_agg desc , brand_id limit 10;

select dt.d_year, item.i_brand_id brand_id, item.i_brand brand, sum(ss_ext_sales_price) sum_agg from date_dim dt, store_sales, item where        dt.d_date_sk = store_sales.ss_sold_date_sk        and store_sales.ss_item_sk = item.i_item_sk       and item.i_manufact_id = 436       and dt.d_moy = 12 group by dt.d_year , item.i_brand , item.i_brand_id order by dt.d_year , sum_agg desc , brand_id limit 10;

set hive.auto.convert.join.noconditionaltask.size=858783744;

-- * check column pruning and PPd (ORC)
-- * CBO -> better join order (no)
-- * noconditionaltask mapjoin (OK)
-- * dynamic partition pruning
-- 
-- 
-- how do we use data, llap
-- (sometimes trn off cbo when it takes more time than query execution)
-- 
-- summary...
-- 
-- integration with other tools
-- 

```
