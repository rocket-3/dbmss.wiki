## init
Create a new DBD repository in the current working directory with necessary values set to default.

> Usage: `dbd init <no args>` 

> Example: <br>
>   `cd path/to/my/working/dir` <br>
>   `dbd init`

## link 
Add new database credentials (then stated as `server`) in 'servers' section of current working directory `DBD.yaml`

Note: We use [JDBC url](https://docs.oracle.com/cd/E17952_01/connector-j-8.0-en/connector-j-reference-jdbc-url-format.html).

> Usage: `dbd link <new server name> <jdbc:url> <user> <pass>` <br>

> Example: <br>
>   `dbd init` <br>
>   `dbd link dev jdbc:mysql://host1:33060/sakila username password`

## initof
Create a new DBD repository in the current working directory with objects description of given database credentials

Note: It also fetches all tables data in separate files, which may take time

Note: The credentials are saved in 'servers' section with `origin` default name

> Usage: `dbd initof <jdbc:url> <user> <pass>` <br>

> Example: <br>
>   `cd path/to/my/working/dir` <br>
>   `dbd initof jdbc:mysql://host1:33060/sakila username password`

## merge
Update objects descriptions of DBD in current working directory from database with given name.

Note: Only that objects descriptions are taken, which are already mentioned in current DBD
> Usage: `dbd merge <server name>` <br>

> Example: <br>
>   `cd path/to/my/working/dir` <br>
>   `dbd initof jdbc:mysql://host1:33060/sakila username password` <br>
>   `dbd merge origin`

## add
Add or update objects in current DBD with objects, taken from given server and which types and names matches given regexes.

> Usage: `dbd add <server name> <type regex> <name regex>` <br>

> Example: <br>
>   `dbd add origin "table|schema" "public\.*.*"`

So it takes schema `public` and all table objects, which name starts from `public.`


## addgraph
The same as `dbd add`, but it also takes objects which depends on added in current DBD and which added depends on in database.

> Usage: `dbd addgraph <server name> <type regex> <name regex>` <br>

> Example: <br>
>   `dbd addgraph origin "table|schema" "public|.*dependant"`

Imagine we have `main` and `dependant` tables in `public` schemas, also `FK_dependant_to_main` FK constraint, so this will add both tables.

## snapshot 
Take snapshot of server specified in separate folder. The folder will be named according to snapshot timestamp.

The operational data flag means if we take also the data of tables, just like `initof` command

> Usage: `dbd snapshot <server name> <with operational data: true/false>` <br>

> Example: <br>
>   `dbd snapshot origin false`

## migration

Generates `migration.sql` file in current working directory, which would be able to migrate current state of server specified to current DBD state (which is the next state)

Note: the generated `migration.sql` may be unfinished by contract. If it is, the file contains <FIX NEEDED> marks.

> Usage: `dbd migration <server name>` <br>

> Example: <br>
>   `dbd migration dev`

## migration-files 

Same as `migration` command, but needs no internet or database connection. It needs two DBD files of current and next states, also migration config file path (which is transient in `migration` command), also without a connection you need to specify DBMS type explicitly. 

> Usage: `dbd migration-files <POSTGRES|MYSQL|MSSQL|ORACLE> <config file> <DBD from> <DBD next>` <br>

> Example: <br>
>   `dbd migration-files POSTGRES config.yaml from.yaml to.yaml`

## verify

Checks `migration.sql` file in current working directory for having some <FIXME> marks and shows them.
In console version it returns error code `1` if there are such lines. <br>
GUI version have feature to edit blocks with those line.

> Usage: `dbd verify <type: gui|console>` <br>

> Example: <br>
>   `dbd verify gui`
>   `dbd verify console`

## verify

Checks `migration.sql` file in current working directory for having some <FIX NEEDED> marks and shows them.
In console version it returns error code `1` if there are such lines. <br>
GUI version have feature to edit blocks with those line.

> Usage: `dbd verify <type: gui|console>` <br>

> Example: <br>
>   `dbd verify gui`
>   `dbd verify console`

## compare

Compares current DBD over DBD, generated of given database as server name and shows the result in GUI.
> Usage: `dbd compare <server name>` <br>

> Example: <br>
>   `dbd compare origin`


## apply

Applies `migration.sql` in current working directory over given database as server name.

Note: it uses `dbd verify console` first and fails with exit code `1` if previous command has non-zero exit code.
> Usage: `dbd apply <server name>` <br>

> Example: <br>
>   `dbd apply origin`
