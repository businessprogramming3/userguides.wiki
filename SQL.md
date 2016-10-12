# What is SQL?

SQL (Structured Query Language) is a special-purpose programming language designed for managing data held in a relational database management system (RDBMS), or for stream processing in a relational data stream management system (RDSMS). It is a powerful language that allows users to easily retrieve and edit databases.

# Database

To properly utilize SQL you must first have a database to work with. This is accomplished by first creating one.

> CREATE DATABASE PremierLeague
> USE PremierLeague

> CREATE TABLE PremierLeagueTable(

> Team varChar(16) NOT NULL,
> Points int NOT NULL,
> Rank int NOT NULL,
> Wins int NOT NULL,
> Draws int NOT NULL,
> Losses int NOT NULL

> );

# Queries

The most commonly performed operation in SQL is a query. Queries will typically begin with a SELECT statement which retrieves data from one or more tables or expressions. There are also non-standard variations of the SELECT command such as SELECT INTO. 

## Clauses
Queries also often consist of clauses such as:

* The FROM clause, which indicates the table(s) to retrieve data from. The FROM clause can include optional JOIN subclauses to specify the rules for joining tables.
* The WHERE clause includes a comparison predicate, which restricts the rows returned by the query. The WHERE clause eliminates all rows from the result set where the comparison predicate does not evaluate to True.
* The GROUP BY clause projects rows having common values into a smaller set of rows. GROUP BY is often used in conjunction with SQL aggregation functions or to eliminate duplicate rows from a result set. The WHERE clause is applied before the GROUP BY clause.
* The HAVING clause includes a predicate used to filter rows resulting from the GROUP BY clause. Because it acts on the results of the GROUP BY clause, aggregation functions can be used in the HAVING clause predicate.
* The ORDER BY clause identifies which column[s] to use to sort the resulting data, and in which direction to sort them (ascending or descending). Without an ORDER BY clause, the order of rows returned by an SQL query is undefined.
* The DISTINCT keyword[20] eliminates duplicate data.[21]

## Examples

Some Typical Queries might look like:

> SELECT *
>   FROM PremierLeagueTable
>   WHERE Rank < 18
>   ORDER BY Points