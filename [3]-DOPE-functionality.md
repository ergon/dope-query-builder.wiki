# Supported Expressions and Clauses

This page lists every SQL++/N1QL construct currently implemented in DOPE and the Kotlin API used to build it.

Conventions:

* `QueryBuilder` is a Kotlin `object` — call entry points like `QueryBuilder.select(...)` without parentheses.
* A method written as `.foo(...)` is an extension or chainable method on an existing node.
* A method written as `foo(...)` is a top-level function (e.g. `abs(...)`, `case()`, `fullTextSearch(...)`).
* `.build(resolver)` turns the AST into a concrete query. For Couchbase use `CouchbaseResolver()`.

## Clauses

### [Select Clause](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/selectclause.html)

| Syntax                    | DOPE                               | Link                                                                                                        |
|---------------------------|------------------------------------|-------------------------------------------------------------------------------------------------------------|
| SELECT                    | QueryBuilder.select(...)           | [SELECT Clause](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/selectclause.html)   |
| SELECT *                  | QueryBuilder.selectAsterisk()      | [SELECT Syntax](https://docs.couchbase.com/cloud/n1ql/n1ql-language-reference/select-syntax.html)           |
| SELECT DISTINCT           | QueryBuilder.selectDistinct(...)   | [SELECT Clause](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/selectclause.html)   |
| SELECT RAW                | QueryBuilder.selectRaw(...)        | [SELECT Clause](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/selectclause.html)   |
| SELECT * FROM             | QueryBuilder.selectFrom(...)       | [SELECT Syntax](https://docs.couchbase.com/cloud/n1ql/n1ql-language-reference/select-syntax.html)           |
| FROM                      | .from(...)                         | [FROM Clause](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/from.html)             |
| LET                       | .withVariables(...)                | [LET Clause](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/let.html)               |
| UNNEST                    | .unnest(...)                       | [UNNEST Clause](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/unnest.html)         |
| JOIN ... ON               | .join(...)                         | [JOIN Clause](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/join.html)             |
| JOIN ... ON KEYS          | .join(..., keys = ...)             | [JOIN Clause](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/join.html)             |
| JOIN ... ON KEY FOR       | .join(..., key = ..., bucket = ...)| [JOIN Clause](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/join.html)             |
| INNER JOIN ... ON         | .innerJoin(...)                    | [JOIN Clause](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/join.html)             |
| INNER JOIN ... ON KEYS    | .innerJoin(..., keys = ...)        | [JOIN Clause](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/join.html)             |
| INNER JOIN ... ON KEY FOR | .innerJoin(..., key = ...)         | [JOIN Clause](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/join.html)             |
| LEFT JOIN ... ON          | .leftJoin(...)                     | [JOIN Clause](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/join.html)             |
| LEFT JOIN ... ON KEYS     | .leftJoin(..., keys = ...)         | [JOIN Clause](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/join.html)             |
| LEFT JOIN ... ON KEY FOR  | .leftJoin(..., key = ...)          | [JOIN Clause](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/join.html)             |
| RIGHT JOIN ... ON         | .rightJoin(...)                    | [JOIN Clause](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/join.html)             |
| NEST ... ON               | .nest(...)                         | [NEST Clause](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/nest.html)             |
| NEST ... ON KEYS          | .nest(..., keys = ...)             | [NEST Clause](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/nest.html)             |
| NEST ... ON KEY FOR       | .nest(..., key = ...)              | [NEST Clause](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/nest.html)             |
| INNER NEST ... ON         | .innerNest(...)                    | [NEST Clause](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/nest.html)             |
| LEFT NEST ... ON          | .leftNest(...)                     | [NEST Clause](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/nest.html)             |
| WHERE                     | .where(...)                        | [WHERE Clause](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/where.html)           |
| GROUP BY                  | .groupBy(...)                      | [GROUP BY Clause](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/groupby.html)      |
| WINDOW ... AS (...)       | .referenceWindow(...)              | [WINDOW Clause](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/window.html)         |
| ORDER BY                  | .orderBy(...)                      | [ORDER BY Clause](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/orderby.html)      |
| LIMIT                     | .limit(...)                        | [LIMIT Clause](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/limit.html)           |
| OFFSET                    | .offset(...)                       | [OFFSET Clause](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/offset.html)         |
| (SELECT ...)              | .asExpression()                    | [Subqueries](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/subqueries.html)        |
| (SELECT ...) AS ...       | .alias(...)                        | [Aliases](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/selectclause.html#aliases) |
| UNION                     | .union(...)                        | [Set Operations](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/union.html)         |
| UNION ALL                 | .unionAll(...)                     | [Set Operations](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/union.html)         |
| INTERSECT                 | .intersect(...)                    | [Set Operations](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/union.html)         |
| INTERSECT ALL             | .intersectAll(...)                 | [Set Operations](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/union.html)         |
| EXCEPT                    | .except(...)                       | [Set Operations](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/union.html)         |
| EXCEPT ALL                | .exceptAll(...)                    | [Set Operations](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/union.html)         |

> ℹ️ `HAVING` is not supported in the current API.

---

### [With Clause / CTE](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/with.html)

| Syntax | DOPE                      | Link                                                                                                |
|--------|---------------------------|-----------------------------------------------------------------------------------------------------|
| WITH   | QueryBuilder.with(...)    | [WITH Clause](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/with.html)     |

Bind subqueries with `"name".assignTo(subquery)` and pass the result(s) to `QueryBuilder.with(...)`.

---

### [Update Clause](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/update.html)

| Syntax             | DOPE                       | Link                                                                                                                    |
|--------------------|----------------------------|-------------------------------------------------------------------------------------------------------------------------|
| UPDATE             | QueryBuilder.update(...)   | [UPDATE Statement](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/update.html)                  |
| SET                | .set(...)                  | [SET Clause](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/update.html#set-clause)             |
| UNSET              | .unset(...)                | [UNSET Clause](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/update.html#unset-clause)         |
| WHERE              | .where(...)                | [WHERE Clause](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/update.html#where-clause)         |
| LIMIT              | .limit(...)                | [LIMIT Clause](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/update.html#limit-clause)         |
| RETURNING          | .returning(...)            | [RETURNING Clause](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/update.html#returning-clause) |
| RETURNING *        | .returningAsterisk(...)    | [RETURNING Clause](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/update.html#returning-clause) |
| RETURNING VALUE    | .returningValue(...)       | [RETURNING Clause](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/update.html#returning-clause) |
| RETURNING RAW      | .returningRaw(...)         | [RETURNING Clause](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/update.html#returning-clause) |
| RETURNING ELEMENT  | .returningElement(...)     | [RETURNING Clause](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/update.html#returning-clause) |

Build the `SET` assignment with `field.toNewValue(value)`.

---

### [Delete Clause](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/delete.html)

| Syntax             | DOPE                           | Link                                                                                                                    |
|--------------------|--------------------------------|-------------------------------------------------------------------------------------------------------------------------|
| DELETE             | QueryBuilder.deleteFrom(...)   | [DELETE Statement](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/delete.html)                  |
| WHERE              | .where(...)                    | [WHERE Clause](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/delete.html#where-clause)         |
| LIMIT              | .limit(...)                    | [LIMIT Clause](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/delete.html#limit-clause)         |
| OFFSET             | .offset(...)                   | [OFFSET Clause](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/delete.html#offset-clause)       |
| RETURNING          | .returning(...)                | [RETURNING Clause](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/delete.html#returning-clause) |
| RETURNING *        | .returningAsterisk(...)        | [RETURNING Clause](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/delete.html#returning-clause) |
| RETURNING VALUE    | .returningValue(...)           | [RETURNING Clause](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/delete.html#returning-clause) |
| RETURNING RAW      | .returningRaw(...)             | [RETURNING Clause](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/delete.html#returning-clause) |
| RETURNING ELEMENT  | .returningElement(...)         | [RETURNING Clause](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/delete.html#returning-clause) |

## Functions

### [Number Functions](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/numericfun.html)

| Syntax  | DOPE                     | Link                                                                                                       |
|---------|--------------------------|------------------------------------------------------------------------------------------------------------|
| ABS     | abs(...)                 | [ABS Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/numericfun.html)     |
| ACOS    | acos(...)                | [ACOS Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/numericfun.html)    |
| ASIN    | asin(...)                | [ASIN Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/numericfun.html)    |
| ATAN    | atan(...)                | [ATAN Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/numericfun.html)    |
| ATAN2   | atan2(...)               | [ATAN2 Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/numericfun.html)   |
| CEIL    | ceil(...)                | [CEIL Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/numericfun.html)    |
| COS     | cos(...)                 | [COS Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/numericfun.html)     |
| DEGREES | degrees(...)             | [DEGREES Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/numericfun.html) |
| E       | e()                      | [E Constant](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/numericfun.html)       |
| EXP     | exp(...)                 | [EXP Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/numericfun.html)     |
| FLOOR   | floor(...)               | [FLOOR Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/numericfun.html)   |
| LOG     | log(...)                 | [LOG Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/numericfun.html)     |
| LN      | ln(...)                  | [LN Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/numericfun.html)      |
| POWER   | power(base, exponent)    | [POWER Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/numericfun.html)   |
| PI      | pi()                     | [PI Constant](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/numericfun.html)      |
| RADIANS | radians(...)             | [RADIANS Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/numericfun.html) |
| RANDOM  | random() / random(seed)  | [RANDOM Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/numericfun.html)  |
| ROUND   | round(value, digits?)    | [ROUND Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/numericfun.html)   |
| SIGN    | sign(...)                | [SIGN Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/numericfun.html)    |
| SIN     | sin(...)                 | [SIN Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/numericfun.html)     |
| SQRT    | sqrt(...)                | [SQRT Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/numericfun.html)    |
| TAN     | tan(...)                 | [TAN Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/numericfun.html)     |
| TRUNC   | trunc(value, digits?)    | [TRUNC Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/numericfun.html)   |

---

### [String Functions](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/stringfun.html)

| Syntax       | DOPE              | Link                                                                                                                           |
|--------------|-------------------|--------------------------------------------------------------------------------------------------------------------------------|
| CONCAT       | .concat(...)      | [CONCAT Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/stringfun.html#fn-str-concat)         |
| CONCAT2      | .concat2(...)     | [CONCAT2 Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/stringfun.html#fn-str-concat2)       |
| CONTAINS     | .contains(...)    | [CONTAINS Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/stringfun.html#fn-str-contains)     |
| INITCAP      | .initCap()        | [INITCAP Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/stringfun.html#fn-str-initcap)       |
| LENGTH       | .length()         | [LENGTH Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/stringfun.html#fn-str-length)         |
| LOWER        | .lower()          | [LOWER Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/stringfun.html#fn-str-lower)           |
| LPAD         | .lpad(...)        | [LPAD Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/stringfun.html#fn-str-lpad)             |
| LTRIM        | .ltrim()          | [LTRIM Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/stringfun.html#fn-str-ltrim)           |
| MASK         | .mask(options)    | [MASK Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/stringfun.html#fn-str-mask)             |
| MB_LENGTH    | .mbLength()       | [MB_LENGTH Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/stringfun.html#fn-mb-length)       |
| MB_LPAD      | .mbLpad(...)      | [MB_LPAD Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/stringfun.html#fn-mb-lpad)           |
| MB_POSITION1 | .mbPosition1(...) | [MB_POSITION1 Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/stringfun.html#fn-mb-position1) |
| MB_POSITION  | .mbPosition(...)  | [MB_POSITION Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/stringfun.html#fn-mb-position)   |
| MB_RPAD      | .mbRpad(...)      | [MB_RPAD Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/stringfun.html#fn-mb-rpad)           |
| MB_SUBSTR1   | .mbSubstring1(...)| [MB_SUBSTR1 Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/stringfun.html#fn-mb-substr1)     |
| MB_SUBSTR    | .mbSubstring(...) | [MB_SUBSTR Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/stringfun.html#fn-mb-substr)       |
| POSITION1    | .position1(...)   | [POSITION1 Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/stringfun.html#fn-str-position1)   |
| POSITION     | .position(...)    | [POSITION Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/stringfun.html#fn-str-position)     |
| REPEAT       | .repeat(...)      | [REPEAT Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/stringfun.html#fn-str-repeat)         |
| REPLACE      | .replace(...)     | [REPLACE Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/stringfun.html#fn-str-replace)       |
| REVERSE      | .reverse()        | [REVERSE Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/stringfun.html#fn-str-reverse)       |
| RPAD         | .rpad(...)        | [RPAD Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/stringfun.html#fn-str-rpad)             |
| RTRIM        | .rtrim()          | [RTRIM Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/stringfun.html#fn-str-rtrim)           |
| SPLIT        | .split(...)       | [SPLIT Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/stringfun.html#fn-str-split)           |
| SUBSTR1      | .substring1(...)  | [SUBSTR1 Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/stringfun.html#fn-str-substr1)       |
| SUBSTR       | .substring(...)   | [SUBSTR Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/stringfun.html#fn-str-substr)         |
| SUFFIXES     | .suffixes()       | [SUFFIXES Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/stringfun.html#fn-str-suffixes)     |
| TITLE        | .title()          | [TITLE Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/stringfun.html#fn-str-title)           |
| TRIM         | .trim()           | [TRIM Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/stringfun.html#fn-str-trim)             |
| UPPER        | .upper()          | [UPPER Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/stringfun.html#fn-str-upper)           |
| URL_DECODE   | .urlDecode()      | [URL_DECODE Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/stringfun.html#fn-str-urldecode)  |
| URL_ENCODE   | .urlEncode()      | [URL_ENCODE Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/stringfun.html#fn-str-urlencode)  |

---

### [Date Functions](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/datefun.html)

| Syntax            | DOPE                       | Link                                                                                                                                   |
|-------------------|----------------------------|----------------------------------------------------------------------------------------------------------------------------------------|
| CLOCK_LOCAL       | localClockString(...)      | [CLOCK_LOCAL Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/datefun.html#fn-date-clock-local)        |
| CLOCK_MILLIS      | clockMillis()              | [CLOCK_MILLIS Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/datefun.html#fn-date-clock-millis)      |
| CLOCK_STR         | clockString(...)           | [CLOCK_STR Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/datefun.html#fn-date-clock-str)            |
| CLOCK_TZ          | formattedClockIn(...)      | [CLOCK_TZ Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/datefun.html#fn-date-clock-tz)              |
| CLOCK_UTC         | utcClockString(...)        | [CLOCK_UTC Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/datefun.html#fn-date-clock-utc)            |
| DATE_ADD_MILLIS   | .addDateUnit(...)          | [DATE_ADD_MILLIS Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/datefun.html#fn-date-add-millis)     |
| DATE_ADD_STR      | .addDateUnit(...)          | [DATE_ADD_STR Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/datefun.html#fn-date-add-str)           |
| DATE_DIFF_MILLIS  | .differenceIn(...)         | [DATE_DIFF_MILLIS Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/datefun.html#fn-date-diff-millis)   |
| DATE_DIFF_STR     | .differenceIn(...)         | [DATE_DIFF_STR Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/datefun.html#fn-date-diff-str)         |
| DATE_FORMAT_STR   | .formatDate(...)           | [DATE_FORMAT_STR Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/datefun.html#fn-date-format)         |
| DATE_PART_MILLIS  | .extractDateComponent(...) | [DATE_PART_MILLIS Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/datefun.html#fn-date-part-millis)   |
| DATE_PART_STR     | .extractDateComponent(...) | [DATE_PART_STR Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/datefun.html#fn-date-part-str)         |
| DATE_RANGE_MILLIS | .dateRangeBy(...)          | [DATE_RANGE_MILLIS Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/datefun.html#fn-date-range-millis) |
| DATE_RANGE_STR    | .dateRangeBy(...)          | [DATE_RANGE_STR Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/datefun.html#fn-date-range-str)       |
| DATE_TRUNC_MILLIS | .truncateTo(...)           | [DATE_TRUNC_MILLIS Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/datefun.html#fn-date-trunc-millis) |
| DATE_TRUNC_STR    | .truncateTo(...)           | [DATE_TRUNC_STR Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/datefun.html#fn-date-trunc-str)       |
| DURATION_TO_STR   | .toDurationString()        | [DURATION_TO_STR Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/datefun.html#fn-duration-to-str)     |
| MILLIS            | .toMillis()                | [MILLIS Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/datefun.html#fn-date-to-millis)               |
| MILLIS_TO_STR     | .toFormattedDate(...)      | [MILLIS_TO_STR Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/datefun.html#fn-date-to-str)           |
| MILLIS_TO_TZ      | .toTimeZone(...)           | [MILLIS_TO_TZ Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/datefun.html#fn-date-millis-to-tz)      |
| MILLIS_TO_UTC     | .toUtcDate(...)            | [MILLIS_TO_UTC Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/datefun.html#fn-date-millis-to-utc)    |
| NOW_LOCAL_STR     | localNowString(...)        | [NOW_LOCAL_STR Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/datefun.html#fn-date-now-local)        |
| NOW_MILLIS        | nowEpochMillis()           | [NOW_MILLIS Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/datefun.html#fn-date-now-millis)          |
| NOW_STR           | nowString(...)             | [NOW_STR Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/datefun.html#fn-date-now-str)                |
| NOW_TZ            | nowStringInZone(...)       | [NOW_TZ Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/datefun.html#fn-date-now-tz)                  |
| NOW_UTC_STR       | utcNowString(...)          | [NOW_UTC_STR Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/datefun.html#fn-date-now-utc)            |
| STR_TO_DURATION   | .toDurationNanos()         | [STR_TO_DURATION Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/datefun.html#fn-str-to-duration)     |
| STR_TO_MILLIS     | .toEpochMillis(...)        | [STR_TO_MILLIS Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/datefun.html#fn-date-str-to-millis)    |
| STR_TO_UTC        | .toUtcDate()               | [STR_TO_UTC Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/datefun.html#fn-str-to-utc)               |
| WEEKDAY_MILLIS    | .extractWeekdayName(...)   | [WEEKDAY_MILLIS Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/datefun.html#fn-weekday-millis)       |
| WEEKDAY_STR       | .extractWeekdayName()      | [WEEKDAY_STR Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/datefun.html#fn-weekday-str)             |

---

### [Array Functions](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/arrayfun.html)

Most array functions are extension methods on `TypeExpression<ArrayType<T>>` (and on `ISelectOffsetClause<T>` so subqueries can be used in the same places).

| Syntax              | DOPE                            | Link                                                                                                                                        |
|---------------------|---------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------|
| ARRAY_APPEND        | .append(value, ...)             | [ARRAY_APPEND Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/arrayfun.html#fn-array-append)               |
| ARRAY_AVG           | .average()                      | [ARRAY_AVG Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/arrayfun.html#fn-array-avg)                     |
| ARRAY_BINARY_SEARCH | .binarySearch(...)              | [ARRAY_BINARY_SEARCH Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/arrayfun.html#fn-array-binary-search) |
| ARRAY_CONCAT        | .concat(...)                    | [ARRAY_CONCAT Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/arrayfun.html#fn-array-concat)               |
| ARRAY_CONTAINS      | .contains(...)                  | [ARRAY_CONTAINS Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/arrayfun.html#fn-array-contains)           |
| ARRAY_COUNT         | .count()                        | [ARRAY_COUNT Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/arrayfun.html#fn-array-count)                 |
| ARRAY_DISTINCT      | .distinct()                     | [ARRAY_DISTINCT Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/arrayfun.html#fn-array-distinct)           |
| ARRAY_EXCEPT        | .except(...)                    | [ARRAY_EXCEPT Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/arrayfun.html#fn-array-except)               |
| ARRAY_FLATTEN       | .flatten(depth)                 | [ARRAY_FLATTEN Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/arrayfun.html#fn-array-flatten)             |
| ARRAY_IFNULL        | .ifNull(...)                    | [ARRAY_IFNULL Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/arrayfun.html#fn-array-ifnull)               |
| ARRAY_INSERT        | .insert(position, value, ...)   | [ARRAY_INSERT Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/arrayfun.html#fn-array-insert)               |
| ARRAY_INTERSECT     | .intersect(...)                 | [ARRAY_INTERSECT Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/arrayfun.html#fn-array-intersect)         |
| ARRAY_LENGTH        | .length()                       | [ARRAY_LENGTH Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/arrayfun.html#fn-array-length)               |
| ARRAY_MAX           | .max()                          | [ARRAY_MAX Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/arrayfun.html#fn-array-max)                     |
| ARRAY_MIN           | .min()                          | [ARRAY_MIN Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/arrayfun.html#fn-array-min)                     |
| ARRAY_MOVE          | .move(from, to)                 | [ARRAY_MOVE Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/arrayfun.html#fn-array-move)                   |
| ARRAY_POSITION      | .position(...)                  | [ARRAY_POSITION Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/arrayfun.html#fn-array-position)           |
| ARRAY_PREPEND       | .prepend(value, ...)            | [ARRAY_PREPEND Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/arrayfun.html#fn-array-prepend)             |
| ARRAY_PUT           | .put(value, ...)                | [ARRAY_PUT Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/arrayfun.html#fn-array-put)                     |
| ARRAY_RANGE         | arrayRange(start, end, step?)   | [ARRAY_RANGE Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/arrayfun.html#fn-array-range)                 |
| ARRAY_REMOVE        | .remove(position)               | [ARRAY_REMOVE Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/arrayfun.html#fn-array-remove)               |
| ARRAY_REPEAT        | arrayRepeat(value, count)       | [ARRAY_REPEAT Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/arrayfun.html#fn-array-repeat)               |
| ARRAY_REPLACE       | .replace(...)                   | [ARRAY_REPLACE Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/arrayfun.html#fn-array-replace)             |
| ARRAY_REVERSE       | .reverse()                      | [ARRAY_REVERSE Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/arrayfun.html#fn-array-reverse)             |
| ARRAY_SORT          | .sort()                         | [ARRAY_SORT Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/arrayfun.html#fn-array-sort)                   |
| ARRAY_STAR          | .unpack()                       | [ARRAY_STAR Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/arrayfun.html#fn-array-star)                   |
| ARRAY_SUM           | .sum()                          | [ARRAY_SUM Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/arrayfun.html#fn-array-sum)                     |
| ARRAY_SYMDIFF       | .symDiff(...)                   | [ARRAY_SYMDIFF Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/arrayfun.html#fn-array-symdiff)             |
| ARRAY_UNION         | .union(...)                     | [ARRAY_UNION Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/arrayfun.html#fn-array-union)                 |

Range-style helpers (FIRST / filter comprehensions) are also available as `.map(...)`, `.mapIndexed(...)`, `.filter(...)`, `.filterIndexed(...)` and their `*Unnested` variants.

---

### [Collection Operators](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/collectionops.html)

| Syntax              | DOPE                  | Link                                                                                                                                         |
|---------------------|-----------------------|----------------------------------------------------------------------------------------------------------------------------------------------|
| EXISTS              | exists(...)           | [EXISTS Operator](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/collectionops.html#exists)                          |
| IN                  | .inArray(...)         | [IN Operator](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/collectionops.html#collection-op-in)                    |
| NOT IN              | .notInArray(...)      | [NOT IN Operator](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/collectionops.html#collection-op-in)                |
| ANY SATISFIES       | .any { ... }          | [ANY Operator](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/collectionops.html#collection-op-any)                  |
| EVERY SATISFIES     | .every { ... }        | [EVERY Operator](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/collectionops.html#collection-op-every)              |
| ANY AND EVERY       | .anyAndEvery { ... }  | [ANY AND EVERY Operator](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/collectionops.html#collection-op-any-every) |
| WITHIN              | .withinArray(...)     | [WITHIN Operator](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/collectionops.html#collection-op-within)            |
| NOT WITHIN          | .notWithinArray(...)  | [NOT WITHIN Operator](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/collectionops.html#collection-op-within)        |

---

### [Type Functions](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/typefun.html)

| Syntax    | DOPE         | Link                                                                                                                        |
|-----------|--------------|-----------------------------------------------------------------------------------------------------------------------------|
| ISARRAY   | .isArray()   | [ISARRAY Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/typefun.html#fn-type-isarray)     |
| ISATOM    | .isAtom()    | [ISATOM Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/typefun.html#fn-type-isatom)       |
| ISBOOLEAN | .isBoolean() | [ISBOOLEAN Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/typefun.html#fn-type-isboolean) |
| ISNUMBER  | .isNumber()  | [ISNUMBER Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/typefun.html#fn-type-isnumber)   |
| ISOBJECT  | .isObject()  | [ISOBJECT Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/typefun.html#fn-type-isobject)   |
| ISSTRING  | .isString()  | [ISSTRING Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/typefun.html#fn-type-isstring)   |
| TOARRAY   | .toArray()   | [TOARRAY Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/typefun.html#fn-type-toarray)     |
| TOBOOLEAN | .toBool()    | [TOBOOLEAN Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/typefun.html#fn-type-toboolean) |
| TONUMBER  | .toNumber()  | [TONUMBER Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/typefun.html#fn-type-tonumber)   |
| TOOBJECT  | .toObject()  | [TOOBJECT Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/typefun.html#fn-type-toobject)   |
| TOSTRING  | .toStr()     | [TOSTRING Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/typefun.html#fn-type-tostring)   |
| TYPE      | typeOf(...)  | [TYPE Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/typefun.html#fn-type-type)           |

---

### [Object Functions](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/objectfun.html)

| Syntax              | DOPE                  | Link                                                                                                                                         |
|---------------------|-----------------------|----------------------------------------------------------------------------------------------------------------------------------------------|
| OBJECT_ADD          | .addAttribute(...)    | [OBJECT_ADD Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/objectfun.html#fn-object-add)                   |
| OBJECT_CONCAT       | .concat(...)          | [OBJECT_CONCAT Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/objectfun.html#fn-object-concat)             |
| OBJECT_GET          | .getField(key)        | [OBJECT_GET Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/objectfun.html#fn-object-get)                   |
| OBJECT_INNER_PAIRS  | .getInnerPairs()      | [OBJECT_INNER_PAIRS Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/objectfun.html#fn-object-inner-pairs)   |
| OBJECT_INNER_VALUES | .getInnerValues()     | [OBJECT_INNER_VALUES Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/objectfun.html#fn-object-inner-values) |
| OBJECT_LENGTH       | .getLength()          | [OBJECT_LENGTH Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/objectfun.html#fn-object-length)             |
| OBJECT_NAMES        | .getNames()           | [OBJECT_NAMES Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/objectfun.html#fn-object-names)               |
| OBJECT_PAIRS        | .getPairs()           | [OBJECT_PAIRS Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/objectfun.html#fn-object-pairs)               |
| OBJECT_PAIRS_NESTED | .getNestedPairs(...)  | [OBJECT_PAIRS_NESTED Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/objectfun.html#fn-object-pairs-nested) |
| OBJECT_PATHS        | .getPaths(...)        | [OBJECT_PATHS Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/objectfun.html#fn-object-paths)               |
| OBJECT_PUT          | .putAttribute(...)    | [OBJECT_PUT Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/objectfun.html#fn-object-put)                   |
| OBJECT_REMOVE       | .removeAttribute(...) | [OBJECT_REMOVE Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/objectfun.html#fn-object-remove)             |
| OBJECT_RENAME       | .renameAttribute(...) | [OBJECT_RENAME Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/objectfun.html#fn-object-rename)             |
| OBJECT_REPLACE      | .replace(...)         | [OBJECT_REPLACE Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/objectfun.html#fn-object-replace)           |
| OBJECT_UNWRAP       | .unwrap()             | [OBJECT_UNWRAP Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/objectfun.html#fn-object-unwrap)             |
| OBJECT_VALUES       | .getValues()          | [OBJECT_VALUES Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/objectfun.html#fn-object-values)             |

---

### [Comparison Functions](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/comparisonfun.html)

| Syntax   | DOPE          | Link                                                                                                           |
|----------|---------------|----------------------------------------------------------------------------------------------------------------|
| GREATEST | greatestOf(...) | [GREATEST Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/comparisonfun.html) |
| LEAST    | leastOf(...)    | [LEAST Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/comparisonfun.html)    |

## Operators and Expressions

### [Logical Operators](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/logicalops.html)

| Syntax | DOPE      | Link                                                                                                                  |
|--------|-----------|-----------------------------------------------------------------------------------------------------------------------|
| AND    | .and(...) | [AND Operator](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/logicalops.html#logical-op-and) |
| OR     | .or(...)  | [OR Operator](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/logicalops.html#or-operator)     |
| NOT    | not(...)  | [NOT Operator](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/logicalops.html#logical-op-not) |

---

### [Aggregate Functions](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/aggregatefun.html)

All aggregates accept an optional `AggregateQuantifier` (`ALL` / `DISTINCT`).

| Syntax    | DOPE                | Link                                                                                                                     |
|-----------|---------------------|--------------------------------------------------------------------------------------------------------------------------|
| ARRAY_AGG | arrayAggregate(...) | [ARRAY_AGG Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/aggregatefun.html#array_agg) |
| AVG       | avg(...)            | [AVG Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/aggregatefun.html#avg)             |
| COUNT     | count(...)          | [COUNT Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/aggregatefun.html#count)         |
| COUNT(*)  | countAsterisk()     | [COUNT(*) Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/aggregatefun.html#count_all)  |
| MAX       | max(...)            | [MAX Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/aggregatefun.html#max)             |
| MEAN      | mean(...)           | [MEAN Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/aggregatefun.html#mean)           |
| MEDIAN    | median(...)         | [MEDIAN Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/aggregatefun.html#median)       |
| MIN       | min(...)            | [MIN Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/aggregatefun.html#min)             |
| STDDEV    | stdDev(...)         | [STDDEV Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/aggregatefun.html#stddev)       |
| SUM       | sum(...)            | [SUM Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/aggregatefun.html#sum)             |
| VARIANCE  | variance(...)       | [VARIANCE Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/aggregatefun.html#variance)   |

---

### [Window Functions](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/windowfun.html)

Each window function has two overloads: one that accepts an inline `windowPartitionClause` / `windowOrderClause`, and one that references a named window declared on the `WINDOW` clause (e.g. `rowNumber("w")`).

| Syntax           | DOPE               | Link                                                                                                                                    |
|------------------|--------------------|-----------------------------------------------------------------------------------------------------------------------------------------|
| ROW_NUMBER       | rowNumber(...)     | [ROW_NUMBER Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/windowfun.html#fn-window-row-number)       |
| RANK             | rank(...)          | [RANK Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/windowfun.html#fn-window-rank)                   |
| DENSE_RANK       | denseRank(...)     | [DENSE_RANK Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/windowfun.html#fn-window-dense-rank)       |
| PERCENT_RANK     | percentRank(...)   | [PERCENT_RANK Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/windowfun.html#fn-window-percent-rank)   |
| CUME_DIST        | cumeDist(...)      | [CUME_DIST Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/windowfun.html#fn-window-cume-dist)         |
| NTILE            | ntile(...)         | [NTILE Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/windowfun.html#fn-window-ntile)                 |
| RATIO_TO_REPORT  | ratioToReport(...) | [RATIO_TO_REPORT Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/windowfun.html#fn-window-ratio)       |
| LAG              | lag(...)           | [LAG Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/windowfun.html#fn-window-lag)                     |
| LEAD             | lead(...)          | [LEAD Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/windowfun.html#fn-window-lead)                   |
| FIRST_VALUE      | firstValue(...)    | [FIRST_VALUE Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/windowfun.html#fn-window-first-value)     |
| LAST_VALUE       | lastValue(...)     | [LAST_VALUE Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/windowfun.html#fn-window-last-value)       |
| NTH_VALUE        | nthValue(...)      | [NTH_VALUE Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/windowfun.html#fn-window-nth-value)         |

Frame helpers for `ROWS BETWEEN` / `RANGE BETWEEN` are available as `between(...)`, `preceding(...)`, `following(...)`, `unboundedPreceding()`, `unboundedFollowing()`, and `currentRow()`.

---

### [Arithmetic Operators](https://docs.couchbase.com/cloud/n1ql/n1ql-language-reference/arithmetic.html)

| Syntax | DOPE      | Link                                                                                                     |
|--------|-----------|----------------------------------------------------------------------------------------------------------|
| +      | .add(...) | [Addition Operator](https://docs.couchbase.com/cloud/n1ql/n1ql-language-reference/arithmetic.html)       |
| /      | .div(...) | [Division Operator](https://docs.couchbase.com/cloud/n1ql/n1ql-language-reference/arithmetic.html)       |
| %      | .mod(...) | [Modulo Operator](https://docs.couchbase.com/cloud/n1ql/n1ql-language-reference/arithmetic.html)         |
| *      | .mul(...) | [Multiplication Operator](https://docs.couchbase.com/cloud/n1ql/n1ql-language-reference/arithmetic.html) |
| -      | .sub(...) | [Subtraction Operator](https://docs.couchbase.com/cloud/n1ql/n1ql-language-reference/arithmetic.html)    |
| -(...) | neg(...)  | [Negation Operator](https://docs.couchbase.com/cloud/n1ql/n1ql-language-reference/arithmetic.html)       |

---

### [Relational Operators](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/comparisonops.html)

| Syntax         | DOPE                       | Link                                                                                                                        |
|----------------|----------------------------|-----------------------------------------------------------------------------------------------------------------------------|
| =              | .isEqualTo(...)            | [Equality Operator](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/comparisonops.html)              |
| !=             | .isNotEqualTo(...)         | [Inequality Operator](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/comparisonops.html)            |
| \>=            | .isGreaterOrEqualThan(...) | [Greater Than or Equal Operator](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/comparisonops.html) |
| \>             | .isGreaterThan(...)        | [Greater Than Operator](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/comparisonops.html)          |
| \<=            | .isLessOrEqualThan(...)    | [Less Than or Equal Operator](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/comparisonops.html)    |
| \<             | .isLessThan(...)           | [Less Than Operator](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/comparisonops.html)             |
| BETWEEN        | .between(...)              | [BETWEEN Operator](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/comparisonops.html#between)       |
| NOT BETWEEN    | .notBetween(...)           | [NOT BETWEEN Operator](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/comparisonops.html#between)   |
| IS MISSING     | .isMissing()               | [IS MISSING Operator](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/comparisonops.html#is)         |
| IS NOT MISSING | .isNotMissing()            | [IS NOT MISSING Operator](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/comparisonops.html#is)     |
| IS NULL        | .isNull()                  | [IS NULL Operator](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/comparisonops.html#is)            |
| IS NOT NULL    | .isNotNull()               | [IS NOT NULL Operator](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/comparisonops.html#is)        |
| IS VALUED      | .isValued()                | [IS VALUED Operator](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/comparisonops.html#is)          |
| IS NOT VALUED  | .isNotValued()             | [IS NOT VALUED Operator](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/comparisonops.html#is)      |
| LIKE           | .isLike(...)               | [LIKE Operator](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/comparisonops.html#like)             |
| NOT LIKE       | .isNotLike(...)            | [LIKE Operator](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/comparisonops.html#like)             |

Boolean shortcuts `.isTrue()` / `.isFalse()` are also available for `TypeExpression<BooleanType>`.

---

### [Conditional Functions for Unknowns](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/condfununknown.html)

| Syntax          | DOPE                 | Link                                                                                                                                      |
|-----------------|----------------------|-------------------------------------------------------------------------------------------------------------------------------------------|
| DECODE          | decode(...)          | [DECODE Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/condfununknown.html#decode)                      |
| IFMISSING       | ifMissing(...)       | [IFMISSING Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/condfununknown.html#if_missing)               |
| IFMISSINGORNULL | ifMissingOrNull(...) | [IFMISSINGORNULL Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/condfununknown.html#if_missing_or_null) |
| COALESCE        | coalesce(...)        | [COALESCE Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/condfununknown.html#coalesce)                  |
| IFNULL          | ifNull(...)          | [IFNULL Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/condfununknown.html#if_null)                     |
| NVL2            | nvl2(...)            | [NVL2 Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/condfununknown.html#nvl2)                          |
| NVL             | nvl(...)             | [NVL Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/condfununknown.html#nvl)                            |

---

### [Conditional Operators (CASE)](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/conditionalops.html)

| Syntax    | DOPE            | Link                                                                                                                                    |
|-----------|-----------------|-----------------------------------------------------------------------------------------------------------------------------------------|
| CASE      | case()          | [CASE Expression](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/conditionalops.html#searched-case-expressions) |
| CASE ...  | case(expr)      | [CASE Expression](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/conditionalops.html#simple-case-expressions)   |
| WHEN THEN | .condition(x.resultsIn(y)) | [CASE WHEN THEN](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/conditionalops.html#simple-case-expressions) |
| ELSE      | .otherwise(...) | [CASE ELSE](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/conditionalops.html#simple-case-expressions)         |

---

### [Meta Functions and Operators](https://docs.couchbase.com/cloud/n1ql/n1ql-language-reference/metafun.html#meta) *(couchbase module)*

| Syntax               | DOPE                 | Link                                                                                                        |
|----------------------|----------------------|-------------------------------------------------------------------------------------------------------------|
| META()               | meta()               | [META Function](https://docs.couchbase.com/cloud/n1ql/n1ql-language-reference/metafun.html#meta)            |
| META(bucket)         | meta(bucket)         | [META Function](https://docs.couchbase.com/cloud/n1ql/n1ql-language-reference/metafun.html#meta)            |
| META(...).cas        | meta(...).cas        | [META.cas Property](https://docs.couchbase.com/cloud/n1ql/n1ql-language-reference/metafun.html#meta)        |
| META(...).expiration | meta(...).expiration | [META.expiration Property](https://docs.couchbase.com/cloud/n1ql/n1ql-language-reference/metafun.html#meta) |
| META(...).flags      | meta(...).flags      | [META.flags Property](https://docs.couchbase.com/cloud/n1ql/n1ql-language-reference/metafun.html#meta)      |
| META(...).id         | meta(...).id         | [META.id Property](https://docs.couchbase.com/cloud/n1ql/n1ql-language-reference/metafun.html#meta)         |
| META(...).type       | meta(...).type       | [META.type Property](https://docs.couchbase.com/cloud/n1ql/n1ql-language-reference/metafun.html#meta)       |

---

### [Full Text Search Functions](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/searchfun.html)

| Syntax       | DOPE                     | Link                                                                                                                        |
|--------------|--------------------------|-----------------------------------------------------------------------------------------------------------------------------|
| SEARCH       | fullTextSearch(...)      | [SEARCH Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/searchfun.html#search)             |
| SEARCH_META  | fullTextSearchMeta(...)  | [SEARCH_META Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/searchfun.html#search_meta)   |
| SEARCH_SCORE | fullTextSearchScore(...) | [SEARCH_SCORE Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/searchfun.html#search_score) |

---

### [Token Functions](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/stringfun.html#fn-str-token)

| Syntax                 | DOPE                      | Link                                                                                                                       |
|------------------------|---------------------------|----------------------------------------------------------------------------------------------------------------------------|
| CONTAINS_TOKEN         | .containsToken(...)       | [CONTAINS_TOKEN Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/stringfun.html#fn-str-contains-token) |
| CONTAINS_TOKEN_LIKE    | .containsTokenLike(...)   | [CONTAINS_TOKEN_LIKE Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/stringfun.html#fn-str-contains-token-like) |
| CONTAINS_TOKEN_REGEXP  | .containsTokenRegexp(...) | [CONTAINS_TOKEN_REGEXP Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/stringfun.html#fn-str-contains-token-regexp) |
| TOKENS                 | .tokenize(options)        | [TOKENS Function](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/stringfun.html#fn-str-token)      |

Build options via `tokenOptions(...)` and `containsTokenOptions(...)`.

---

### [Use Clause](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/hints.html)

| Syntax    | DOPE              | Link                                                                                                                   |
|-----------|-------------------|------------------------------------------------------------------------------------------------------------------------|
| USE INDEX | .useIndex(...)    | [USE INDEX Clause](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/hints.html#use-index-clause) |
| USING GSI | .useGsiIndex(...) | [USING GSI Clause](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/hints.html#use-index-clause) |
| USING FTS | .useFtsIndex(...) | [USING FTS Clause](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/hints.html#use-index-clause) |
| USE KEYS  | .useKeys(...)     | [USE KEYS Clause](https://docs.couchbase.com/server/current/n1ql/n1ql-language-reference/hints.html#use-keys-clause)   |

---

### Join Hints

`join`, `innerJoin`, `leftJoin`, and `rightJoin` all accept optional hint parameters that render into the SQL++ hint comment syntax:

* `hashOrNestedLoopHint: HashOrNestedLoopHint?` — `USE HASH(BUILD)`, `USE HASH(PROBE)`, or `USE NL` (nested loop).
* `keysOrIndexHint: KeysOrIndexHint?` — `USE KEYS(...)` or `USE INDEX(...)` scoped to the joined side.

---

### System Keyspaces *(couchbase module)*

The `couchbase` module exposes the [Couchbase system keyspaces](https://docs.couchbase.com/server/current/n1ql/n1ql-intro/sysinfo.html) as pre-built, strongly-typed `Bucket`s on the `SystemBuckets` object. Every bucket plugs into `QueryBuilder` exactly like any other `Bucket`, pre-declares its known fields as typed `IField`s, and offers a `.alias(name)` method for use in joins and subqueries.

```kotlin
import ch.ergon.dope.couchbase.resolvable.bucket.SystemBuckets

val indexes = SystemBuckets.indexesBucket

val query = QueryBuilder
    .select(indexes.indexName, indexes.keyspaceId, indexes.state)
    .from(indexes)
    .where(indexes.isPrimary.isTrue())
    .build(CouchbaseResolver())
// -> SELECT indexes.name, indexes.keyspace_id, indexes.state FROM system:indexes WHERE indexes.is_primary = TRUE
```

#### Catalog keyspaces

| DOPE                               | Keyspace                | Fields                                                                                                                         |
|------------------------------------|-------------------------|--------------------------------------------------------------------------------------------------------------------------------|
| `SystemBuckets.datastoresBucket`   | `system:datastores`     | `id`, `url`                                                                                                                    |
| `SystemBuckets.namespacesBucket`   | `system:namespaces`     | `id`, `namespaceName` (`name`), `datastoreId`                                                                                  |
| `SystemBuckets.bucketsBucket`      | `system:buckets`        | `datastoreId`, `bucketName` (`name`), `namespace`, `namespaceId`, `path`                                                       |
| `SystemBuckets.bucketInfoBucket`   | `system:bucket_info`    | _(no predeclared fields)_                                                                                                      |
| `SystemBuckets.scopesBucket`       | `system:scopes`         | `bucketName` (`bucket`), `datastoreId`, `scopeName` (`name`), `namespace`, `namespaceId`, `path`                               |
| `SystemBuckets.keyspacesBucket`    | `system:keyspaces`      | `bucketName` (`bucket`), `datastoreId`, `id`, `keyspaceName` (`name`), `namespace`, `namespaceId`, `path`, `scopeField`        |
| `SystemBuckets.indexesBucket`      | `system:indexes`        | `bucketId`, `condition`, `datastoreId`, `id`, `indexKey`, `isPrimary`, `keyspaceId`, `indexName` (`name`), `metadata`, `namespaceId`, `state`, `using` |
| `SystemBuckets.dualBucket`         | `system:dual`           | _(no predeclared fields — single-row helper)_                                                                                  |

#### Monitoring keyspaces

| DOPE                                             | Keyspace                               | Key fields                                                                                                                                                    |
|--------------------------------------------------|----------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `SystemBuckets.vitalsBucket`                     | `system:vitals`                        | `uptime`, `localTime`, `version`, `cores`, `totalThreads`, `memoryUsage`/`memoryTotal`/`memorySystem`, `cpuUserPercent`/`cpuSysPercent`, request counters/percentiles, `gcNum`, `gcPauseTime`, `gcPausePercent`, `awr` |
| `SystemBuckets.activeRequestsBucket`             | `system:active_requests`               | `requestId`, `requestTime`, `elapsedTime`, `executionTime`, `cpuTime`, `ioTime`, `waitTime`, `statement`, `statementType`, `state`, `queryContext`, `scanConsistency`, `userAgent`, `users`, `remoteAddr`, `node`, `clientContextID`, `phaseTimes`, `phaseOperators`, `memoryQuota`, `n1qlFeatCtrl`, `useCBO` |
| `SystemBuckets.preparedsBucket`                  | `system:prepareds`                     | `preparedStatementName` (`name`), `statement`, `encodedPlan`, `namespace`, `node`, `uses`, `featuresControl`, `indexApiVersion`, `indexScanKeyspaces`          |
| `SystemBuckets.completedRequestsBucket`          | `system:completed_requests`            | Same shape as `active_requests` plus `errorCount`, `errors`, `resultCount`, `resultSize`, `serviceTime`, `sqlID`, `sessionMemory`, `usedMemory`, `namedArgs`, `phaseCounts`, `analysis` (`~analysis`), `qualifier` (`~qualifier`) |
| `SystemBuckets.completedRequestsHistoryBucket`   | `system:completed_requests_history`    | Same shape as `completed_requests` (historical archive)                                                                                                        |
| `SystemBuckets.awrBucket`                        | `system:awr`                           | `enabled`, `interval`, `location`, `numStatements`, `queueLen`, `threshold`                                                                                    |

#### Security & cluster keyspaces

| DOPE                                     | Keyspace                   | Fields                                                                                                  |
|------------------------------------------|----------------------------|---------------------------------------------------------------------------------------------------------|
| `SystemBuckets.myUserInfoBucket`         | `system:my_user_info`      | `id`, `userName` (`name`), `domain`, `groups`, `externalGroups`, `roles`, `passwordChangeDate`          |
| `SystemBuckets.userInfoBucket`           | `system:user_info`         | `id`, `userName` (`name`), `domain`, `groups`, `externalGroups`, `roles`, `passwordChangeDate`          |
| `SystemBuckets.groupInfoBucket`          | `system:group_info`        | `id`, `description`, `ldapGroupRef`, `roles`                                                            |
| `SystemBuckets.applicableRolesBucket`    | `system:applicable_roles`  | `bucketName` (`bucket_name`), `scopeField` (`scope_name`), `collectionField` (`collection_name`), `grantee`, `role` |
| `SystemBuckets.nodesBucket`              | `system:nodes`             | `nodeName` (`name`), `ports`, `services`                                                                |

#### Diagnostics, cache & admin keyspaces

| DOPE                                             | Keyspace                      | Fields                                                                                                                              |
|--------------------------------------------------|-------------------------------|-------------------------------------------------------------------------------------------------------------------------------------|
| `SystemBuckets.dictionaryBucket`                 | `system:dictionary`           | `bucketName` (`bucket`), `scopeField` (`scope`), `keyspaceName` (`keyspace`), `namespace`, `node`, `docCount`, `avgDocSize`, `avgDocKeySize`, `distributionKeys`, `indexes` |
| `SystemBuckets.dictionaryCacheBucket`            | `system:dictionary_cache`     | Same shape as `dictionary`                                                                                                          |
| `SystemBuckets.functionsBucket`                  | `system:functions`            | `definition`, `identity`                                                                                                            |
| `SystemBuckets.functionsCacheBucket`             | `system:functions_cache`      | `functionName` (`name`), `type`, `language` (`#language`), `namespace`, `scopeField`, `node`, `parameters`, `expression`, `text`, `library`, `objectName` (`object`), `uses`, `lastUse`, `avgServiceTime`, `minServiceTime`, `maxServiceTime`, `undefinedFunction` |
| `SystemBuckets.tasksCacheBucket`                 | `system:tasks_cache`          | `id`, `taskName` (`name`), `taskClass` (`class`), `subClass`, `state`, `node`, `submitTime`, `startTime`, `stopTime`, `delay`, `results` |
| `SystemBuckets.transactionsBucket`               | `system:transactions`         | `id`, `node`, `status`, `isolationLevel`, `durabilityLevel`, `durabilityTimeout`, `timeout`, `expiryTime`, `scanConsistency`, `numAtrs`, `usedMemory`, `uses`, `lastUse` |
| `SystemBuckets.sequencesBucket`                  | `system:sequences`            | `sequenceName` (`name`), `bucketName` (`bucket`), `namespace`, `namespaceId`, `scopeId`, `path`, `min`, `max`, `increment`, `cache`, `cycle`, `value` |
| `SystemBuckets.allSequencesBucket`               | `system:all_sequences`        | Same shape as `sequences`                                                                                                           |
| `SystemBuckets.ausBucket`                        | `system:aus`                  | `enable`, `schedule`, `changePercentage`, `allBuckets`, `createMissingStatistics`                                                   |
| `SystemBuckets.ausSettingsBucket`                | `system:aus_settings`         | `enable`, `changePercentage`, `updateStatisticsTimeout`                                                                             |
