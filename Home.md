![KLM](http://klm.com/ams/frontend/img/klm_head@2x.png)
# KLM Locker Solution
Welcome to the locker solution Github repository for KLM. This is a project is a collaboration between the University of Applied Sciences (Hogeschool van Amsterdam) and KLM.

## The Goal
Currently, the KLM IT-building has about 700 lockers, while at peak hours, there are 1300 employees present. Locker keys are currently handed out and registered at the front-desk with a pen-and-paper solution. Our aim is to improve and digitalize this to create a more efficient solution to this problem. We would also like to involve the employees of KLM themselves, to make this a more self-sustaining system.

## The Team
The team consists of the following members:   
* Jelle de Jong,    
* Bas van Dueren den Hollander,    
* Moenish Baladien,    
* Wessel van Wezel,    
* Randall Theuns.   
We are a mix of different branches of the ICT department within the school. Our team included Game Developers, Software Engineers, and a Technical Engineer.

## The Application
We are building our solution with a Spring Boot backend with a MySQL database. Thymeleaf, Bootstrap and other tools will be used for the front-end. 

### Starting the application
It's possible to start the application from both an IDE, as well as from command line.   
First and foremost you need to make sure the database is ready. There is a .sql file included in the repository. The database connection is currently defined as `localhost:3306/mydb`. This can be changed under:   `/src/main/java/com/locker/configuration/WebSecurityConfig.java -> DataSource` method.   
**If the database is not available or incorrectly configured, the application will not start.**   
IDE:   
1. Import the project into your IDE of choice, as an exisiting Maven project.   
2. Run!   
CLI:   
1. Make sure both Maven and Spring CLI are installed on your device.   
2. Navigate to the extracted project folder.   
3. Run the project using `mvn spring-boot:run`   