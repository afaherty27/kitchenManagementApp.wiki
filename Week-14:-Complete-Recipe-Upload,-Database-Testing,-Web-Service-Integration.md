##Goals
1. Get foreign key between users table and user_role tables functioning
2. Have all database test classes completed
3. Have file upload for recipes completed
4. Start testing file upload classes
5. Integrate web service to email users for add, delete and update

##Progress
I have uploaded a file to the web server. I need to break up the class bit. but it is working.  Changing it around to remove the result page i used for testing, to display the same data.  
Just noticed the files getting uploaded are empty files. YAY!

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

##Lessons Learned
I struggled for about an hour getting the upload to work, while also retrieving the information required
for the database.  I opened up my source code from last semester, and decided to abandon ship, and try with the code I had there, and utilized a few lines from the REFERENCE link I posted.  Within 45 minutes, I was uploading the file, and writing the details I will need to use later on to the database.