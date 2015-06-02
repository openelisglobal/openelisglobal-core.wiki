Liquibase is a tool that allows us to apply database changes in an orderly and traceable manner.  It is a developer and a deployment tool, not a runtime tool.  The official site is [http://www.liquibase.org/](http://www.liquibase.org/)  **We are using version 1.9.5** and it is not likely that we will upgrade to a more recent version

##Running Liquibase

The tool should be run from ...\openelisglobal-core\liquibase as:
`java -jar .\lib\liquibase-1.9.5.jar --contexts=<NameOfContext> update`

The 'contexts' option lets you apply site specific change.  Currently there are 6 contexts:  

* haiti 
* haitiLNSP 
* CDIRetroCI
* CI_IPCI 
* ci_regional 
* ciLNSP
* Kenya

Using liquibase this way assumes that liquibase.properties is configured correctly.  Before you run the commands for the first time review that file and make sure that the name of database being updated is correct and the name and password are like wise correct

If you get an error message saying that check-sums do not match see the UTF-8 note at the bottom of the page

==1.9.5 notes==

users etc are listed in liquibase.properties

   1. The 'remarks' attribute does not seem to work for postgres
   1. The inline constraints do not seem to work in the 'Add Column' context.  The work around is to make the constraints a separate task in the change set
   1. The graphical tools are sort of flacky, even the !IntelliJ one which is currently the most stable 

==Using contexts==
Contexts allow change sets to be applied conditionally.  To use a context:
   1.  Add optional context to change set i.e. {{{<changeset id ="1" author="bob" context="ProjectA" >....</changeset>}}}
   1. Add the context to the command line i.e. {{{java -jar .\lib\liquibase-1.9.5.jar --contexts=ProjectA update}}}
   1. using {{{runOnChange="true"}}} is good to use in case someone edits the changeset, you'd like the changeset to run again and you can run it again. For example this is a good attribute to use when there is a precondition that verifies when to re-run the changeSet or when there is no changeset no harm will result if you rerun the changeset (eg. and update with a where clause).
   1. using {{{runAlways="true"}}} is not a great switch, because debugging changesets with a command line option of updateSQL (to show what SQL would be run) will become cluttered by redundant SQL.

===Gotcha===

Because the context is not specified the following seems as though it should not apply the ProjectA changeset: {{{java -jar .\lib\liquibase-1.9.5.jar  update}}} however.... it does.  It is documented but it is not obvious.  *If the context is not specified on the command list then all change sets are applied*

We have come up with a workaround to restore the expected behavior,  we added an empty contexts to {{{liquibase.properties}}}.



===Three different openElis Contexts and Databases to Update===

The following is a convenient list of commands for updating the various types of databases. In the following examples, the names of your databases may be different.  Default user name etc. are listed in liquibase.properties file.

All of the following commands are run from {{{database\liquibase}}} directory (as SVN would build it when you checkout the {{{database}}} project).

   ====Updating a Côte d'Ivoire LNPS Database====
   To update a Côte d'Ivoire DB, typically called *CDIRetroCI*, with the    *CDIRetroCI* context changes use:

   {{{java -jar .\lib\liquibase-1.9.5.jar --contexts=CDIRetroCI --url=jdbc:postgresql://localhost:5432/cdielis --logLevel=warning --defaultsFile=liquibase.properties   update}}}

   ====Updating a Haiti LNSP Database====
   To update a *haiti LNSP* DB which is typically name _lnsphaiti_ with the haitiLNSP context change sets use:

   {{{java -jar .\lib\liquibase-1.9.5.jar --contexts=haitiLNSP --url=jdbc:postgresql://localhost:5432/lnsphaiti --logLevel=warning --defaultsFile=liquibase.properties update}}}

   ====Updating a Haiti Clinical Database====
   To update a (clinical) *Haiti* DB which is typically named _clinlims_  with all haiti context changes use:

   {{{java -jar .\lib\liquibase-1.9.5.jar --contexts=haiti --url=jdbc:postgresql://localhost:5432/clinlims --logLevel=warning --defaultsFile=liquibase.properties update}}}


==Using functions in SQL statements==
Some operations such as inserting the current date into a new table row are done using functions.  Functions can be used as values in insert statements.  The only tricky part is when a quoted string is needed as part of the function.  The following will work and although it may not be apparent there are spaces on either side of the ')'.  Without the spaces the character is dropped. 
{{{
<insert>   
   <column name="id" valueNumeric=" nextval( 'organization_type_seq' ) " />
   <column name="short_name" value="Centerredre"/>
   <column name="description" value="Centerr or Service Organization"/>
   <column name="name_display_key" value="db.organization.type.name.center"/>
   <column name="lastupdated" valueDate='now()' />
</insert>
}}}

==Troubleshooting liquibase SQL==
Normally liquibase will only report success or failure on updates.  If there is an error then rerunning the update with If you run liquibase with {{{--logLevel=warning}}} it will give you more information about the error

==Troubleshooting liquibase SQL statements in PGAdmin==
Just to make trouble shooting the liquibase errors easer and not have
to fully qualify tablebase names if you add the following at the top
in pgAdmin SQL view then it will be the same as what liquibase does

{{{SET search_path TO clinlims;}}}

==What are all the steps to create a new table?==

An attempt at all the steps for creating a table can be found in the page [[CreatingANewTable]].  This page also contains many general comments about using Liquibase.
Note: if you use SQL Pwower Architecture it will generate tables for you.

==How to use CSV files for loading data==

For large amounts of data it is convenient to use csv (comma separated values) into the database.  The drawbacks are that:
   *  The data in the csv file can change and liquibase will not know to flag it or rerun it etc....
   *  Some of what you get from liquibase is clarity in the xml file, you will lose this in the csv file and the chance of error will be greater.

But given the convenience there are clearly times to use it.  There are two steps to using it:

  1. Adding the change set 
{{{
<changeSet author="paulsc" id="2"  >
     <loadData file="bob.csv" schemaName="clinlims" tableName="system_user_role" >
            <column name="role_id" header="role_id" type="NUMERIC" />
            <column name="system_user_id" header="system_user_id" type="NUMERIC" />
     </loadData>
</changeSet>
}}}

  2. The csv file (bob.csv)
{{{
role_id,system_user_id
18,25
19, ( select id from clinlims.system_role where name='ben' limit 1 ) 
}}}

This will insert two rows into the table, one with hard coded values and the other with a generated value.

Some notes:
   * Even though the columns in the table, the change set and the header are the same they are needed to map the type as NUMERIC.  Without the mapping they will default to STRING
   * The spaces around *(* and *)* are necessary
   * Do not leave spaces around the names in the header, the parser will include them in the name and the loadData action will not match the names correctly 

==Constraint Bug==
When you add a column adding a constraint as in 
{{{
<addColumn ...><column.....><constraints ..../></columns></addColumn>
}}} 

it fails silently.  You have to add the column and then the constraint as in: 
{{{
<addColumn ...><column...../></addColumn><addforgienKeyConstraint ..../>
}}} 

Note: Adding a constraint when you are adding a table works fine.

==UTF-8 issues==
If you are developing on a windows machine (or Linux with the LC_ALL, LC_CTYPE and LANG environmental variables not set correctly) then you may get check sum errors when you run liquibase.  The reason is that the check sum is dependent on the encoding and if the database you are updating was updated on a machine with a different encoding then the check sums will not match.  This has nothing to do with the database encoding, it is the encoding of the shell.

The fix for it is to set the encoding when you run liquibase.  As an example:

`java -jar -Dfile.encoding=UTF-8 .\lib\liquibase-1.9.5.jar --contexts=haiti update`

The key is `-Dfile.encoding=UTF-8`