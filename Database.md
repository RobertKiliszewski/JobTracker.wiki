## Pros of MySQL
* MySQL is designed with a focus on the Web, Cloud and Big Data.
* MySQL products remain solid.
* MySQL is open source.
***
## Cons of MySQL
* MySQL is Oracle-owned instead of community driven.
* Big names are jumping ship.
* MySQL is much heavier than other databases.
***
## Why MySQL?
The reason for MySQL being my database of choice is because it is a very powerful database to use connected through JDBC driver. MySQL is a relatively easy database to use and is very user friendly.
***
## How did I design it?
I used [DbDesigner.net](https://dbdesigner.net/) which is a powerful tool allowing the user to create a database without having to write the code themselves, instead they can use drag and drop options and selection to create their database.
![](https://dbdesigner.net/site/dbdesigner-screenshot-1-fs.png)    
After creating the database using the graph designer, I then exported my database as an .sql file which then I was able to use in mMySQL.    
create database myDB;

use myDB;

CREATE TABLE Users (     
	id INT NOT NULL AUTO_INCREMENT,          
	work_place varchar(128) NOT NULL,     
	username varchar(128) NOT NULL,     
	password varchar(20) NOT NULL,     
	name varchar(20) NOT NULL,     
	surname varchar(20) NOT NULL,     
	PRIMARY KEY (id)     
);     
     
CREATE TABLE Earnings (     
	id INT NOT NULL AUTO_INCREMENT,     
	week_no INT NOT NULL,     
	earnings FLOAT NOT NULL,     
	user_ID INT NOT NULL,     
	PRIMARY KEY (id)     
);     

CREATE TABLE Hours (     
	id INT NOT NULL AUTO_INCREMENT,     
	date_worked INT NOT NULL,     
	earned FLOAT NOT NULL,     
	user_ID INT NOT NULL,     
	PRIMARY KEY (id)     
);

ALTER TABLE Earnings ADD CONSTRAINT Shifts_fk0 FOREIGN KEY (user_ID) REFERENCES Users(id);     
ALTER TABLE Earnings ADD CONSTRAINT Shifts_fk1 FOREIGN KEY (user_ID) REFERENCES Users(id);     
