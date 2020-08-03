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
where day >= str_to_date('2020-01-01', '%Y-%m-%d') 
  and day <str_to_date('2020-02-01', '%Y-%m-%d');
```

```sql
select schedule_type, schedule_scenario from calendar_date 
where day >= str_to_date('2020-01-01', '%Y-%m-%d') 
  and day <str_to_date('2020-02-01', '%Y-%m-%d')
  order by schedule_type, schedule_scenario;
```

## How are tables related to each other?



## How do I find data in one table based on data in related tables?



## How do I aggregate data?



## Case statements



## Session variables


