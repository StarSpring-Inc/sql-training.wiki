The first thing you might want to do when presented with an unknown database is to answer questions like:

+ What is the data about?
+ How much data is there?
+ Is it 'wide' (a lot of attributes per table) or 'deep' (a lot of rows per table)? Neither? Both?

## How do I see what tables are in a database?

In the workbench console, type the command 

```sql
show tables;
```

and press Ctrl+Enter to execute.

[[images/curriculum/2/show tables.png]]

You should see a results pane open which shows several entries.

[[images/curriculum/2/show tables result.png]]

Production databases will usually contain more tables than this test example.

## How do I see how each table is structured?

On a new line, execute the statement:

```sql
describe activity;
```

You should see the following results:

[[images/curriculum/2/describe activity result.png]]

Let's break down what the data in each row means. Note that what we're looking at here is not one of the tables in a database - just MySQL's default way of showing us how the table is structured.

+ **Field** refers to the column name. This is the keyword that you will use in SQL to look at that column of data.
+ **Type** refers to the data type of the data in that column. Here we see two kinds:
    + *int* fields, which can easily store most numbers that you would use on a regular basis
    + *varchar* fields, which can store a var-iable number of char-acters of text. (Hence the name.) You might call this a 'string' in other context, or just 'text'. Note that number in parentheses next to the field. This controls the maximum number of characters which can be stored in the field. This gives you an idea of the maximum length that the database designer expected this column to have to accommodate.
+ **Null** refers to whether the database will allow for this column to contain `null` or 'blank' values. This is a very simple kind of **constraint**, which is a restriction that the database places on what kind of data is allowed into the database. We'll look at more complicated constraints later.
+ **Key** refers to a concept we'll discuss later (primary and foreign keys). For now, it's enough to know that `PRI` stands for 'primary', and it means that the data stored in this column (and there can only be one primary key in a table) is guaranteed to be a unique way of identifying a particular row in the table.
+ **Default** refers to the default value that will be used in this column if a value is not specified when creating a new row. This database doesn't happen to use any defaults. If you were working with a database that *did* use a default, it could be useful to know that any occurrences of that default value may be there because they were explicitly entered, or may be there just because they're the default. The database designer has decided that there is no need to be able to distinguish between these two cases.
+ **Extra** can convey various kinds of information, in this case that the `id` column will `auto_increment` its value. It's not too important to understand this unless you're inserting data into this table (which you aren't).

Note that columns will not always be named intuitively. Some database administrators (or DBAs) believe in imposing a regular structure on column names, perhaps bounded by length, that results in inscrutable column names. Others are simply bad at naming things! In these cases, it may be appropriate to ask the DBA for a 'data dictionary', a document that will look much like this `describe` query, hopefully with some additional information illuminating the real-world side of the data.

## How do I see some examples of data in the table?

Execute the statement

```sql
select * from activity;
```

**IMPORTANT**: Note that in a non-GUI environment, i.e. at the command line, you should limit the number of results. MySQL Workbench and other GUI tools automatically do this for you, but without a limitation in a less advanced environment, you may be attempting to load and show millions of results. We'll cover how to do this shortly.

Here, you are telling the database to show you all of the data in the table. MySQL Workbench will by default only load the first 1,000 rows, so there's no worry about doing this in this environment. In the next section, we'll cover how to do that upper-limiting yourself, in case you're not working at the MySQL Workbench.

The data you see should look like this:

[[images/curriculum/2/select from activity result.png]]

## How do I know how big the table is?

```sql
select count(*) from activity;
```

Notice that the only way in which this is different from the previous query is that we've wrapped a `count()` around the `*` (which, as a reminder, means 'all columns'). Instead of showing us the actual data in the columns, MySQL has helpfully counted how many pieces of data there are.

This will be a recurring theme later in the training: `count()` is one of several functions that you can 'wrap around' an existing column reference to perform some operation on all of the data. We'll talk more about that later (aggregate functions).

### Note

For the rest of the training, it's assumed that you're familiar with the workbench console and results pane. There won't be too many screenshots of those parts of the app after this page. If you get confused, or thrown off, or something terrible happens to your Workbench window and all that remains is an unrecognizable husk of its former self, ask someone else for help!

## Questions

1. In data with a generically hierarchical structure, you would expect the bottom table to have the most rows. That is, if you had tables called `state`, `town`, `neighborhood`, `house`, and `resident`, you would expect the `resident` table to have the most rows. This is because one state will have many towns, one town will have many neighborhoods, etc. Look at the number of rows in each of the tables. What initial impression does this give you of its hierarchy? *(We will explore how to discern hierarchy more formally later.)*