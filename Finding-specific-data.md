**TODO** this section needs a clear question or set of questions that would come from business side to drive the queries being performed

```sql
select * from service_types;
```

```sql
select * from calendar_date;
```

A natural question might be: if I have a service type (booking_name, schedule_type, schedule_scenario), how can I see on what days it occurs? 

## How do I find specific records in a table?

id | booking_name | name | schedule_type | schedule_scenario
--- | --- | --- | --- | ---
8 | UM1920 | Semester Holiday Vet Pres Patriots | ST0 | 17

```sql
select * from calendar_date where schedule_type = 'ST0';
```

Note that because `schedule_type` is a varchar column, we need to wrap its values in single quotes, so that the DBMS doesn't try to interpret `ST0` as the name of a column or other keyword.

That didn't narrow it down very much.

```sql
select * from calendar_date where schedule_scenario = 17;
```

That's more like it. But do I need to look at the things I already know?


```sql
select day from calendar_date where schedule_scenario = 17;
```

Why did so many calendar dates have schedule type `ST0`? Could it be because many service types share this schedule type? How many schedule types even are there?

```sql
select distinct(schedule_type) from service_type
```

Oh, okay, so maybe a lot of service types have the ST0 schedule type?

```sql
select count(*) from service_type where schedule_type = 'ST0';
```

Hmm, so that might be *part* of the reason, but there were definitely more than 20 calendar dates when I ran the first query. I wonder if all of the service types definitely appear in the calendar.

```sql
select distinct(schedule_scenario) from calendar_date where schedule_type = 'ST0';
```

Seems like they're all there. So then I guess a bunch of calendar dates must share a particular schedule scenario.

```sql
select count(day) from calendar_date where schedule_type = 'ST0' and schedule_scenario = 8;
```

Yep, that's it.

```sql
select count(day) from calendar_date where schedule_type = 'ST0' and schedule_scenario <> 8;
```

```sql
select count(day) from calendar_date where schedule_type = 'ST0' and schedule_scenario in (8, 27);
```

```sql
select count(day) from calendar_date where schedule_type = 'ST0' and schedule_scenario not in (8, 27);
```

## How do I sort and limit those records?

```sql
select schedule_type, schedule_scenario from calendar_date 
where day between str_to_date('2020-01-01', '%Y-%m-%d') 
  and str_to_date('2020-02-01', '%Y-%m-%d');
```

```sql
select schedule_type, schedule_scenario from calendar_date 
where day between str_to_date('2020-01-01', '%Y-%m-%d') 
  and str_to_date('2020-02-01', '%Y-%m-%d')
  order by schedule_type, schedule_scenario;
```

TODO explain that you can only order by things that you select

## How are tables related to each other?

```sql
describe block;
```
Note the `service_type_id` column.

```sql
describe shift;
```
Note the `block_hastus_id` column.

```sql
describe activity;
describe trip;
```
Note how both tables have a `shift_hastus_id` column.

What if the names of all activites whose shifts start at `UMTS`?

## How do I find data in one table based on data in related tables?

```sql
select distinct activity.name from activity
inner join shift on activity.shift_hastus_id = shift.hastus_id
where shift.start_location = 'UMTS'
order by activity.name;
```
Note that primary and foreign keys place constraints on the database. Primary keys must be unique in the table, and foreign keys must reference an existing record in the opposite table.

TODO explain the dot operator

TODO explain what each part of the join statement is doing

TODO explain `select from where a.id = b.id` and why you should avoid it

## How do I aggregate data?

```sql
select * from trip_stop
where trip_hastus_id = 3042264
order by sequence_number;
```

```sql
select sum(distance) from trip_stop
where trip_hastus_id = 3042264
order by sequence_number;
```

```sql
select trip.description, sum(trip_stop.distance) as total_trip_distance from trip
inner join trip_stop on trip_stop.trip_hastus_id = trip.hastus_id
group by trip.description
order by total_trip_distance desc;
```

TODO add a footnote explaining why this is an incorrect analysis, and a bonus question for how to do it properly with calendar dates

TODO explain why `select *` would lead to ambiguity in this case

## Case statements

```sql
select name, start_time, end_time,
case
  when start_location = 'UMTS' and end_location = 'UMTS' then 'Garage start/end'
  when start_location = 'UMTS' then 'Garage start'
  when end_location = 'UMTS' then 'Garage end'
  else 'None'
end as shift_garage_disposition
from shift;
```

TODO explain that UMTS is the garage

TODO explain why the start/end statement has to go first

You may be curious how to do more flexible matching against text (what if the location just contained UMTS instead of being exactly equal to it, for example). We'll cover this in a later section.

## Session variables

```sql
set @startDate = '2020-01-01', @endDate = '2020-02-01';
select schedule_type, schedule_scenario from calendar_date 
where day between str_to_date(@startDate, '%Y-%m-%d') 
  and str_to_date(@endDate, '%Y-%m-%d')
  order by schedule_type, schedule_scenario;
```

**TODO** explain how to distinct by multiple columns and why distinct by only one of them actually works.

TODO cover substring queries