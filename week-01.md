# Week 01 (01 Dec - 07 Dec 2026)

## SQL Bolt Part 1 (Lessons 1-4)

### Lesson 1: SELECT queries 101

#### Core Concepts

- **Query definition:** A `SELECT` statement declares what data to retrieve, which table to read from, and optionally how to transform it before returning results.
- **Table mental model:**
  - **Table** = entity type (e.g., `Dogs`)
  - **Row** = a specific instance of that entity (e.g., a pug or beagle)
  - **Column** = a shared attribute/property across instances (e.g., fur color, tail length)
- **Output shape:** Returns a two-dimensional result set of matching rows and requested columns.

#### Essential Syntax

- **Select specific columns:** Returns all rows, restricted to the listed columns.

```sql
SELECT column, another_column, ...
FROM mytable;
```

- **Select all columns (`*`):** Shorthand to pull every column and row at once. Useful for quick table inspection.

```sql
SELECT *
FROM mytable;
```

#### Summary

`SELECT` and `FROM` form the baseline for reading relational data: name specific columns to narrow the output, or use `*` to inspect the full table at once.

---

### Lesson 2: Queries with constraints (Pt. 1)

#### Why Filter Rows (WHERE)

- **Scale and performance:** Scanning hundreds of millions of rows without filters is slow or impractical. `WHERE` evaluates row-by-row conditions before returning results.
- **Efficiency gain:** Returning fewer rows reduces data transfer and speeds up query execution.
- **Combining conditions:** Chain multiple predicates using `AND` (all conditions true) or `OR` (at least one condition true).

#### Syntax

```sql
SELECT column, another_column, ...
FROM mytable
WHERE condition
    AND/OR another_condition
    AND/OR ...;
```

#### Numerical Filter Operators

| Operator | Condition | SQL Example |
| :---- | :---- | :---- |
| `=`, `!=`, `<`, `<=`, `>`, `>=` | Standard numerical comparisons | `col_name != 4` |
| `BETWEEN ... AND ...` | Inclusive value range | `col_name BETWEEN 1.5 AND 10.5` |
| `NOT BETWEEN ... AND ...` | Outside inclusive value range | `col_name NOT BETWEEN 1 AND 10` |
| `IN (...)` | Matches any value in a list | `col_name IN (2, 4, 6)` |
| `NOT IN (...)` | Matches no value in a list | `col_name NOT IN (1, 3, 5)` |

#### Convention Tip

SQL keywords (`SELECT`, `FROM`, `WHERE`, `AND`, `OR`) are case-insensitive in execution, but capitalizing them by convention separates keywords from table and column names for readability.

#### Summary

The `WHERE` clause filters rows against numerical comparisons, inclusive ranges (`BETWEEN`), or membership lists (`IN`) joined by `AND`/`OR`, improving both clarity and query speed on large tables.

---

### Lesson 3: Queries with constraints (Pt. 2)

#### Text Operators in WHERE

| Operator | Condition | Example |
| :---- | :---- | :---- |
| `=` | Case-sensitive exact match | `col_name = "abc"` |
| `!=` or `<>` | Case-sensitive exact inequality | `col_name != "abcd"` |
| `LIKE` | Case-insensitive exact match (or pattern match with wildcards) | `col_name LIKE "ABC"` |
| `NOT LIKE` | Case-insensitive exact non-match (or negated wildcard match) | `col_name NOT LIKE "ABCD"` |
| `%` | Wildcard for zero or more characters (`LIKE` / `NOT LIKE` only) | `col_name LIKE "%AT%"` (matches "AT", "ATTIC", "CAT", "BATS") |
| `_` | Wildcard for exactly one character (`LIKE` / `NOT LIKE` only) | `col_name LIKE "AN_"` (matches "AND", not "AN") |
| `IN (...)` | Matches any string in a list | `col_name IN ("A", "B", "C")` |
| `NOT IN (...)` | Matches no string in a list | `col_name NOT IN ("D", "E", "F")` |

#### Practical Notes

- **Quote string literals:** Wrap text values in quotes so the SQL parser distinguishes string data from keywords or identifiers.
- **Engine caveat on case sensitivity:** Behavior of `=` and `LIKE` varies by SQL dialect and collation settings. For example, in SQLite `=` is case-sensitive by default while `LIKE` is case-insensitive for ASCII characters. Postgres uses `ILIKE` for case-insensitive matching.
- **Full-text search boundary:** Basic `LIKE` patterns work for straightforward filters, but heavy full-text search, ranking, and multi-language features belong in dedicated search engines like Apache Lucene or Sphinx.

#### Summary

Filtering text columns in `WHERE` relies on exact or list checks (`=`, `!=`/`<>`, `IN`, `NOT IN`) and wildcard matching (`%` for zero or more characters, `_` for one character) with `LIKE` and `NOT LIKE`, while dedicated search tools handle complex full-text workloads.

---

### Lesson 4: Filtering and sorting query results

#### Deduplicating Output (`DISTINCT`)

- **Purpose:** Removes duplicate rows from query results (for example, listing distinct release years when multiple movies share a year).
- **Scope note:** `DISTINCT` removes duplicate rows across the selected result set. Grouping by specific columns comes later with `GROUP BY`.

