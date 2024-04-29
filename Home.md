Welcome to the Blass2000 wiki!
## Sidebar

- [Page 1](./Page-1)

- [Page 2](./Page-2)
- [Page 3](./Page-3)

## Page 1 Content

This is the content for Page 1.

Learn more about PostgresSQL (free resources)
[Offical documentation](https://www.postgresql.org/docs/9.4/index.html)
[PgExercises](https://pgexercises.com/)
[PostgresSQL Tutorial Dot Com](https://www.postgresqltutorial.com/)
[This Youtube Course With Advanced Stuff and a Guy Who Loves Star Wars](https://www.youtube.com/playlist?list=PL1XF9qjV8kH12PTd1WfsKeUQU6e83ldfc)
[Coursera](https://www.coursera.org/specializations/postgresql-for-everybody#courses_)
[Mode.com](https://mode.com/sql-tutorial/)
[UTHealth Free Linked In Learning Courses](https://med.uth.edu/blog/2020/03/24/uthealth-launches-linkedin-learning/)
Just reading tutorials doesn't do you a whole lot of good. Type stuff out.

PostgresSQL Quirks
PostgresSQL is a very powerful SQL dialect, but you have to know a few things. If you write a query you might write elsewhere and it's going slow and you blame PostgresSQL, you are probably doing something wrong. And it's not your fault!

Analyze / Vacuuming
When you make a table in PostgresSQL, in order to use it efficiently, you need to give the table statistics so it knows what's going on when it joins to another table. You may be joining or searching billions of rows. You cannot expect it to run fast if the database doesn't know what's going on. To do this, we use vacuum and analyze. Say you make a table (don't worry about the distributed by clause, we'll get to that):

create table dev.my_super_big_table as
select uth_member_id, uth_claim_id
  from datawarehouse.claim_detail
  where data_source = 'mdcd'
  distributed by (uth_member_id);
There are a lot of rows here! Before you start using the table, analyze the table:

analyze dev.my_super_big_table;
This should run pretty fast. Now, the database knows who is where and can perform joins or any other operations faster. If you make updates to a table, such as (you don't actually have to do this query):

update dev.my_super_big_table
   set uth_member_id = 11111
 where uth_member_id between 2222 and 3333;
You need to vacuum the table. You can read about vacuuming here. But, in short, vacuum tells the table to clean up any changes and figure out what's going on.

vacuum analyze dev.my_super_big_table;
If a table is running REALLY slow when you

select * from dev.blah;
you may need to vacuum it.

## Page 2 Content

Monkey 