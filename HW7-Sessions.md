I reworked the previous project to introduce sessions. I struggled with this project because some of the things mentioned in the code actually did not work for me. The pages that are available to the public is the [Register Page](http://esseldemo.com/hw7sessions/addusers.php) and the [Login Page](http://esseldemo.com/hw7sessions/userlogin.php)

I struggled with many parts of the implementation. I'm going to list some of the biggest issues I found:
1. Password checking was very complicated
2. Login process with so many different files became confusing
3. Pulling images and then verifying if the file actually exists.

## **Password checking**
In the book they specify the code for password checking directly in the SQL statement: 
`WHERE email='$e' AND pass='SHA2('$p', 512)';`
My code was not compiling so I resorted to searching for email in our database. If there is a single record found, the hashed password value is compared against the entered password using the function password_verify(). I had to spend days on this issue.

## **Login Process**
Our book has our login process broken down into 4 different files. I found it very hard to follow the logic for what was happening and implemented the functionality in the userlogin.php file. 

The book got very confusing because they showed a lot of different functionality that was hard to follow. Some memorable examples are: 
1. They create a dynamic page url creator. I gave up and just hardcoded the links. 
2. They did not like to use the header() function to redirect to a page. They use a function called redirect_user(). I spent way too long trying to figure what it was doing and finally gave up. 

## **Displaying images**
As I was trying to display images which are uploaded at the time of new user creation. I ran into problems because I had to create the functionality of finding the filename from our database, then search for the file in the uploads folder. This became a problem because I am using the same database for the past few projects but I have been creating separate project folders. So the filename exists in the database, but the actual file location is split between 3 different folders. 

After a lot of trial and error I managed to implement the logic that I pull the filename, then check to see if the file exists. If it does I display it, otherwise I simply display a placeholder. 

# ### **Conclusion**
As I write all this I'm realizing that these things do not actually sound that challenging. As I was implementing the various functionality I kept on running into small problems one after the other. These smaller issues ended up making the whole process frustrating because making a change in 1 part caused another part to also require updates. 

Compounding all this was the challenge that when writing the code on VSCode, windows does not have the features for email sending or file uploading. So the code that I now have on my local machine and that running on the server is significantly different. 