## Installation

**Alert**: 
_Always check the official and latest installation requirements here: https://www.postgresql.org/_
_Ensure you have Homebrew installed: https://brew.sh/_

**MacOS**

Update Homebrew
`brew update`

Install PostgreSQL
`brew install postgresql`

Check the installed version
`postgresql --version`

Check if it is running
`pg_isready`

Jump into PostgreSQL prompt
`psql`

Check database connection from the PostgreSQL prompt
`\conninfo`


**TROUBLESHOOTING**

**psql: error: connection to server on socket "/tmp/.s.PGSQL.5432" failed: FATAL: database "myname" does not exist**

Sometimes you get this error after you execute `psql`. To solve this, follow these Stack Exchange solutions: 

(1) https://stackoverflow.com/a/71954046

`brew install postgresql`\
`createdb`\
`psql`

You will now be on the PostgreSQL prompt.

(b) https://stackoverflow.com/a/74769005

In the Terminal (not postgreSQL prompt), execute:
`psql -d your_database_name`

**OTHER HELPFUL COMMANDS**

See a list of psql commands: `psql --help`\
To quit PostgreSQL, type: `exit`, or `quit` or `\q`


***

## Database creation

Jump into your PostgreSQL prompt using `psql`

Create a database\
`CREATE DATABASE coder_first_db;`

_coder_first_db is an example database_

Check if the database is created:\
`\l`

You should see your new database name on top of the list on the output.\

Connect to a specific database:\
`\c coder_first_db`

***

## Table creation

_Alert: Ensure you are connected to the database in question first as per the last step above._

**Create the main table**

`coder_first_db=# CREATE TABLE DEPARTMENTS (`\
`coder_first_db(# dept_id integer PRIMARY KEY,`\
`coder_first_db(# dept_name text NOT NULL);`

**Note**: _The initial or main table doesn't have a foreign key as best practice._

Check the newly created table:\
`\d DEPARTMENTS`

**Create another table with other constraints and referencing a primary key**

`coder_first_db=# CREATE TABLE EMPLOYEES(`\
`coder_first_db(# employee_id integer PRIMARY KEY,`\
`coder_first_db(# first_name text NOT NULL,`\
`coder_first_db(# last_name text NOT NULL,`\
`coder_first_db(# dob date,`\
`coder_first_db(# department_id integer NOT NULL,`\
`coder_first_db(# FOREIGN KEY (department_id) REFERENCES DEPARTMENTS(dept_id));`

Tip: To add a default value to a specific value, add "DEFAULT" as the constraint:\
`job_title text DEFAULT 'Software Engineer'`\
This ensures everyone's job title as Software Engineer.

**Create another table showing more constraints and referencing more than 1 primary keys**

`CREATE TABLE HOUR_ASSIGNMENTS(`\
`hour_assignment_id serial PRIMARY KEY,`\
`project_id integer NOT NULL,`\
`employee_id integer NOT NULL,`\
`hours decimal (6,2) NOT NULL CHECK (hours > 0),`\
`FOREIGN KEY(project_id) REFERENCES PROJECTS(proj_id) ON DELETE CASCADE,`\
`FOREIGN KEY(employee_id) REFERENCES EMPLOYEES(emp_id) ON DELETE CASCADE);`

Let's break down each line of the above SQL statement:

1. `CREATE TABLE HOUR_ASSIGNMENTS(`:
   - This begins the creation of a new table named `HOUR_ASSIGNMENTS`.

2. `hour_assignment_id serial PRIMARY KEY,`:
   - This defines a column named `hour_assignment_id` as the primary key for the table. The `serial` data type is typically used for auto-incrementing integer columns in PostgreSQL databases, meaning each new row inserted into the table will automatically generate a unique value for this column.

3. `project_id integer NOT NULL,`:
   - This defines a column named `project_id` as an integer type, which cannot contain NULL values.

4. `employee_id integer NOT NULL,`:
   - This defines a column named `employee_id` as an integer type, which cannot contain NULL values.

5. `hours decimal (6,2) NOT NULL CHECK (hours > 0),`:
   - This defines a column named `hours` as a decimal type with a precision of 6 digits and a scale of 2 (allowing for values with up to 4 digits before the decimal point and 2 digits after). The `NOT NULL` constraint ensures that this column cannot contain NULL values. The `CHECK` constraint ensures that the value of `hours` must be greater than 0.

6. `FOREIGN KEY(project_id) REFERENCES PROJECTS(proj_id) ON DELETE CASCADE,`:
   - This creates a foreign key constraint on the `project_id` column, referencing the `proj_id` column in the `PROJECTS` table. The `ON DELETE CASCADE` option specifies that if a row in the `PROJECTS` table is deleted, all corresponding rows in the `HOUR_ASSIGNMENTS` table with matching `project_id` values will also be deleted.

7. `FOREIGN KEY(employee_id) REFERENCES EMPLOYEES(emp_id) ON DELETE CASCADE);`:
   - This creates a foreign key constraint on the `employee_id` column, referencing the `emp_id` column in the `EMPLOYEES` table. 
   - Similarly, the `ON DELETE CASCADE` option specifies that if a row in the `EMPLOYEES` table is deleted, all corresponding rows in the `HOUR_ASSIGNMENTS` table with matching `employee_id` values will also be deleted.

***

## Alter Table

**Add a new column**

`ALTER TABLE HOUR_ASSIGNMENTS`\
`ADD COLUMN hour_breaks decimal (4,6) NOT NULL CHECK (hour_breaks > 0);`

In the above, we are firstly accessing the table "Hour_Assignments" we previously created, then adding a new column, "hour_breaks", and specifying various constraints for it.

To check the new column entry, execute `\d HOUR_ASSIGNMENTS`.\

**Remove a column**

`ALTER TABLE HOUR_ASSIGNMENTS`\
`DROP COLUMN hour_breaks;`

**Rename a column**

`ALTER TABLE HOUR_ASSIGNMENTS`\
`RENAME COLUMN hours`\
`TO hours_worked;`

**Delete a table**

`DROP TABLE HOUR_ASSIGNMENTS`

***

**View options**

To see the list of tables in a database: `\dt`\
To see a table in a database: `\d table_name`\
To see all the tables in the system: `\l`
