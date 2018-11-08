# **** Initial commands for PSQL. ****

\dt show user table 
\l check the database 
\c testdb; to connect database 
select * from users where id=1;

### =========create user========================================

$ psql -U testuser testdb

### ========List of users and DB =====================================
farbodaprin=#  \list 

### ========Connect username farbodaprin to salmondb database==========

farbodaprin=#   \c salmondb;

### =========select * from users where id=1;===========================

select * from users where id=1;


### ======Delete / drop database ======================================

drop database folan;

If says cannot do first then drop;
alter database folan is_template false;

### ====================================================================
SELECT * from workflow where id =(SELECT max(id) from workflow);

### ====================================================================

pg_dump --data-only -t workflow -d workbench >workfolw.dump


### ====================================================================
