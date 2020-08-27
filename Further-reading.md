## What is a non-relational database / NoSQL?

Recall that a relational database structures its data into tables with rows and columns, and that SQL is the main language used to access relational databases.

Non-relational databases are so-called because they use different means of structuring their data. (Programmers: usually this is a map.) They are also called NoSQL, because SQL does not apply to these databases, and so 'no SQL' is required to use them.

## How do I do all this stuff in code?

Check out [the script that was used to import data into this test database](https://github.com/StarSpring-Inc/mysql-xml-import) as an example. In short, just like how you entered connection information and credentials in order to establish a connection using MySQL workbench, you also need to provide your code with connection information and credentials, and then formally establish (and close!) a connection.

There are other best practices that this script does not use, such as:

+ Authenticating via keyfiles instead of username/password
+ Using transactions to 'stage' inserts/updates/deletes all at once, allowing for gracefully rolling them _all_ back if _any_ of them fail


Programmers who are writing database-interaction code are encouraged to:

+ Learn more about the other things you can do with SQL (such as inserting, modifying, deleting data)
+ Independently research best practices for managing a database connection in code
+ Consult other, future StarSpring trainings not yet in existence that deal with this subject

## Final notes

TODO formalize There's a lot more to learn about SQL, but your goal should be to be a 3 or 4 out of 10 - and be it with confidence, understanding that you don't know things, but that's mainly because you either don't need to, or shouldn't. The point of this course is to touch on the basics of SQL because this is all that you should need to know how to do. If you're asked or required to do more, they're not really looking for a business analyst. They need a DBA.