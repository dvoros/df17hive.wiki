# Creating your own database

Let's see what we've got here!
```sql
show databases;
```

Create a database where you'll store your tables. We'll refer to this as `myname`.
```sql
create database myname;
```

Be careful not to disturb others. It's quite simple to drop a database:
```sql
drop database yourname cascade;
```

From now on, we'll be using our own `myname` database.
```sql
use play;
```

It should be empty.
```sql
show tables;
```

# Some basic SQL

Let's create two tables.
```sql
create table books(id int, title string, author_id int);
create table authors(id int, name string);
```

Now make up some authors and books.
```sql
insert into authors values (1, 'J. K. Rouling'), (2, 'J. R. R. Jr. R. C. S. Tolkien'), (3, 'Steven Hawkings'), (4, 'Virginia Woolf');

insert into books values (10, 'The Hobbit', 2), (20, 'The Ring', 2), (30, 'The return of the Ring', 2), (40, 'The return of the Hobbit', 2), (50, 'Fantastic Quiddtich Players and Where toFind Them', 1), (60, 'Adventures of the young Dumbledore', 1), (70, 'A Brief History of Time', 3), (80, 'Extremly Brief History of Time', 3), (90, 'Even Shorter History of Time', 3), (100, 'Star Wars MMXLIV', 5);
```

Some simple selects:
```sql
select * from authors;
select count(*) from authors;
select * from books;
select count(*) from books;

select * from books where id = 10;
select * from books where author_id = 2;
select count(*), author_id from books group by author_id;
```

You can use subqueries,
```sql
select count(*) from (select count(*) c, author_id from books group by author_id) t;
```

and joins

```sql
select a.name, b.title from books b left outer join authors a on b.author_id = a.id;
select a.name, b.title from books b right outer join authors a on b.author_id = a.id;
select a.name, b.title from books b full outer join authors a on b.author_id = a.id;
select a.name, b.title from books b inner join authors a on b.author_id = a.id;
select a.name, b.title from books b join authors a on b.author_id = a.id;

select a.name, b.title from books b, authors a where b.author_id = a.id;
```

Do some grouping:
```sql
select a.name, count(*) c from books b, authors a where b.author_id = a.id group by b.author_id, a.name;

select a.name, count(*) c from books b, authors a where b.author_id = a.id group by b.author_id, a.name order by c;

select a.name, b.title from books b, authors a where b.author_id = a.id and a.name='J. K. Rouling';

select a.name, count(*) c from books b, authors a where b.author_id = a.id group by b.author_id, a.name having c >=3 ;
```

# Storage on HDFS

Let's return to creating databases and tables. How are tables stored?

```sql
use testdb;

create table t1(id int);

insert into t1 values (11), (22), (33);
insert into t1 values (44), (55);
insert into t1 values (66), (77);
```

Let's take a look at HDFS:

```bash
hdfs dfs -ls /hive/warehouse/...
hdfs dfs -cat ...
```

With more data types and custom delimiters:

```sql
create table t2 (id int, name string, salary double);
insert into t2 values (1, 'aaa', 2.3), (2, 'bbb', 1000000000);

create table t3 (id int, name string, salary double) row format delimited fields terminated by '|';
insert into t3 values (1, 'aaa', 2.3), (2, 'bbb', 1000000000);
```

Be careful though!

```sql
insert into t3 values (1, 'vvv|bbb', 2.3), (2, 'bbb', 1000000000);
```

# Partitioning

With partitions you can split your tables into parts based on some columns.
To improve performance and make tables easier to manage, Hive tables are almost
always partitioned.

Creating a partitioned table:

```sql
select count(*) from tpcds.customer where c_birth_month=2;

create table c2(c_customer_sk bigint) partitioned by (c_birth_month int);

select * from c2;

describe c2;
```

Inserting into a partitioned table:

