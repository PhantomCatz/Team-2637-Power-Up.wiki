Create a repository on GitHub

Make sure to initialize with a readme.md and .gitignore file.  

[[https://imgur.com/BxgkoW5.png]]

Copy the URL, we'll need it shortly.

[[https://imgur.com/rdF4VXu.png]]

Open up Eclipse

[[https://imgur.com/Sv3Z3Re.png]]

Window -> Perspective -> Open Perspective -> Other -> Git -> Open

[[https://imgur.com/b2RJrkq.png]]

Select Clone a Repository

[[https://imgur.com/UerOiLm.png]]

Paste the URL that you copied a minute ago into the URL box -> Click Next

[[https://imgur.com/iuPOhHU.png]]

Click Finish

[[https://imgur.com/reSo6p2.png]]

The cloned repository should now be visible. 

Next we'll want to edit the .gitignore file so that we don't upload unnecessary files to GitHub

Expand Repository -> Expand Working Tree -> Right Click .gitignore -> Open in Editor

[[https://imgur.com/dWaBcXr.png]]

If you selected the java option for the .gitignore file during repository creation, your file will look like this:

[[https://imgur.com/KorvHym.png]]

replace the contents of the .gitignore file with the following:

```
# WPILib
bin/
build/
dist/
sysProps.xml
workbench.xmi

# IDE
*.ipr
*.iml
*.iws
out/
tmp/
.settings/
.loadpath
.project
/.idea
.classpath
build.xml

# Toast/GradleRIO
run/
.gradle/
gradle/.launch/

# OS Files
.DS_Store
.DS_Store?
._*
.Spotlight-V100
.AppleDouble
.LSOverride
.Trashes
ehthumbs.db
Thumbs.db

# backup files
*~

# directory for XML generated after running junit tests through ant
junit/
```

(I compiled this list from different posts on Chief Delphi and r/FRC)

Save the changes made to the .gitignore file with `ctrl + s`

Next we'll want to create a new project

File -> New -> New Project

[[https://imgur.com/yQHwSGw.png]]

Expand WPILib Robot Java Development Folder -> select Robot Java Project -> Click Next

[[https://imgur.com/9jC8ebs.png]]

Name the New Project (it can be the same as the repository) -> Select Iterative Robot -> Click Finish

[[https://imgur.com/pjNE8Q4.png]]

Now that we have a new Project, we need to link it to the cloned repository

Right Click the Project Folder -> Team -> Share Project

[[https://imgur.com/F1TJdAz.png]]

Select the Cloned Repository Folder in the Repository Drop-Down -> Click Finish

[[https://imgur.com/DeKJlqv.png]]

Finally, we'll want to commit and push the new project to the online repository.

Go to the Git Staging tab (Window -> Show View -> Git Staging)

This is the interface used to commit and push code to the online repository. At this point it should look like this:

[[https://imgur.com/6wBw4QK.png]]

The files listed in the unstaged changes are those that have been modified and do not match those in the repository.

Let's add these files to the staged changes list.

[[https://imgur.com/6wBw4QK.png]]

The files listed in the staged changes are those that we want to commit to the repository.

Add a quick description of what changes were made in the Commit Message box. Also be sure fill in the Author and Committer fields so that there's a record of who did what and when.

[[https://imgur.com/0Mjw62S.png]]

When you're ready, click `Commit and Push`. It will prompt you to enter your GitHub username and password, unless you have them stored. You can also use the email address that's tied to your GitHub account instead of your username.

The repository is now ready to go.