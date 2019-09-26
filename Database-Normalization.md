https://www.essentialsql.com/get-ready-to-learn-sql-database-normalization-explained-in-simple-english/

# Database Normalization
## What is it?
Database normalization is a process used to organize a database into tables and columns.  

The idea is that a table should be about a specific topic and that and only supporting topics included. By limiting a table to one purpose you reduce the number of duplicate data contained within your database. This eliminates some issues stemming from database modifications.

There are **three** normal forms most databases adhere to using.  

## Reasons for Database Normalization
There are three main reasons to normalize a database.
1. Minimize duplicate data
2. Minimize or avoid data modification issues
3. Simplify queries

## Data Duplication and Modification Anomalies
There are three modification anomalies that can occur:
1. Insert Anomaly - There are facts we cannot record until we know information for the entire row.
2. Update Anomaly - The same information in several rows
3. Deletion Anomaly - Deletion of a row causes removal of more than one set of facts

## Definition of Database Normalization
There are three common forms of database normalization:
1. First Normal Form – The information is stored in a relational table with each column containing atomic values. There are no repeating groups of columns.
2. Second Normal Form – The table is in first normal form and all the columns depend on the table’s primary key.
3. Third Normal Form – the table is in second normal form and all of its columns are not transitively dependent on the primary key

The forms are progressive, meaning that to qualify for 3rd normal form a table must first satisfy the rules for 2nd normal form, and 2nd normal form must adhere to those for 1st normal form.
