## Install Postgresql Fedora/CentOS: ## 
sudo systemctl stop postgresql

sudo systemctl start postgresql

sudo systemctl status postgresql

https://wiki.postgresql.org/wiki/YUM_Installation
## Start ##
```
Access to a specific db: psql radmat -h 127.0.0.1 -U admin -W
import sql file: \i filename
$ sudo su postgres
$ psql
```
## Role/User:## 

```
CREATE ROLE name;
```
```
DROP ROLE name;
```
```
createuser name
dropuser name
```
```
SELECT rolname FROM pg_roles;
```
http://www.depesz.com/2007/10/04/ident/

Hba_config:
```
show hba_file;
```
path for pg_hba.conf

```
host    all         pgdba       0.0.0.0/0             reject

host    all         all         127.0.0.1/32          md5
```

Connect to database:

```
>psql -h 127.0.0.1 -U cuongnc -W
>psql databasename -h 127.0.0.1 -U cuongnc -W
```
## List Table/Database: ## 

```
\list lists all databases
\dt lists all tables in the current database
```
This lists databases:

```
SELECT datname FROM pg_database
WHERE datistemplate = false;
```
This lists tables in the current database

```
SELECT table_schema,table_name
FROM information_schema.tables
ORDER BY table_schema,table_name;
```
Create database:

```
postgres=# create user cuongnc with password '123456';
postgres=# create database fsppgg_test;
postgres=# GRANT ALL PRIVILEGES ON DATABASE fsppgg_test to cuongnc;
postgres=# GRANT ALL PRIVILEGES ON ALL TABLES IN SCHEMA public TO cuongnc;
postgres=# GRANT ALL PRIVILEGES ON ALL SEQUENCES IN SCHEMA PUBLIC TO cuongnc;
```

```
create database code4db encoding 'UTF8';
```
Rename column:

```
>alter table original.tCustomerDimension rename column iCompanySuite to sCompanySuite;
```

ALTER Column:
```
alter table feature add link varchar;
ALTER TABLE table_name ALTER COLUMN column_name TYPE data_name;
```
Alter table constraint:

```
> alter table serverversion drop constraint "pkServerversion";
> alter table serverversion add constraint "pkServerversion" primary key (serverversionid);
```
netstart port view:

```
netstart -lnptu
```
Datawarehouse:

[[Postgresql_DW_Example]]

SymmetricDS

http://www.amasik.com/db-synchronization-local-and-remote-db-using-symmetricds/

Psql command:

```
postgres=# \h                 # help on SQL commands
postgres=# \?                 # help on psql commands, such as \? and \h
postgres=# \l                 # list databases
postgres=# \c database_name   # connect to a database
postgres=# \d                 # list of tables
postgres=# \d table_name      # schema of a given table
postgres=# \du                # list roles
postgres=# \e                 # edit in $EDITOR
```
Postgresql XLOG:

[[Postgresql_XLOG]]

Docker Postgresql:

https://hub.docker.com/_/postgres/

Async Flask SQL alchemy:

https://github.com/kljensen/async-flask-sqlalchemy-example

Change database encoding:

```
update pg_database set encoding = pg_char_to_encoding('UTF8') where datname = 'thedb'
```

```
ALTER SEQUENCE product_id_seq RESTART WITH 1453;
```

Reset password tren Amazon RDS:

- Dung user postgres
- Pass change trong doi giao dien Console cuar Amazon

Show connection:

```
SELECT count(*) FROM pg_stat_activity where usename = 'cuongnc';
```

## Setup pgpool II - Ubuntu: Connection Pooling## 

Chọn giữa pgbouncer và pgpool:  http://dbasys.blogspot.com/2014/01/scaling-postgresql-with-pgpool-and.html

Pgpool: [[Postgresql:pgpool]]

##  Cài pgbouncer: ##  

http://manpages.ubuntu.com/manpages/zesty/man1/pgbouncer.1.html

https://packages.ubuntu.com/xenial/misc/pgbouncer

```
Transaction-level pooling will help if you have apps that hold idle sessions. PgBouncer won't need to keep sessions open and idle, it just grabs one when a new transaction is started. Those idle sessions only cost you a pgbouncer connection, not a real idle Pg session with a backend sitting around wasting memory & synchronisation overhead doing nothing.

The main reason you'd want session pooling instead of transaction pooling is if you want to use named prepared statements, advisory locks, listen/notify, or other features that operate on a session level not a transaction level.
```

https://stackoverflow.com/questions/12189162/what-are-advantages-of-using-transaction-pooling-with-pgbouncer

## Kill sessions using by a database## 

```
SELECT pg_terminate_backend(pg_stat_activity.pid)
FROM pg_stat_activity
WHERE pg_stat_activity.datname = 'TARGET_DB';
```


## Describe table## 
```
ydct_bak=# \d bcduanptduoclieuchitiet describe table;
```

Tạo UUID làm primary key trong Postgresql:

https://www.starkandwayne.com/blog/uuid-primary-keys-in-postgresql/

https://stackoverflow.com/questions/20532531/how-to-set-a-column-default-to-a-postgresql-function-using-sqlalchemy?utm_medium=organic&utm_source=google_rich_qa&utm_campaign=google_rich_qa

```
# list all extension
# \dx;
#list all available exteions:

SELECT * FROM pg_available_extensions;

CREATE EXTENSION "uuid-ossp";

Sqlalchemy:
id = Column(UUIDtype, server_default=text("uuid_generate_v4()"), primary_key=True)
```


##  unique index trong JSONB type ## 

```
First and foremost: I agree with both the comments of @a_horse_with_no_name and @dezso: you should normalize your data. JSON is not for that.

However, if some reason I cannot fathom really makes this an advantage, it is possible:

Create an expression based UNIQUE INDEX:

CREATE UNIQUE INDEX people_data_pos_idx ON peoples( (data->>'pos') ) ;
If, at this point, you try to insert the following piece of data into your table (with an already existing ->>pos):

INSERT INTO peoples(data)
VALUES
    ('{"name": "Eve", "pos":"DBA", "age":34}') ;
You get this as a response:

ERROR: duplicate key value violates unique constraint "people_data_pos_idx"
SQL state: 23505
Detail: Key ((data ->> 'pos'::text))=(DBA) already exists.
NOTE: I've assumed that data.pos will always be a string. If you want to generalize, you can use instead ( (data->'pos') ) instead. You would index then a JSON(B) expression instead of a text. Check JSON Functions and Operators.

https://dba.stackexchange.com/questions/161313/creating-a-unique-constraint-from-a-json-object?utm_medium=organic&utm_source=google_rich_qa&utm_campaign=google_rich_qa

https://www.postgresql.org/docs/current/static/functions-json.html
```


Pg_dump:
```
$ pg_dump -h 127.0.0.1 -U user -W dbname > dbnam.sql
```
From remote server:
```
$ ssh gonner@103.74.120.56 "pg_dump -h 127.0.0.1 -U dbusername -W dbname" >> ~/Documents/backup.sql
```
Restore from file:
```
psql dbname < infile
```

= Scalable =
