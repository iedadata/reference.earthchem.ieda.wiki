copied from http://jira.iedadata.org/browse/PET-212 with some edits to remove redundancy and private information

Lulin Song   - 04/Nov/13 11:44 AM
Imported Bruce's source code into SVN staging repository. It is located at http://svn.geoinfogeochem.org/svn/staging/PetDBReference/ .
  
Lulin Song   - 04/Nov/13 11:53 AM
Added two files 'standalone.xml and applicationContext.xml' to doc directory. They describe how to set up the web app using 'datasource' from JBoss server. The original setup was set up by client configuration file.

Lulin Song   - 04/Nov/13 11:55 AM
Check out http://svn.geoinfogeochem.org/svn/staging/PetDBReference/ source code. Set up this web app on your local PC. To see if it works well. The brief documentation is located on 'doc' directory.

Baihao Chen   - 21/Nov/13 3:37 PM
JBoss 7.1 uses 2.3.1.GA of RestEasy http://sourceforge.net/projects/resteasy/files/Resteasy%20JAX-RS/2.3.1.GA/

Lulin Song   - 11/Feb/14 2:39 PM
The source code now is on Github. Here is the link. https://github.com/GeoSamples/reference.earthchem.ieda .

Annika Johansson   - 11/Feb/14 3:18 PM
AJ discussed with Lulin the need for one master file that can be edited by all Data Managers without downloading and uploading again, without having to worry about versioning. 
We need an easy system to keep track of references as they come out in the literature and before they are assigned a JIRA ticket. 

Lulin suggested we create a file on GitHub, Need to discuss with KL & TR. 

Lulin Song   - 11/Feb/14 4:31 PM
To continue the Annika's comment, here is the an example, I created a file called 'reference-bookkeeping.txt', with assigned permissions data manager can login to Github and edit it simultaneously. see the link. https://github.com/GeoSamples/PetDB/blob/master/documents/reference-bookkeeping.txt

Lulin Song   - 12/Feb/14 12:17 PM - edited
I moved Github repository to SSH git@github.com:earthchem/reference.earthchem.ieda.git or URL https://github.com/earthchem/reference.earthchem.ieda . It no longer belongs to GeoSamples but EarthChem organization. 
The source code is public on Github. But the web app is running on staging server. We can make web app with limited access (only accessible from LDEO network). 
http://stg-db.earthchem.org:8080/earthChem/jsp/reference.jsf

Baihao Chen   - 19/Feb/14 1:41 PM
Modified delete function which will include removing data from reference table and created PRC_DEL_REF_TABLE procedure (see PRC_DEL_REF_TABLE.sql) in both loadpetdb and loadpetdb-vm for this feature. In order to enable "Delete" button", user has to select a row first. I checked in the modified files.

Baihao Chen   - 19/Feb/14 2:09 PM
Renamed the stored procedure as "PRC_DEL_REF_CASCADE" and checked in the modified file.

Baihao Chen   - 20/Feb/14 3:40 PM
Reduce width of this web page and add Jquery Themeroller (CSS) to this page (see reference.png)

Leslie Hsu   - 24/Feb/14 9:45 AM
Hi, I took a look at this today and pasted the notes under the "Specifications" section of http://wiki.iedadata.org/display/GFG/Reference+Manager+PetDB 
I think it is a great start. Hope the notes are useful, they can serve as basis for discussion, not the "final say".

Lulin Song   - 24/Feb/14 3:36 PM
Created two issues on Github. One issue is the bug within 'Add' button. One issue is to add new function that the reference app should have a way to enter reference information when DOI does not exist (Leslie bring this up). The second issue is assign to Bai. 
Lulin is working on Login feature.

Leslie Hsu   - 25/Feb/14 12:02 PM
another functionality added it as #10 at  http://wiki.iedadata.org/display/GFG/Reference+Manager+PetDB 
 "Export a list of citations for selected references." 

There might be some ready-made code to do this out there, I am not sure. We can discuss #10 as it is a little hard to describe by just typing. Thank you.

Baihao Chen   - 27/Feb/14 1:10 PM
Modified "Add" function and allow user to enter reference information in the case that DOI does not exist.

Lulin Song   - 27/Feb/14 3:46 PM
I just deployed a newer version for testing and changed configuration of the web app. Please use this URL http://stg-db.earthchem.org:8080/earthChem/reference.xhtml . It is less Java code style. Here are changes for this version. 
1. Color theme changed 
2. Header line added. 
3. Add function changed. 
4. Delete function is added. It will delete everything including reference entry in reference table. 
There are other items in DM notes. Recommend DM meeting to discuss what feature are must have so we can plan when to replace Endnote.

