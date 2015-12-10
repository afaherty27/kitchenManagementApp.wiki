##Goals
1. Get foreign key between users table and user_role tables functioning
2. Have all database test classes completed
3. Have file upload for recipes completed
4. Start testing file upload classes
5. Integrate web service to email users for add, delete and update

##Progress
I have uploaded a file to the web server. I need to break up the class bit. but it is working.  Changing it around to remove the result page i used for testing, to display the same data.  


##Notes
Need to remember to check if jars that I import require other jars for dependencies

##Troubleshooting

###Issue
I was having some issues with my upload form, and obtaining the parameter values of the fields I needed to fill
the database with the required information.

###Solution
After some digging, I came across an article explaining my exact situation.

In my upload form, I have the following code:  
`<form class="form-horizontal" method="post" enctype="multipart/form-data" action="uploadRecipe">`

the `enctype="multipart/form-data"` was the culprit.

The @MultiPart annotation allows the servlet to recognize that multipart data is coming in.  This resolved the issue
I had, but I still need to research why it resolved it during break.

[Reference](http://stackoverflow.com/questions/2422468/how-to-upload-files-to-server-using-jsp-servlet/2424824#2424824)

##Issue 2
Just noticed the files getting uploaded are empty files. YAY!

## Solution 2
I was simply writing a new file to the server.  No file content was associated with it. Yesterdays 3am coding session was not as smooth as I thought, and I missed some key thought processes. Thanks to an [article](http://stackoverflow.com/questions/18664579/recommended-way-to-save-uploaded-files-in-a-servlet-application/18664715#18664715) on stackoverflow, I quickly got back on track, after finding the following code snippets:

`File file = new File(UPLOAD_DIRECTORY , fileName);`

       try (InputStream fileContent = filePart.getInputStream()) {

            Files.copy(fileContent, file.toPath(), StandardCopyOption.REPLACE_EXISTING);
        }

However, I have to restart the server to view these files now.
##Lessons Learned
I struggled for about an hour getting the upload to work, while also retrieving the information required
for the database.  I opened up my source code from last semester, and decided to abandon ship, and try with the code I had there, and utilized a few lines from the REFERENCE link I posted.  Within 45 minutes, I was uploading the file, and writing the details I will need to use later on to the database.  
Just because a file is getting has been loaded 