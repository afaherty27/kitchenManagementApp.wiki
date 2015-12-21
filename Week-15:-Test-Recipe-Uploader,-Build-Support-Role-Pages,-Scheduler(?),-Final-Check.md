##Goals
1. If web service integration is not completed in Week 14, complete 
2. Complete jUnit Testing
3. Build up the jsp pages for generalManager, lineCooks, and dishwashers
4. Begin schedule portion of project (IF TIME)
5. Check that all requirements have been met (Sunday AM)
6. Review javadoc for errors, missing info, etc (Sunday AM)
7. Final Run through to make sure everything works (Sunday PM/Monday AM)

##Progress
1. Wasn't in the itinerary, but I got the users table and user_roles table working with a foreign key. It was a bit confusing, but once they hibernate configuration files, and POJO's were setup, making the final changes to get it working within the webapp were quite simple, and cleared out a lot of code in a few other classes. 

2. After thinking things through, I realized I over complicated my work, and the relationship between the user and the user role tables is not a many-to-one, but a one to one.  I have altered the User and UserRole POJO files, and have this new version working within the web app, for both the add and update. Delete is next on the agenda.  Once I figured out the logic behind obtaining the correct user role id, I struggled actually getting the update to work.  After a little break, I took one look at the code I had, and immediately started typing as fast as I could to keep up with the "break through" I had when I returned.

3. Removed the business logic from the RecipeUploadServlet into the RecipeUploadAction class. 

4. The `com.kitchenApp.application.action` package tests are completed. However, as of right now, I will have to sacrifice coverage percentage due to needing to mock a Part object due to needing the the `javax.servlet.http.Part` API. Currently sitting at 87% for the package.

5. The `com.kitchenApp.database.dataAccess` package tests are complete.  I spent a few hours researching how to get the `HibernateException` to test.  From my deduction, testing a framework operation, and testing the database is not the right way to go about it.  What is weird is that when first ran, my first DAO method will show the 'HibernateException' as getting tested.  An issue that came up while testing the `UserDao` was that I ran a test that gave me 81% coverage, then after running the test suite, that coverage went down to 74%.  No changes made to the test file.  Another issue I am having with running my tests, are my coverage rates are not accurate, as in the `RecipeDaoTest`, closing `}`'s are getting including as missing line coverage, but in the `UserDao` and `UserRoleDao` this issue is not occurring.  Not really sure what is going on, but I will be looking into it.

6. Created `ApplicationStartup` class.  Altered all previous work to run the DAO classes from instances of the DAO's instantiated in the class. Upload paths are now being accessed via the properties file loaded in this class.

7. Fixed a couple of small bugs in my test code.  Not really sure why, but it is the same method throwing an error each time, and adding a `- 1` to the list size or removing it solves the issue.

8. Had a little scare when my file upload was not receiving data from the properties file, and then started throwing `IOExceptions` when I attempted to fix it.  Reverting the file did not work.  After a stroll around the house, I managed to trace it back to having accidentally typing a character in my `setAttribute` param within the `ApplicationStartup` file. Oops.

9. Saw the link on Slack for the email web service that a team in class made.  After viewing the code to setup use of it, it was very straight forward, and worked seamlessly



##Plan for the week
1. Wednesday  
---Reconfigure the manage employees to work with the new foreign key setup
2. Thursday  
---Build tests for DAO's, and recipe upload (break the working code out of servlet as well)
3. Friday  
---Finish any tests that are not completed
4. Saturday  
---Build linecook, generalmanager, and dish jsp pages
5. Sunday  
---Implement a web service
6. Monday  
---Finish web service portion, make a final run through  
---Present
7. Tuesday  
---Rest  

##Notes