Annika Johansson   - 27/Feb/14 3:59 PM
I think we need to have a field of "Internal Note" where we make comments the outside world cannot see

Lulin Song   - 04/Mar/14 2:49 PM
Summary of JOSSO login set up failure. 
JOSSO has two versions, 1 and 2. The geopass uses JOSSO 1. From JOSSO official online document, JOSSO 1 works with JBoss AS 7 but we uses JBoss eap 6.2. JOSSO 2 does not works with JBoss eap 6.2 either. There're many failure reports on setting up JOSSO with JBoss eap 6.2 . I have followed some suggestions from JOSSO forum to try to make it work with JBoss eap 6.2 but did not success. So we need to wait until all bugs are fixed for JBoss eap 6.2 then we can use JOSSO again. 

For now I am going to use our database to set up login for this web app.

Lulin Song   - 06/Mar/14 4:02 PM
JBoss server configuration is modified. The file jdbc.properties is removed so programmer will have no chance to check in sensitive information to Github. The security is improved.

Baihao Chen   - 28/Mar/14 12:54 PM
Add logout function to reference web app (see ref_logout.png). When user clicks "Logout" button, the session will be invalidate and redirect to login.xhtml.

Baihao Chen   - 28/Mar/14 1:34 PM
 I tested session-timeout setting. It is working. The current setting is 1 minute.

Lulin Song   - 31/Mar/14 2:37 PM
The login/logout is set up for testing. I will email the login/password to data manager in separated email. 
http://stg-db.earthchem.org:8080/earthChem/faces/reference.xhtml 
We need to discuss when this app can formally be used. 

Baihao Chen   - 01/Apr/14 2:10 PM
1. Updated UI to Primefaces 4.0 version. 
2. Added Serializable to all backing beans. 
3. Added column Reference Number to browse Reference. 
4. Added "internal comment" field to View/Edit/Add page.

Annika Johansson   - 01/Apr/14 3:46 PM
Tested "View/Edit "Add" and "delete' functions by clicking on them. 
When adding new DOI and press save the same screen just stays in view, there is no confirmation that it ahs been saved, or way to get back to main list other than closing the window using "x' 
Checking back to main list see no change in the number of references, so the one I tried to add did not get added.

Annika Johansson   - 02/Apr/14 1:59 PM
Tested again. Programming works well. Net work causes connection issues

Baihao Chen   - 09/Apr/14 11:32 AM
Add citation function (see citation.png). To enable Citation button, user must select one row at least.

Lulin Song   - 09/Apr/14 12:10 PM - edited
After clicking two references are selected then clicking 'View/Edit' or 'Delete' will show an error message. 
1. Is it possible to say 'Error' instead of 'Validation Error' when 'View/Edit' is clicked? I was confused. 
2. Is it possible to allow multiple references deletion instead of error message?

Baihao Chen   - 09/Apr/14 4:04 PM
1. Allow multiple Row deletion. User need to confirm before deleting (see delete.png). 
2. When user selects multiple rows for View/Edit, an error message "Error: You can only select one row for View/Edit!" will be shown.
Lulin Song   - 09/Apr/14 5:01 PM
The new features (Citation button, multiple references deletions, etc.) are deployed to staging server. Data managers, please test.

Megan Carter   - 10/Apr/14 8:47 AM
Citation button works, but doesn't include the volume or issue.

Annika Johansson   - 10/Apr/14 9:41 AM
-Added a missing DOi to Ref 500 
-Tested changing "Status" from "completed" to "In Progress" and back to "Completed" again. 
--If use Filter to select Ref you can chose multiple refs. If click one ref then search for another ref not on that part of the page list it does not capture more refs.

Annika Johansson   - 10/Apr/14 9:52 AM
FORMAT: we should keep as Author, Year, Title, Journal, doi 
OUTPUT should give the Ref nr on the left of the "Citation" list rather than just ordering 1, 2, 3 etc. 
CLEARING LIST: when refs are checked and then unchecked the system still keeps unchecked refs in memory

Annika Johansson   - 10/Apr/14 10:48 AM
AJ, KL, BH, LS agree that ciation format will be: 
 Author, X., Year, Title, Journal, Volume, DOI

Baihao Chen   - 10/Apr/14 3:54 PM
1. Update citation contents (see citation2.png); 
2. Hide background when confirm deletion (delete2.phg); 
3. Allow user to view total records in db on one page (paginator.png). The max rows per page will be dynamically updated based on currently total records in db.

Lulin Song   - 10/Apr/14 4:12 PM
Bai's implementations are deployed to staging server. Data managers, please test it again. http://stg-db.earthchem.org:8080/earthChem/faces/reference.xhtml LS

