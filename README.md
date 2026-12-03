# Database Query Optimization Application

## Project Overview

The Database Query Optimization Application is a Java-based application developed to study and compare SQL query performance using different database optimization techniques. The project focuses on identifying how query structure, indexing, and database size affect query execution time and overall performance.

The application allows users to select different dataset sizes and execute optimized and unoptimized SQL queries against a MySQL database. Execution times are recorded and compared to evaluate the effectiveness of various optimization techniques.

## Objectives

- Analyze SQL query performance across different database sizes.
- Compare optimized and unoptimized SQL queries.
- Evaluate the impact of database indexing on query execution time.
- Compare SQL subqueries and JOIN operations.
- Identify optimization techniques that improve database performance.
- Understand how query execution changes as the amount of data increases.

## Technologies Used

| Technology | Purpose |
|---|---|
| Java | Application development |
| Java Swing | Graphical user interface |
| NetBeans IDE | Development environment |
| MySQL | Database management |
| JDBC | Java-to-MySQL connectivity |
| SQL | Query execution and optimization |
| Microsoft Excel / Google Sheets | Performance analysis and visualization |

## Database Structure

The project uses a relational database consisting of four primary tables:

- **Students:** Stores student information.
- **Departments:** Stores department information.
- **Courses:** Stores course information.
- **Enrollments:** Stores student course enrollment records.

The student dataset is tested at three different sizes:

- 10,000 records
- 50,000 records
- 100,000 records

These dataset sizes allow performance comparisons as the amount of stored data increases.

## Query Optimization Techniques

The application evaluates several SQL optimization techniques:

1. **Subquery vs. JOIN:** Compares the performance of nested queries against JOIN operations.
2. **SELECT * vs. Specific Columns:** Evaluates the impact of retrieving all columns versus only the required columns.
3. **Indexed vs. Non-Indexed Searches:** Measures how database indexes affect search performance.
4. **IN Subquery vs. JOIN:** Compares two approaches to retrieving related records.
5. **Aggregation Subquery vs. GROUP BY:** Evaluates different approaches to data aggregation.
6. **Query Filtering:** Examines how filtering and query structure affect execution time.

## Application Features

- Graphical user interface built with Java Swing.
- Dataset size selection.
- SQL query execution through JDBC.
- Optimized and unoptimized query comparisons.
- Query execution time measurements.
- Performance testing across multiple dataset sizes.
- Results collection for further analysis.

## How It Works

1. Launch the Java application.
2. Select a dataset size (10,000, 50,000, or 100,000 records).
3. Select the query optimization technique to evaluate.
4. Execute the selected SQL queries.
5. Record the execution times.
6. Compare optimized and unoptimized query performance.
7. Analyze the collected results to identify performance improvements.

## Performance Measurement

Query execution time is measured in milliseconds using Java's `System.nanoTime()` method.

The application calculates execution time using the following formula:

```java
long startTime = System.nanoTime();

// Execute SQL query

long endTime = System.nanoTime();

double executionTime = (endTime - startTime) / 1000000.0;
```

This allows the application to measure and compare the execution time of different SQL queries.

## Research Questions

This project explores the following research questions:

- How does database size affect SQL query execution time?
- How much does indexing improve query performance?
- Do JOIN operations perform better than subqueries?
- Which SQL optimization techniques provide the greatest performance improvements?
- How do optimized and unoptimized queries compare in execution plans and response times?

## Project Purpose

The purpose of this project is to demonstrate the importance of SQL query optimization in database management. By testing different query structures and optimization techniques, this application provides insight into how developers and database administrators can improve database efficiency, reduce query execution time, and manage larger datasets more effectively.

## Author

**Montrell Spears**

Computer Science | Database Systems | SQL Optimization