```sql
SELECT DISTINCT column, another_column, ...
FROM mytable
WHERE condition(s);
```

#### Sorting Output (`ORDER BY`)

- **Purpose:** Sorts rows alpha-numerically by a specified column, because real tables rarely store rows in a predictable order.
- **Direction:** Specify `ASC` (ascending, default) or `DESC` (descending). International text sorting may depend on database collation settings.

```sql
SELECT column, another_column, ...
FROM mytable
WHERE condition(s)
ORDER BY column ASC/DESC;
```

#### Paging and Subsets (`LIMIT` and `OFFSET`)

- **`LIMIT`:** Caps the number of rows returned.
- **`OFFSET`:** Sets how many rows to skip before starting the returned subset (useful for pagination, such as moving across feed pages).
- **Execution timing:** Applied after filtering and sorting. `LIMIT` and `OFFSET` sit near the end of query evaluation, covered in full in Lesson 12 on order of execution.

```sql
SELECT column, another_column, ...
FROM mytable
WHERE condition(s)
ORDER BY column ASC/DESC
LIMIT num_limit OFFSET num_offset;
```

#### Summary

`DISTINCT` deduplicates returned rows, `ORDER BY` sorts them in `ASC` or `DESC` order, and `LIMIT` with `OFFSET` restricts the result set to a specific window or page after filtering and sorting.




---

## SQL Bolt Part 2 (Lessons 5-8)

### Lesson 5: SQL Review: Simple SELECT queries

#### Full Single-Table Query Template

Combines every clause from Lessons 1-4 in standard order:

```sql
SELECT column, another_column, ...
FROM mytable
WHERE condition(s)
ORDER BY column ASC/DESC
LIMIT num_limit OFFSET num_offset;
```

#### Dataset and Geospatial Reference (`North_american_cities`)

- **Schema:** `City`, `Country`, `Population`, `Latitude`, `Longitude`
- **Coordinate convention:** Positive latitude = northern hemisphere. Negative longitude = western hemisphere. So all cities in this North American table have positive `Latitude` and negative `Longitude`.
  - North to South: `ORDER BY Latitude DESC` (higher latitude = further north)
  - West to East: `ORDER BY Longitude ASC` (more negative longitude = further west)

#### Reference Solutions (Review 1 Tasks)

**1. List all the Canadian cities and their populations**

```sql
SELECT City, Population
FROM North_american_cities
WHERE Country = "Canada";
```

**2. Order all the cities in the United States by their latitude from north to south**

```sql
SELECT City, Latitude
FROM North_american_cities
WHERE Country = "United States"
ORDER BY Latitude DESC;
```

**3. List all the cities west of Chicago, ordered from west to east**

Chicago's longitude in the table is `-87.629798`, so west of Chicago means `< -87.629798`.

```sql
SELECT City, Longitude
FROM North_american_cities
WHERE Longitude < -87.629798
ORDER BY Longitude ASC;
```

**4. List the two largest cities in Mexico (by population)**

```sql
SELECT City, Population
FROM North_american_cities
WHERE Country = "Mexico"
ORDER BY Population DESC
LIMIT 2;
```

**5. List the third and fourth largest cities (by population) in the United States and their population**

```sql
SELECT City, Population
FROM North_american_cities
WHERE Country = "United States"
ORDER BY Population DESC
LIMIT 2 OFFSET 2;
```

#### Summary

Review 1 consolidates single-table querying, combining `WHERE` filters, directional sorting on numeric/coordinate columns (`ORDER BY`), and pagination (`LIMIT` + `OFFSET`), before moving to multi-table `JOIN`s in Lesson 6.


---

### Lesson 6: Multi-table queries with JOINs

#### Database Normalization

- **Purpose:** Splits entity data across separate, non-overlapping tables to cut down on duplicate data and let different parts of the data grow independently (such as engine types evolving separately from car models).
- **Trade-off:** Queries require combining data from multiple tables, which adds complexity and can create performance overhead across large datasets.

#### Keys and `INNER JOIN`

- **Primary keys:** Uniquely identify each entity record across the database. Commonly an auto-incrementing integer for storage efficiency, though unique strings or hashes also work.
- **How `INNER JOIN` works:** Matches rows between two tables where the join condition (`ON`) evaluates to equal keys, producing combined rows before filtering (`WHERE`), sorting (`ORDER BY`), and paging (`LIMIT`/`OFFSET`) are applied.
- **Naming convention:** `JOIN` and `INNER JOIN` behave identically, but writing `INNER JOIN` explicitly makes queries clearer once outer/other join types are introduced.

#### Syntax

```sql
SELECT column, another_table_column, ...
FROM mytable
INNER JOIN another_table
    ON mytable.id = another_table.id
WHERE condition(s)
ORDER BY column, ... ASC/DESC
LIMIT num_limit OFFSET num_offset;
```

#### Summary

Normalization organizes related data into separate tables linked by unique keys, and `INNER JOIN` reconnects matching rows across tables using an `ON` condition before standard query clauses filter and shape the final output.
