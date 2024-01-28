### Installation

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