# Reference Manager PetDB
Added by Leslie Hsu, last edited by Leslie Hsu on Feb 26, 2014  
A new Reference Manager will be developed as part of the PetDB database. This will eliminate a duplication in the workflow with the EndNote file, the PetDB Reference Table, and the public-facing web display. The Reference Manager will have the following components

Assign and keep track of paper numbers to references
Keep track of reference information in real time as Data Managers edit it
Public facing view of references and status
JIRA ticket: PET-145

# Time Line
Y3 Q1: Develop specifications and mockups 
Meeting held on 12/18/2012, present: KL, LS, BHC, AJ, TR, EJ, some notes entered below under "specifications"
Y3 Q2: Develop prototype
Y3 Q3: Finish moving "ALERT" references from EndNote to PetDB
Specifications
Notes in green are from testing http://stg-db.earthchem.org:8080/earthChem/jsp/reference.jsf

# Wish list: 
* read in the .RIS files so that typing is not required (ability to populate metadata automatically by DOI (MGDS currently does this at http://www.marine-geo.org/tools/ref_submit.php ))
* I see this capability. Nice. Good error checking if DOI already exists Need a different method if DOI does not exist. (Oh, now I see that you type in a journal or title and then that begins a new entry)
* Show multiple (or full) reference table at once in the Admin tool (ref_num, author, title, status, status_comment)
* Good view now. Still needs re_num, author, status_comment
* Sort, filter, and find references quickly ((show full reference, then sort by ref_num, author, title, status, status_comment))
* Sorting good (by all columns showing now, add to new columns mentioned in 2a)
* Updates to STATUS (in queue, in progress, completed, alert) show up real time (or more real time) in user interface. (for accuracy - currently only quarterly)
Discuss this more, can't tell if it is implemented or planned.  
Admin tool has a log in so it records who has made changes - use GeoPass.  
From TR: "Instead of using GeoPass, can we use the same log-in for admin that we use for Drupal?"
any log-in planned?

## Fields to add later
start date
load date
Endnote column "cites?" (free text, 32 characters)
Endnote column "loading notes" (free text 1024 characters?)  (this is the same as Internal Comment)
Link to data manager email (for comments from user) 


From TR: "Can we link to info@ email instead of data manager email? It would also be nice to auto-populate the title, author, and ref number within the email so that DMs can immediately know which reference is being referred to."
n/a for this?

Build a whole new module on the PetDB interface to search publications
this would be a second step, in the future...

Search for a specific reference - improve capability to search for part of a name
Is a Search planned? Still really useful.

Export a list of citations for selected references. (This is a task done once a quarter, used to be done in EndNote.) The list is needed to put on this page: http://www.earthchem.org/recent/petdb. (Although there is an alternative to use the "Biblio" Module of Drupal, it may be better to have everything self-contained in this Reference Manager in order to prevent duplication of work.)## How this might work: ## Choose refernces by marking check boxes for selected references### Click a button for "export references" (so it looks like the list on http://www.earthchem.org/recent/petdb )### (can discuss this more)

Assigning the Ref_Num to a reference## have this done automatically for new things added to this reference manager
Links to other systems and other info

Possibly add links to JIRA and RT tickets that are related, that would put everything in one place and be good for organization.

Investigate links directly with JIRA for making new tickets.

Can the Award Tracker be linked to here (column for multiple award numbers, and link to Award tracker database (would require more specs))

author email correspondence address

Figure out how to sort on internal comment and other internal info (who is assigned to it)
Ability to output entire thing (or most fields) as excel. 

# Done:

## Fields to add Y3 Q1
status (public, controlled) in queue; in progress; completed; alert (see free text comment)
public comment (public, free text)

internal/private comment

Modify display of the list of references to include the two fields, status, comment (done)

## Y3Q3

From KL 5/6/2013: Maybe it will be the first major change for the PetDB interface to take the current reference search down and implement it in the correct way that a search by publication (author, year title) generates a list of references (not a list of samples) with the next step being 'get chemical data' from these papers (rather than getting data for all samples in these references).
 
The list of references returned from the search could be grouped by 'In PetDB', 'Coming Soon', 'Problems, not in PetDB'.

# Other Notes
Note, user feedback should be in a different database, pending approval by data manager.
Show distinction between original data vs updated data
Changes to the Chemistry table should be tracked. Chemistry History Table might be involved.