## About
* Using .sql or .db file extensions does not matter
* Use the 'sqlite3' command in terminal to open the program to read .sql/.db files
* The basic SQL command structure is as follows: SELECT (what you need) FROM (table) OTHER CONDITIONAL COMMAND (conditions)
* Built in commands should be upcase to follow popular conventions
* End all commands with ';' - similar to 'end' in Ruby
* Takes basic arithmetic and boolean commands

### Metacommands
* `.help `for a list of commands to use
* `.exit` or cmd+d to exit sqlite3
* `.headers on` to show column headers in output
* `.mode column` to add in a little padding and auto alignment to make the columns easier to read
* any command prefixed by `.` is a metacommand
* `* `is a wildcard used to grab all columns in a table

## Basic conditions and syntax to know
* `columns` For when you want the results to be the full column
* `count()` For when you want the results to be the count of a parameter. The parameter goes between the parentheses.
* `sum()` For when you want the results to show the sum of the parameter. The parameter goes between he parantheses.
* `LIMIT #` Limit the results by a defined number.
* `OFFSET #` Offset the results by a defined number.
* `WHERE insert condition here` Use this command to give a condition.
* `ORDER BY condition ASC/DESC` Use to order by a condition and select either ascending or descending order.
* `ORDER BY RANDOM() LIMIT #` Use to get a random result based on the parameter.
* `LIKE specific of what you need to find` Use `LIKE` to obtain results that may not be exact matches to what you're seeking.
* `%` The percent symbol is used here similar to a wildcard where it will search for things that precede or follows it, depending on placement.
* `...>` Breaks the command onto a new line for readability.

## Basic commands
* `SELECT * FROM table WHERE condition;` Basic selection command structure 
* `SELECT * FROM table VALUES (null, 'x', 'y', 'z');` To filter table to meet certain specific values. Use as a check after inserting new information.
* `SELECT * FROM table1 JOIN table2 ON table2.column = table1.column ANY ADDITIONAL CONDITIONS;` Basic join command structure
* `UPDATE table SET condition WHERE condition;` To update a certain value in a table.
* `INSERT INTO table VALUES (null, 'x', 'y', 'z');` To insert specified values into a table.
* `INSERT INTO ('A', 'B')VALUES('a', 'b');` Structure to insert values into multiple tables.
* `DELETE FROM table WHERE condition;` To delete values
* `.schema table` Returns components of tables.