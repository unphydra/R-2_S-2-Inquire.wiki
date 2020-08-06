# Technical Debt

### 1.  Make Inquire compatible with other databases
&nbsp;&nbsp;&nbsp;&nbsp; We have already migrated to knex query builder. we need to connect the postgres/mysql database to make it work on the heroku.

### 2.  Refactor the test modules
&nbsp;&nbsp;&nbsp;&nbsp; Due to lot of tests, there is ambiguity and even some tests are not testing the functionality in concrete way.

### 3.  Model the CSS
&nbsp;&nbsp;&nbsp;&nbsp; Even we distributed css into different files and we are reusing in different pages, But maintaining them is quite hard. So for that we need some modules like SASS &nbsp;&nbsp;&nbsp;&nbsp; to maintain the CSS and make it more readable.

### 4.  Separate Routing 
&nbsp;&nbsp;&nbsp;&nbsp; We have a single routing for Inquire app, that makes repetition of calling same handler in multiple routes. So we nee d a mechanism to find a way to get rid of &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;calling same handler repetitively.

### 5.  Improve Error handling
&nbsp;&nbsp;&nbsp;&nbsp;  We are sending common errors(bad request/unauthorised) in almost all cases as plain text. So we want to improve it and showing it in a separate page.

### 6.  Improve pugs and Reduce frontend js
&nbsp;&nbsp;&nbsp;&nbsp; While developing we kept a lot of front end js , we need to get rid of those using pugs and mixins.

### 7.  Provide the data for test
&nbsp;&nbsp;&nbsp;&nbsp; For testing a function behaviour, we need to setup some data in expected as well as sinon fake/mock functions returns. we have inline data in our test modules &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;that reduces the readability of that module. So we want to extract the data into some other module/json object to make it more readable.

### 8.  Front end Tests
&nbsp;&nbsp;&nbsp;&nbsp; There are no tests for front end right now. We need add tests using some modulues like jasmine, etc.. 