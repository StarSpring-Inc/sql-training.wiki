## What is a temporary table? What makes it different from other tables?

TODO explain where temporary tables (usually) live and why it's important that they're different (for how long they persist, etc.)

## How do I put data into a temporary table?

```sql
create temporary table route30trips(
  hastus_id INT PRIMARY KEY,
  block_hastus_id INT,
  description VARCHAR(100)
);
```

```sql
insert into route30trips(hastus_id, block_hastus_id, description)
select hastus_id, block_hastus_id, description from trip
where route_name = '30';
```

TODO formalize In larger scale data transformation tools, ETL tools are what professionals will use rather than temporary tables.

```sql
select * from route30trips;
```

## How do I build on temporary tables to join more data together?

```sql
select route30trips.description, block.name from route30trips
inner join block on route30trips.block_hastus_id = block.hastus_id;
```