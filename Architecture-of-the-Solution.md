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

***

Login Page:            
![Login](https://cloud.githubusercontent.com/assets/15819582/25305460/3e5149e4-2773-11e7-9deb-c2ea1db4a050.png)  
This is the first page when the user opens up the app. It asks the user for a username and a password in order to access the application. If the user doesn't enter any data then there will be a message saying the fields are empty and if they enter the wrong username or password then they will be prompted with wrong credentials message so they will need to register in order to log in.
      
***
 
Registration:          
![Register](https://cloud.githubusercontent.com/assets/15819582/25305459/3e512176-2773-11e7-9a02-96be064efe2b.png)           
Here the user is asked to enter a few things, Workplace, Username, Password, Name and Surname. If they enter the same username as someone else's then they will be told username already in use and they should use another username.         
![UsernameinUse](https://cloud.githubusercontent.com/assets/15819582/25305739/a67b9308-2778-11e7-8f30-6a85edbb1c1b.png)              
 
***
    
MainPage:             
![MainPage](https://cloud.githubusercontent.com/assets/15819582/25305458/3e4fea86-2773-11e7-9f79-729f0fa91524.png)      
After creating the user and a successful login the user gets moved to the main page. In here the user is presented with all the values they must enter in order to get their calculations. In order to get their income they must enter all data and click the After Tax button which then saves the data into the database and can be retrieved at any time.
  
***
          
Daily Calculator:        
![DailyCalc](https://cloud.githubusercontent.com/assets/15819582/25305461/3e5290b0-2773-11e7-81a7-b8a550e9d99d.png)       
In Daily Calculator the user can calculate the amount they earned in a specific day without tax deduction, but there is an option for a break during their work and if they got paid for that break or not. This data is also saved to the DB and the user can retrieve it at any time they would like.

***