Annika Johansson   - 10/Apr/14 4:53 PM
Tested. 
Set to "see all" and selected multiple refs by clicking on check box and then "Citations" 
Also tried selecting multiple refs using search box to eneter ref nrs and then "Citations" 
Both functions work

Baihao Chen   - 11/Apr/14 12:12 PM
Modify citation format (order by author and display reference number). Add "Reset" button to unselected all items.

Baihao Chen   - 11/Apr/14 2:36 PM
Update: 
1. Reduced citation window width; 
2.Add tracking function of selected items for citation to avoid losing memory for previously selected item when filter reference number.

Leslie Hsu   - 15/Apr/14 1:52 PM
We had a meeting today, LS, BC, AJ, MCT, LH, and we decided that this is ready to move to production.

Lulin Song   - 16/Apr/14 1:39 PM
On staging server, Ed updated JBoss Server from 6.1 to 6.2. Lulin updated configuration for JBoss 6.2. The the PetDB reference DOI look up is at 
http://stg-db.earthchem.org:18080/earthChem/faces/reference.xhtml 

please notice the port number is changed. Please test it.

Annika Johansson   - 16/Apr/14 4:42 PM
Tested.

Lulin Song   - 21/Apr/14 12:31 PM
Ed have installed JBoss 6.2 on production server. I have configured the server and set up the program on production server. Here is the link on production. 
http://prod-db.earthchem.org:8080/earthChem/faces/reference.xhtml 
It connects to loadpetdb database. 

Lulin Song   - 21/Apr/14 12:32 PM
Please test it on production.

Annika Johansson   - 21/Apr/14 2:08 PM
Tried entering new ref (DOI:10.1016/j.jseaes.2014.04.001). 
System auto fills citation info but does not provide a Reference NR. 
I thought this was going to be automatically assigned?

Lulin Song   - 21/Apr/14 2:15 PM
The reference number is assigned by database. It will be created after you click 'save' button. Once it is saved, view the same reference, you will see the reference number.

Annika Johansson   - 21/Apr/14 2:20 PM
Sorry if I was not clear: I tried that and got error " Validation Error:Ref Num is required"

Lulin Song   - 21/Apr/14 2:24 PM
Bai, Can you take a look? It seems this feature is broken now. It worked before. It is broken on both staging and production. Lulin

Baihao Chen   - 21/Apr/14 2:33 PM
When you add a new reference, RN must be entered by user (assigned by user). Here is the part of coding for saving new reference: 

if (this.isNew) { 
Integer refNum=reference.getRefNum(); 

if (refNum == null || refNum == 0) 
{ 
FacesContext.getCurrentInstance().addMessage(null, 
new FacesMessage(FacesMessage.SEVERITY_ERROR, 
"Validation Error:", "Ref Num is required")); 
validRefNum = false; 
} 
Lulin Song   - 21/Apr/14 2:43 PM
I remember we agree to automatically create ref_num by program or database. I just checked database. The ref_num is not auto-incremented. I remember wrong. But the program needs to be changed to find out the biggest reference number and fill in the web app. To ask user to fill in is not convenient since it is not easy to tell what is the biggest ref_num so far from web app.

Baihao Chen   - 21/Apr/14 2:50 PM
I will modified for adding new reference. Do we want to use for new reference number, sequence number or (max+1) ?

Lulin Song   - 21/Apr/14 2:55 PM
Annika, For this version, let's fill in reference number by hand. I also remember there is a back fill need for rejected papers. If those paper are assigned large number, then autofill ref_num will make big gap. So manually filling can take advantage of that. We can even fill current small gap too. You can sort reference number by 'clicking' on reference column name. 
Lulin

Annika Johansson   - 06/May/14 10:00 AM
I tested again using DOI lookup as well as manually adding a ref nr (Ref 2451). 
Is next step to import all the references in EndNote?

Annika Johansson   - 06/May/14 11:32 AM
Lelsie--not sure if I should assign to you or Megan or Merry. Lulin says we need to export a list from EndNote of all the rejected papers. I suspect this will take some doing as I'm not sure all rejected papers are tagged the same way. She needs a csv file including the comments of why rejected (if any). She will give this file to Bai.

Leslie Hsu   - 07/May/14 3:55 PM
Okay, the transfer of all EndNote data (Internal comment and Public Comment) is part of PET-148, I guess that is the next step here. I will make that a subtask of this ticket, then coordinate with Merry as we discussed at this morning's data manager meeting.

Leslie Hsu   - 01/Dec/14 5:06 PM
Reference Web app is implemented. All old information from EndNote is transferred over. Reference web app is now embedded in the workflow. 

Please close.
