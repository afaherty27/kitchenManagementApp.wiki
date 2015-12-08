##Goals
1. Complete CRUD operations for chef
2. Write tests for database related classes
3. Write unit tests for database related classes
4. Start recipe file upload.  (Goal: complete by 12/9)

##Progress
1. The chef role can now complete all CRUD operations.
2. Chef role can upload a recipe document to the webapp server

##Notes
I had a small issue with my delete modal firing off the servlet.  After rerouting the update servlet as the delete servlet, the problem persisted.  A quick look through my delete related classes, and I realized I had WebServlet annotation in my DeleteUserAction class that was creating the issue.  
After this project is complete, I will be looking into working with the modals more.  I originally wanted to have a delete and update button for each user, but could not get the users information I needed into the modal with the time restrictions I currently have.  Once the semester is completed, I will attempt to resolve this for my personal benifit.  
After meeting with my instructor last week, I have a new focus on this project, and things have been progressing fairly quickly, and without much issue.  As my original schedule has become irrelevant, I will be creating my wiki pages for the next few weeks to layout the goals I have for the project up until presentation time.
