# Overview
The project has been written mainly in Java and some parts are written in MySQL to execute queries regarding adding to the database as well as the database has been written and designed in MySQL.

# Java

The reason for using [Java](https://java.com/en/) is because Java is a powerful language and is one of the most popular ones too according to [Tiobe](https://www.tiobe.com/tiobe-index/).

Java being a powerful and versatile language(event  though its been one of the earliest languages made) made it nice and smooth to develop, as well as having many online Docs helped me out immensely as well as getting help online from other java programmers who had issues with their code.

# MySQL

[MySQL](https://www.mysql.com/) being the second popular database right after oracle is a very powerful database being capable of storing insane amounts of data ad being a very easy database to use as their queries are very easy to learn and implement into any project.

The major disadvantage of using MySQL is that it is a very heavy database and it is outclassed by many other databases which are way lighter and do the same job as MySQL.

In order to use MySQL the user needs to install wamp64 on their machine. After doing so they must set their CMD path to MySQL's bin location using the following command:
>cd C:/Wamp64/bin/mysql/mysql5.7.14//bin

When in that folder then the user can import a database into MySQL to use with the following command: 

>mysql -u root -p <"path of .sql file" 

To use the imported database the user must turn on Wamp64 and go into MySQL console there they can type in:

>use databasename;

Once the Database is created the user then can use different commands in order to view tables and display data:      
      
To show all tables in DB          
>show tables;         
         
To show all data in a table              
>select * from tablename;           
                
To show data type in a table           
>describe tablename;            



# Eclipse 

The entire project has been developed in [Eclipse](https://eclipse.org/) Neon. Eclipse being an integrated development environment (IDE) written fully in java and being used mostly to develop java applications it also allows develop apps in other languages such as Ada, ABAP, C, C++, COBOL, D, Fortran, Haskell, JavaScript, Julia, Lasso, Lua, NATURAL, Perl, PHP, Prolog, Python, R, Ruby (including Ruby on Rails framework), Rust, Scala, Clojure, Groovy, Scheme, and Erlang.

# Why?

My choice has been made based on my comfort-ability with Java and MySQL as well as the ease of use of Eclipse. Java may not have the prettiest front-end design but it has a very easy way to design the functionality of my application.

MySQL is a heavy database but its very user friendly and is very easy to use when connecting with Java where the only requirement is the connection in the java code itself and the MySQL-Connector.Jar