# Database Design

I have made that database with 3 tables in it. These 3 tables consist of Users, Earnings, and Hours.

## Users
The Users Table has all of the user details stored when the user registers which allows then for login authorization when the app is launched.

## Earnings
The Earnings Table has the users input saved as Week Number and amount earned. Which then can be displayed for the user so they can track their weekly wages.

## Hours
Hours is a table used for the users daily earnings calculator where they can check how much they have earned in a day of work without tax.

![DB](https://cloud.githubusercontent.com/assets/15819582/25343606/78f1401e-2907-11e7-957e-d4e3068e3792.png)

`create database myDB;`          
              
`use myDB;`       
          
`CREATE TABLE Users (`       
	`id INT NOT NULL AUTO_INCREMENT,`                      
	`work_place varchar(128) NOT NULL,`       
	`username varchar(128) NOT NULL,`       
	`password varchar(20) NOT NULL,`       
	`name varchar(20) NOT NULL,`       
	`surname varchar(20) NOT NULL,`       
	`PRIMARY KEY (id)`       
`);`       
       
`CREATE TABLE Earnings (`       
	`id INT NOT NULL AUTO_INCREMENT,`       
	`week_no INT NOT NULL,`       
	`earnings FLOAT NOT NULL,`       
	`user_ID INT NOT NULL,`       
	`PRIMARY KEY (id)`       
`);`       
       
`CREATE TABLE Hours (`       
	`id INT NOT NULL AUTO_INCREMENT,`       
	`date_day INT NOT NULL,`       
	`date_month INT NOT NULL,`       
	`date_year INT NOT NULL,`       
	`earned FLOAT NOT NULL,`       
	`user_ID INT NOT NULL,`       
	`PRIMARY KEY (id)`       
`);`       
       
`ALTER TABLE Earnings ADD CONSTRAINT Shifts_fk0 FOREIGN KEY (user_ID) REFERENCES Users(id);`       
`ALTER TABLE Hours ADD CONSTRAINT Hours_fk1 FOREIGN KEY (user_ID) REFERENCES Users(id);`
             
# Java 

In the app there are 4 pages, Login, Register, Main Page and Day Calculator.

Login screen allows the user to log in and create a user if they haven't done so, then the main page allows the user to do their weekly earnings along with a calculator to convert minutes to a decimal and finally the daily calculator allows the user to get daily income.

Login Page:            
![Login](https://cloud.githubusercontent.com/assets/15819582/25305460/3e5149e4-2773-11e7-9deb-c2ea1db4a050.png)  
             
Registration:          
![Register](https://cloud.githubusercontent.com/assets/15819582/25305459/3e512176-2773-11e7-9a02-96be064efe2b.png)
            
MainPage:             
![MainPage](https://cloud.githubusercontent.com/assets/15819582/25305458/3e4fea86-2773-11e7-9f79-729f0fa91524.png)             
            
Daily Calculator:        
![DailyCalc](https://cloud.githubusercontent.com/assets/15819582/25305461/3e5290b0-2773-11e7-81a7-b8a550e9d99d.png)