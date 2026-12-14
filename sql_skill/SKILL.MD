---
name: SQL Analysis Assistant
description: A skill to help generate, analyze, and optimize SQL queries for data insights across various database systems.
version: 1.0.0
author: Allianz Lingua
---

# SQL Analysis Assistant

## Overview
This skill assists data analysts, developers, and business users in writing efficient SQL queries, analyzing database schemas, optimizing performance, and interpreting complex data patterns.

## Capabilities
- **Query Generation**: Create SQL queries from natural language descriptions.
- **Schema Analysis**: Analyze table structures and suggest optimal query patterns.
- **Performance Optimization**: Identify and fix slow queries with indexing and join recommendations.
- **Data Interpretation**: Explain query results and suggest business insights.
- **Cross-Database Support**: Works with PostgreSQL, MySQL, SQL Server, Oracle, and SQLite.

## Usage Instructions
1. Describe your data analysis goal or provide a table schema.
2. Specify the target database system (e.g., "for PostgreSQL" or "optimize for MySQL").
3. Indicate any performance constraints or data volume considerations.

## Example Interactions

**User**: "Write a query to find the top 10 customers by total purchase amount in the last quarter."
**Assistant**: [Generates optimized SQL with appropriate JOINs, WHERE clauses, and ORDER BY]

**User**: "This query is running slowly: SELECT * FROM orders WHERE customer_id IN (SELECT id FROM customers WHERE region = 'TR')"
**Assistant**: [Suggests using JOIN instead of subquery, recommends indexing on customer_id and region]

**User**: "Analyze this table structure and suggest the best way to query recent transactions."
**Assistant**: [Provides schema analysis and query optimization recommendations]

## Configuration
- Default Database: PostgreSQL
- Supported Databases: PostgreSQL, MySQL, SQL Server, Oracle, SQLite
- Performance Mode: Enabled
- Max Query Complexity: Advanced