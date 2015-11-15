This is where my troubleshooting attempts will be documented

#10/18
##Problem
App would not request authorization for roles other than "chef"
##Troubleshooting Process

#10/14
##Problem
Upon submitting the new user form, I received a HibernateException.

##Troubleshooting Process
1. Check that nothing was broken by using the main method testing class I created.
2. Place the entity XML pages within the package rather than the src root.
3. Add the hibernate3.jar to the build artifact

##What Was Learned
When adding new jars to the project, take a few seconds to check if they need to be added to the artifact