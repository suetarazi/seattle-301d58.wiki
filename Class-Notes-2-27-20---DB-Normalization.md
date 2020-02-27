# Database Normalization

## https://www.essentialsql.com/get-ready-to-learn-sql-database-normalization-explained-in-simple-english/

- Database normalization = is a process used to organize a database into tables and columns
- Goal: limit each table to one purpose
- Can link tables together using JOIN and FOREIGN KEY
- # reasons to normalize data: 
1. minimize duplicate data
1. minimize modificaiton issues
1. simplify queries

There are 3 forms of normalization defined as follows per the article:
- First Normal Form – The information is stored in a relational table with each column containing atomic values. There are no repeating groups of columns.
- Second Normal Form – The table is in first normal form and all the columns depend on the table’s primary key.
- Third Normal Form – the table is in second normal form and all of its columns are not transitively dependent on the primary key