```sql
insert into table c2 partition (c_birth_month=1) values (111), (222), (333);
insert into table c2 partition (c_birth_month=1) values (1), (2);
insert into table c2 partition (c_birth_month=2) values (444), (555);

select * from c2;
```

Now load data to this table from the TPCDS table:

```sql
insert overwrite table c2 PARTITION (c_birth_month=1) select c_customer_sk from tpcds.customer where c_birth_month=1;
insert into table c2 PARTITION (c_birth_month=2) select c_customer_sk from c1 where c_birth_month=2;
insert into table c2 PARTITION (c_birth_month=3) select c_customer_sk from c1 where c_birth_month=3;

insert overwrite table c2 PARTITION (c_birth_month) select c_customer_sk,c_birth_month from tpcds.customer;

select count(*) from c2 where c_birth_month=8;
```

# Metadata

Let's take a look at what do we know about a table:

```
show databases;

use tpcds;

show tables;

describe customer;

describe extended customer;

describe formatted customer;

show create table b1;
```

# Bucketing

Divide data into a fixed number of buckets.

```
create table tb10(id int) clustered by (id) into 10 buckets;  

insert into tb10 values (1), (5);
insert into tb10 values (15), (6);
insert into tb10 values (15);
insert into tb10 values (10);

select * from tb10;
```

This can be combined with partitioning as well.

```

```

# ORC

# ACID

# Police

# Exercise

# Explain, optimization

# Misc

## Skews

```
select count(*) c, c_first_name from customer group by c_first_name order by c desc limit 20;

create table cskew(c_customer_sk bigint, c_first_name string) skewed by (c_first_name) on ('', 'James', 'John', 'Robert', 'Michael', 'William', 'David', 'Richard', 'Charles', 'Joseph') stored as orc;

insert into table cskew select c_customer_sk, c_first_name from customer;

select count(*) from cskew where c_first_name='';
select count(*) from cskew where c_first_name='Robert';
select count(*) from cskew where c_first_name='Donald';
```

## Json, xml

```
select get_json_object('{"a":123, "b": [1,"x", null]}', '$.b[1]');

select xpath ('<a><b id="1"><c/></b><b id="2"><c/></b></a>','/descendant::c/ancestor::b/@id');
```

## Lateral view

```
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
```

## Tez

```
set hive.execution.engine=mr;
set hive.execution.engine=tez;

select count(*), c_birth_month from customer group by c_birth_month;
explain select count(*),c_birth_month from customer group by c_birth_month;
select count(*) from customer where c_birth_month = 6;
explain select count(*) from customer where c_birth_month = 6;

```

## Vectorization

```
set hive.vectorized.execution.enabled = true;
set hive.vectorized.execution.reduce.enabled = true;

set hive.vectorized.execution.enabled = false;
set hive.vectorized.execution.reduce.enabled = false;

drop table tx;
create table tx as select (x+100)/(x-100)*x*(x+23) / ((x -1) /100) / (x-1234) from (select c_customer_sk x from customer) t;
```


## Analytical functions

```
select t.sk, c.c_first_name, t.c_birth_month from (select c_birth_month, max(c_customer_sk) sk from customer group by c_birth_month) t left outer join customer c on t.sk = c.c_customer_sk;
-- it is nulpointerexception, (related to https://issues.apache.org/jira/browse/HIVE-15904 ?)
select t.sk, c.c_first_name, t.c_birth_month from (select c_birth_month, max(c_customer_sk) sk from customer group by c_birth_month) t inner join customer c on t.sk = c.c_customer_sk;

-- TODO debug, repro with small data, repro with ptest

-- rewritten query, using windowin (analitical funtctions)

select * , rank() over (partition by c_birth_month order by c_customer_sk desc) as rank from customer limit 10;
select * from (select c_first_name, c_birth_month, c_customer_sk , rank() over (partition by c_birth_month order by c_customer_sk desc) as rank from customer) ranked where ranked.rank =1
```
