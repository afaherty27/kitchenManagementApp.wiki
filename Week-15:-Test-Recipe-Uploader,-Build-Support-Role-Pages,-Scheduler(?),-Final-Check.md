##Goals
1. If web service integration is not completed in Week 14, complete 
2. Build up the jsp pages for generalManager, lineCooks, and dishwashers
3. Begin schedule portion of project (IF TIME)
4. Check that all requirements have been met (Sunday AM)
5. Review javadoc for errors, missing info, etc (Sunday AM)
6. Final Run through to make sure everything works (Sunday PM/Monday AM)

##Progress
1. Wasn't in the itinerary, but I got the users table and user_roles table working with a foreign key. It was a bit confusing, but once they hibernate configuration files, and POJO's were setup, making the final changes to get it working within the webapp were quite simple, and cleared out a lot of code in a few other classes. 

2. After thinking things through, I realized I over complicated my work, and the relationship between the user and the user role tables is not a many-to-one, but a one to one.  I have altered the User and UserRole POJO files, and have this new version working within the web app, for both the add and update. Delete is next on the agenda.  Once I figured out the logic behind obtaining the correct user role id, I struggled actually getting the update to work.  After a little break, I took one look at the code I had, and immediately started typing as fast as I could to keep up with the "break through" I had when I returned.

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