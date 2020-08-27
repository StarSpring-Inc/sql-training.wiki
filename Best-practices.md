## What does good SQL look like?

Some recommendations for SQL structure best practices include:

+ Keep lines to 100 characters in length
+ Break lines between the main clauses of your query (`select`, `from`, `join`, `where`, `order`, `group by`, `limit`), etc.

## How do I write notes in my SQL code?

```sql
select * from route
where description like '%North%';
/* The percent signs mean that anything (including no characters) can appear in that position. */

/**
 * That is, you could see:
 * + North Amherst
 * + Amherst, North
 * + Amherst, North Town
 * And these would all match.
 */
```


## Common queries

TODO formalize You can save SQL queries that you use regularly on our computer, and tweak and reuse them as needed.