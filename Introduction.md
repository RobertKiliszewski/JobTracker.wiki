# JobTracker

Job Tracker is a Java application made in order to let users calculate their weekly and daily income based on their hourly rate and their tax percentages.

The reason for me making this application is to let working people know if they are getting paid the right amount for the amount of work they do.

The application uses MySQL in order to store the user data where they can review their previews saved entries, as well as storing usernames and passwords so that each individual user gets to see only their data that they have saved to the database.

The application uses a simple calculation in order to calculate the amount earned. The formula goes as follows : Hours * Rate which equals to the total. This gives the basic earnings before tax deduction. The formula for earnings after taxation is : total - ((total * USC) + (total * PRSI) + (total - PAYE)). With the users input the user gets the amount in Euros of how much they have earned in a certain week.

The user must input their week number in order to save their data which they have to input a number between 1 and 52 as there are 52 weeks in the year.

## Idea 
The idea from this app came from the sole reason to know what working people are getting paid when they do their calculations on their own rather than just knowing what they got paid in their Payslip.