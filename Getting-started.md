If you are new to git and git workflows we have set up a sandbox repository for you to play with.  It is a place to safely make mistakes and we encourage you to use it.
We have general instrutions to help you get started with git.[Sandbox wiki](https://github.com/openelisglobal/openelisglobal-sandbox/wiki/Git-skills-for-openELIS-global)
If you find errors or have insights to ease the pain please let us know.

## Resources

[Crash course for SVN users](http://git.or.cz/course/svn.html)

[Long version Git Book](http://git-scm.com/book)

[Github Cheatsheet](https://docs.google.com/file/d/0B_nkvGpYalKAYjljYmEwYzUtM2I1Zi00OTk0LTgwMDMtYTQwMjZiOTQzMzFh/edit?usp=sharing)

[Get, fetch and merge](Video Demo from OpenMRS folks:  http://www.youtube.com/watch?v=x5OJvil1HE8)

[Branching strategy](http://nvie.com/posts/a-successful-git-branching-model/)

[Git tutorial](http://gitimmersion.com/)

[Official GitHub teaching site] (http://teach.github.com)

[Git made my life a living nightmare, what should I do] (http://justinhileman.info/article/git-pretty/git-pretty.png)

### OpenMRS Experience

[Video Demo](http://www.youtube.com/watch?v=x5OJvil1HE8)

https://wiki.openmrs.org/display/docs/Migrating+to+Git

https://wiki.openmrs.org/display/docs/Git+for+SVN+Users

https://wiki.openmrs.org/display/docs/Using+Git

https://wiki.openmrs.org/display/docs/Migrating+to+Git#MigratingtoGit-NamingConventions

## OpenElisGlobal (Git) Setup

If you are not familiar with git follow these steps in the [Sandbox](https://github.com/openelisglobal/openelisglobal-sandbox) The following are for the sandbox, once you are comfortable, repeat these steps with  [production code](https://github.com/openelisglobal/openelisglobal-core) instead of the sandbox repository.  

1. Get a copy of the code to work with

     a. Create a Github.com account if you do not have one

     b. Go to [openelisglobal sandbox] (https://github.com/openelisglobal/openelisglobal-sandbox)

     c. Fork the repository into your new github account

     d. Clone the repository that you just created in your Github account onto your desktop.  On your local machine your -fork will be known as the 'origin' repository.

     e. Setup your Eclipse workspace [see detailed explanation below] (#eclipse)

This cloned repository is what you develop your new feature in.  Typically you will develop small fixes and features in the "develop" branch.  For more significant features or changes you should create a branch and name it something related to the feature following our [branching model] (http://nvie.com/posts/a-successful-git-branching-model/)

To set the original repository [sandbox] (https://github.com/openelisglobal/openelisglobal-sandbox) or [production] (https://github.com/openelisglobal/openelisglobal-core)  as the "upstream" repository, you issue the command 

    git remote add upstream https://github.com/openelisglobal/openelisglobal-sandbox

 (or use the Eclipse plugin tools "Team > Fetch from upstream".  By default the plug-in will have stored the origin of the repository, in this case the repo that you cloned from in your Github home directory).
 
When you commit, you are commiting to your local cloned copy of the repository
 
When your feature development is complete you push the changes from your local repository to your copy of the repository in your account on Github.com using the command 

    git push origin

(origin should be set to your github.com copy of the repository.  Or, use the Eclipse plugin tools "Team > Push..." (confirm that Push is configured to use your Gtihub.com repo)

Once your changes have been pushed to the repository in your Github.com account, you can then issue a "pull request" to request that the changes be merged into the "upstream"/original repository

## Detailed Eclipse setup (with EGit plugin installed)<A name="eclipse"> 

1. Clone the repository:
   Use [sandbox example first] (https://github.com/openelisglobal/openelisglobal-sandbox)
   Save the cloned git directory structure to your workspace
   a. From your Eclipse work-space directory
   
   ` git clone https://github.com/your-github-account-name/openelisglobal-sandbox.git `

2. In eclipse create a new project

    a. New > Dynamic Web Project

    b. Uncheck "Use default location" and browse to the location of the git clone and then down one sub-directory to  "app".  The "app" directory is the root of the Dynamic Web Project.

    c. Dynamic web module version should be set to 2.5

    d. Choose a new Project name (for this example we will use "OESandbox") and then click "next". The wizard should find the "src" directory and the default output folder "build\classes"

    e. Click next.  On the Web Module config page, make sure the Context root is set to the name you selected and the Content directory is set to WebContent.  

    f. Uncheck the "Generate web.xml deployment descriptor".

    g. Click Finish.

3. Right click on the new project in the Project Explorer (or Project > Properties) and click "Java Build Path" in the Properties dialog and configure the build path

    a. Make sure that OESandbox/src is entered in the box labeled "Source folders on build path" under the "Source" tab.  If it is not there by default, then click "Add Folder" and add it as an entry.

    b. At the bottom of the "Source" tab page, verify that "OESandbox/build/classes" is entered as the "Default output folder".

    c. Click the "Libraries" tab.  If there is not a "Web App Libraries" group, or if there is and it is empty of jars, then click "Add JARs...".  Navigate to "OESandbox > WebContent > WEB-INF > lib" and select all jars in the directory and add them to the project.

4. Switch to the development branch for adding features and fixing bugs
  
    a. Right click on the OESandbox project and select Team > Switch To > Other...  A dialog box will appear titled "Branches".  Open the "Remote Tracking" folder and choose "origin/develop" then click the "Checkout" button.  Another dialog box will appear asking for you to choose how you would like to checkout the remote-tracking branch.  Choose "Checkout as New Local Branch".

5. Create a project for liquibase and future database upgrades

    a. Right click on the new project in the Project Explorer (or Project > Properties) and click "New Project...".  Find the "General" folder. Open it and select "Project".

    b. Name the project "openElisGlobal-liquibase".

    c. Uncheck "Use default location" and browse to the location of the git clone and then down one subdirectory to  "liquibase".  The "liquibase" directory is the root of the New Project.

    d. Click "Next" (there are no referenced projects) and then click "Finish".

    e. Follow the instructions to update your local database with liquibase located here:

    https://code.google.com/p/openelisglobal/source/browse/wiki/Liquibase.wiki?spec=svn118&r=118

6. Return to the Dynamic Web Project (OESandbox in this case) and edit the context.xml file

    a. Open the OESandbox application and navigate to OESanbox > WebContent > META_INF.  Right click on META_INF and select New > File.  Name the new file "context.xml" and paste the following into the content of the file and save it: 

Note: You will need to edit the "url" attribute to match your database.  In this example postgresql is listening to the default port and the name of the database is "htlnsp".

    <Context path="openElisGlobal">
        <Resource auth="Container" 
            driverClassName="org.postgresql.Driver" 
            maxActive="20" maxIdle="10" maxWait="-1" 
            name="jdbc/LimsDS" 
            password="clinlims" 
            type="javax.sql.DataSource" 
            url="jdbc:postgresql://localhost:5432/htlnsp" 
            username="clinlims"/>
    </Context>

Note: These directions assume that you have a tomcat server already configured within Eclipse.  Add OESandbox to your Tomcat server and build the project.  At this point everything should work.

git://github.com/openelisglobal/openelisglobal-core.git


IDE integration
From openMRS https://wiki.openmrs.org/display/docs/Git+IDE+Integration
Experimenting with git and github