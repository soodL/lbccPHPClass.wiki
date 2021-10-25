This week we have been working on the program for Users and departments. 
The program can be accessed from the [View departments page](http://esseldemo.com/labeight/list_departments.php). On the header at the top you can click on [View Users](http://esseldemo.com/labeight/viewusers.php) to access that page as well. 

In this weeks lesson I got more into the $_GET functionality because we are sending information back and forth between pages to support features like pagination. I have run through the program multiple times and am still confused for the following reasons:

## Calling the same page and passing different parameters
We started things off by creating a page then setting up a SELECT query which displays the info on to the page. That makes sense. 

Then we started to call the same page and add a bunch of if statements to make the page display different information based on the parameters being passed. So on a single page we are:
1. Setting up the Edit/Delete functions from PHP. 
2. Handling pagination of which records should be shown
3. Managing the breadcrumbs at the bottom of the page that has links to all the pages

Overall I have used the code from github then retyped it from the book and I am still unclear on what is doing what.

## The amount of effort
From the perspective of coding, this seems like a huge amount of effort to display the data. Are programmers really supposed to put so much thought into it just to display a table? 

From a performance perspective it looks like every time we click on the next button or a certain page, that is a new sql query. So if there are a total of 30 results, and each page displays 10 of them. To view the list we have to query the database 3 times. Is this efficient?

## Passing user id
When we talked about security we discussed that we should be using $_POST for security reasons but now we are now passing the User id around using $_GET so does that not impact the security of our system?