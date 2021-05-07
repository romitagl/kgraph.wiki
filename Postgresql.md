# Postgresql 

## Debugging commands

```bash
# login using the postgres user
psql -U postgres
psql -U postgres -p $PG_PORT -h $PG_HOST

# display commands help
postgres-# \?

# display user roles
postgres=# \du
postgres=# SELECT usename AS role_name FROM pg_catalog.pg_user;

# show Postgres configuration file named pg_hba.conf 
postgres=# show hba_file;
# reload the configuration file while Postgres is running
postgres=# SELECT pg_reload_conf();

# list databases
postgres=# \l+
# connect to a database
postgres=# \c database_name
# list schemas
postgres-# \dn+
# list current schema
postgres=# SHOW search_path;
# set a schema
postgres=# SET search_path TO target_schema;
# display tables:
postgres=# \dt
# if want to see schema tables
postgres=# \dt+
# display columns of a table
postgres=# \d+ table_name
# select first row from a table
postgres=# SELECT * FROM table_name LIMIT 1;
# count the records in a table
postgres=# SELECT COUNT(*) FROM table_name;
# select last row from a table (row count -1)
postgres=# SELECT * FROM table_name OFFSET row_number ROWS;

# Stop
pg_ctl stop

# Start
pg_ctl start
```