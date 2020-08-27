## What is a database? How is it different from other forms of data?

A database is an **organized collection of digitally stored data**. You may have worked with data storage using files, like in text files formatted using XML or CSV, or more complicated files like Excel spreadsheets. While these are forms of stored data, and databases do take up space on a filesystem just like a file does, databases are (usually) not themselves discrete files. There are two key aspects of a file that do not apply to a database:

1. Files are inherently portable, and are meant to be moved around within a filesystem and between filesystems. Databases, however, are usually fixed in place. Typically, the only way to 'move' a database is to create another database somewhere else and transfer data between them.
1. Text files and Excel spreadsheets are ultimately designed to be **viewed** using some kind of software (like Notepad, or Excel). Even though most people don't read XML or CSV files, they are still text files, which contain lots of information other than the data that is stored in them - a CSV file will contain commas between every field and line breaks at the end of every line; XML files are full of angle brackets and node names. Excel files will contain yet more information than text files - font sizes, highlights, graphs, table layouts, cell borders - the list goes on and on.

Because databases do not need to be portable, and they do not need to contain any information other than the data which they contain, they are a more efficient means of storing data than in discrete files. Because the structure of a database does not need to follow any format specifications (such as a text file or an Excel spreadsheet), its structure can be optimized for the most efficient use possible - both in terms of storing data and retrieving data.

## What is a relational database? How are relational databases structured?

When talking about databases, you can usually substitute the word 'tabular' (or table-based) for the word 'relational'. [The history behind the use of the word](https://en.wikipedia.org/wiki/Relation_(database)) 'relational' is interesting, but out-of-scope for this training.

A relational database presents its data as a set of tables, with each table consisting of a set of rows and columns. Typically, each table will correlate to a kind of thing, the rows in a table will represent instances of that thing, and the columns in a table will represent properties of that thing. For instance, a relational database could have a table called `house`, with columns called `square_feet` or `color` or `street_number`, and each row in that table would represent a particular house, each house (each row) having its own values for each column.

## What is SQL?

SQL stands for **Structured Query Language** and is usually pronounced like the word 'sequel'. SQL is the primary programming language used to interact with relational databases. Different kinds of relational database may have slightly different variants of SQL, but the overall structure is usually very similar. SQL can be used to query a database, to update or remove data, to express conditions for how data should be retrieved or stored, and to manage and structure a database (including creating the database itself; creating the tables, rows, and columns; and much more besides).

We will focus in this training on how SQL is used to query a database.

## What is a DBMS? How do they differ?

A DBMS, or **database management system**, is a piece of software that allows users to interact with a database. Typically, each distinct type of relational database will be accessed through its own DBMS. Some common DBMSs include:

+ MySQL
+ PostgreSQL
+ MSSQL
+ Oracle Database
+ Microsoft Access

Because each DBMS is designed to work with a different database structure, these different database structured are usually referred to by the DBMS that is used with them. For instance, a database that is managed using Oracle will commonly be called 'an Oracle database', etc.

Some DBMSs, notably Oracle, are geared for use in high-volume, enterprise settings. An Oracle license is quite costly, but Oracle comes with powerful optimization features that can be nearly-endlessly tailored to particular enterprise contexts. Other DBMSs, for example MySQL, are intended for smaller, more lightweight use, and have known limitations when dealing with large volumes of data. However, MySQL is free, and does not require nearly as much overhead to establish and operate (neither computational nor in terms of technical knowledge). Because different DBMSs offer different functionality, and the underlying databases are structured in different ways, the particular variant of SQL that is used to interact with each DBMS is different.

In this training, we will be using a MySQL database via the MySQL WorkBench software, based on the MySQL DBMS. However, the SQL concepts that we will be discussing are all 'DBMS-agnostic' - that is, they can be used in (virtually) every SQL DBMS, and therefore when working with (virtually) every type of SQL database.

## What are data types?

*(Programmers who are familiar with data types in non-database contexts may skip this section.)*

Simply put, a data type is an attribute of a piece of data which tells a computer **how to use 0s and 1s** (or binary digits) **to represent the data** - or in the inverse, a data type will tell a computer **how it should interpret the binary digits in order to retrieve a piece of data**.

Common data types include:

+ Integer
+ Decimal number
+ String (or short piece of text)
+ Date
+ Time
+ Date / time

For this training, it's not important to understand too much about exactly how each data type works at the bits-and-bytes level. What *is* important is to understand that the choice of data type for a particular piece of data __dictates what you will be able to do with that data__.

### Example

A common mistake when working with numerical data is to represent it using a textual data type, for example `String`. Let's look at why.

Let's say someone asked you to put the numbers `4`, `1115`, `3`, `217`, and `23` in order. You might start by writing them all down together:

```
   4
1115
   3
 217
  23
```

Then filling in zeroes to make them all the same length:

```
0004
1115
0003
0217
0023
```

Then you would simply work from left to right, putting each number on top of the pile as it has the smaller digit. For example, `1115` would immediately go to the bottom of the pile because its thousands digit (`1`) is bigger than any of the others (which all have `0`).

```
0004
0003
0217
0023
1115
```

Then for any numbers that have the same thousands digit, you would do the same based on their hundreds digit:

```
0004
0003
0023
0217
1115
```

Then for numbers with the same hundreds digit, you would do the same based on their tens digit (this is already done). Finally, for the two numbers that have the same thousands digit, hundreds digit, and tens digit, you would sort them based on their ones digit.

```
0003
0004
0023
0217
1115
```

Now imagine that someone asked you to sort the strings of text `banana`, `apple,` and `cherries`. You might start by writing them all down:

```
banana
apple
cherries
```

But here, you don't need to line them all up or put any extra things in. You can just look at the first letter, sort based on that, and then move on to the second letter for any words whose first letter is the same, etc.

```
apple
banana
cherries
```

**Now**: imagine that someone asked you to sort `4`, `1115`, `3`, `217`, and `23`, but **messed up the data type and told you that these were strings of text**. How would you do it? You would start by writing them down:

```
4
1115
3
217
23
```

You wouldn't know to insert any zeroes, because you have been told that these are strings of text. So you would start by sorting the first 'letter':

```
1115
217
23
3
4
```

Then for the two 'words' that have the same first 'letter', you would sort them by the second 'letter', but this happens to be already done. So the collection above is how you would report that these five pieces of data should be sorted.

The lesson in this example is that **this happened because the data type used was incorrect**. This caused the *definition* of the word 'sort' to refer to *an entirely different procedure*, which had the wrong outcome.

Though there are many variants of this sort of mistake, the above shows the most common in our experience: numerical data inappropriately stored as text.

## Questions

TBD