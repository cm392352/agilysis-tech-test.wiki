Part two of our technical test is designed to assess your proficiency in the following areas:
* PHP 7.3
* CSS 3
* HTML 5
* JavaScript
* MySQL or PostgreSQL
* SQL
* Database schema design
* Authentication and security
* API integration

## Task Description

Bodgit and Scarper Ltd commenced some work on a dashboard Website for us, but regrettably failed to complete the work. So we have asked you to save the day by completing the tasks that they failed to deliver. 

In your cloned repo you will find the following folder: `/public`. Contained within here are a few more folders `css`, `home` and `js`. There are also three `php` files - `index.php` and `register.php` in the root and `index.php` under `home`. 

You will need to make use of an external API for this task which can be found here: https://fibonacciservice.azurewebsites.net/api/fibonacci/{n} where {n} is the length of the Fibonacci sequence to return. 

The high-level overview of tasks to be completed is as listed below.
1. Secure the `/home/index.php` page so that only registered and authenticated users can access this page. 
1. Design and implement a suitable database schema in the database provided to you in your introductory email to support user registration and user accounts.
1. Implement the user registration feature within `register.php` with validation. 
1. Implement a user login feature on `index.php` in the root which redirects to `/home/index.php` on successful login. 
1. Implement a log out feature on `/home/index.php`.
1. Replace the mocked chart data with data sourced from the Fibonacci API for the first 21 numbers of the Fibonacci sequence.
1. Replace the mocked table data with data sourced from the Fibonacci API for the first 21 numbers of the Fibonacci sequence. 

## User Stories

### Story 01
As a Website visitor
I want to be able to register an account with the Website
So that I can log in.

_Acceptance criteria_
1. User registration is persisted to the database.
1. User registration is validated so that all fields are required, only valid email addresses are accepted, passwords must be at least six alphanumeric characters in length and the password and confirmation password must match.
1. User email addresses must be unique - So only one account with a given email address can be registered.
1. Once a user has successfully registered they are automatically logged in and redirected to '/home/index.php'.
1. Any problems in registering an account must be reported back to the user with a meaningful error message.

### Story 02
As a Website visitor
I want to be able to log in to the Website
So that I can access protected pages.

_Acceptance criteria_
1. Given that a user enters a valid email address and password, and that the password matches the user's password they should be logged in and redirected to `home/index.php`. 

### Story 03
As a Website administrator
I want to restrict access to `home/index.php` to only registered, logged in users
So that I can protect sensitive content. 

_Acceptance criteria_
1. Given that a visitor attempts to access `home/index.php` when not logged in, they should be redirected to `/index.php`.
2. Given that a visitor attempts to access `home/index.php` when logged in, they should be able to access this page.

### Story 04 
As a Website user
I want to be able to log out of the Website
So that nobody else who uses my computer can pretend to be me.

_Acceptance criteria_
1. Clicking "Log out" from `home/index.php` will log the user out and redirect them to `/index.php`. 

### Story 05
As a website user
I want to be able to view the first 21 numbers of the Fibonacci sequence from the API on the chart on `home/index.php`
So that I can wow others with my maths knowledge.

_Acceptance criteria_
1. On loading the page, a call should be made to the following endpoint: https://fibonacciservice.azurewebsites.net/api/fibonacci/n where n is the length of the Fibonacci sequence to return. 
2. The first 21 numbers returned from the service should be plotted on the chart.

### Story 06
As a website user
I want to be able to view the first 21 numbers of the Fibonacci sequence from the API on the table on `home/index.php`
So that I can wow others with my maths knowledge.

_Acceptance criteria_
1. On loading the page, a call should be made to the following endpoint: https://fibonacciservice.azurewebsites.net/api/fibonacci/n where n is the length of the Fibonacci sequence to return. 
2. The first 21 numbers returned from the service should be listed in the table.

### Bonus Story 07
As a website user
I want to be able to select from a drop down list how many of the Fibonacci sequence to plot on the chart and show in the table on `home/index.php`
So that I can wow others with my maths knowledge.

_Acceptance criteria_
1. Default to the first 10 numbers of the Fibonacci sequence when the page is loaded.
2. From a drop down list numbering 1-50, when the user changes the selected number refresh the chart and table with that many figures from the Fibonacci sequence requested from the API. 
