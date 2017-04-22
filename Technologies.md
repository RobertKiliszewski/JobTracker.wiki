# Java


Java is one of the oldest languages in computer Programming Languages that is concurrent which is a form of computing in which several computations are executed during overlapping time periods.A concurrent system is one where a computation can advance without waiting for all other computations to complete.As of this year Java is one of the most popular programming languages according to [Tiobe](https://www.tiobe.com/tiobe-index/) even though it has originated in 1995 and was developed by James Gosling at **Sun Microsystems**. As the leading programming language, Java has 9 million developers world wide.

***
# MySQL

MySQL Developed by a Swedish company, MySQL AB, founded by David Axmark, Allan Larsson and Michael "Monty" Widenius.Original development of MySQL by Widenius and Axmark began in 1994. The first version of MySQL appeared on 23 May 1995 and now is an open-source relational database management system (RDBMS). Its name is a combination of "My", the name of co-founder Michael Widenius' daughter, and "SQL", the abbreviation for Structured Query Language. 
***

## How to MySQL

In order to be able to use MySQL on a machine the user must install [Wamp64](https://dev.mysql.com/downloads/installer/). After that the user must import any database.sql files into their path through cmd that MySQL is located in which can be found in C:\wamp64\bin\mysql\mysql5.7.14\bin. When that is done the user then can import their database into MySQL using the following command: mysql - u root -p <"PATH OF DATABASE\Database.sql"

***

## Basic Commands

_mysql> use databasename;_ This command allows the user to use the database they have created and will allow them to access data inside the database.

_mysql> show tables;_     
> "+----------------+"   
> " | Tables_in_mydb |"   
> " +----------------+  "  
> " | earnings       |   " 
> | hours          |   
> | users          |    
> +----------------+   
3 rows in set (0.00 sec)

Returns all available tables inside the database.

_mysql> describe earnings;_      
> +----------+---------+------+-----+---------+----------------+      
> | Field    | Type    | Null | Key | Default | Extra          |      
> +----------+---------+------+-----+---------+----------------+      
> | id       | int(11) | NO   | PRI | NULL    | auto_increment |      
> | week_no  | int(11) | NO   |     | NULL    |                |      
> | earnings | float   | NO   |     | NULL    |                |      
> | user_ID  | int(11) | NO   | MUL | NULL    |                |      
> +----------+---------+------+-----+---------+----------------+      
4 rows in set (0.00 sec)

Shows what variables are in said table.

_mysql> select * from earnings;_      
> +----+---------+----------+---------+      `
> | id | week_no | earnings | user_ID |      `
> +----+---------+----------+---------+      `
> |  1 |       1 |       -2 |       1 |      `
> |  2 |       2 |      -20 |       1 |      `
> +----+---------+----------+---------+      `
2 rows in set (0.00 sec)

Returns the values inside the earnings table.



