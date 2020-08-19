# Introduction

The AncientMetagenomeDir is a project led by the [SPAAM community](https://spaam-workshop.github.io/#/). The Directory is accessed via [Github](https://github.com/SPAAM-workshop/AncientMetagenomeDir). This document is to serve as a guide to contributing to the Directory. To follow these instructions you will need:
* To have a Github account 
* To be logged into that Github account 
* Be a member of the SPAAM-workshop organization
  * Contact any of the coreteam (@spaamworkshop/ancientmetagenomicdir-coreteam) or James Fellows Yates (fellows@shh.mpg.de) to be added. 

## Slides
The slides linked below were created by James Fellows Yates. All the content in this document was created based on these slides and patient discussions with the SPAAM community - thank you all! 
* [A practical intro to Git(Hub) slides](https://hackmd.io/@jfy133/H19kmDalw#/)
* [Pull Requests and Review slides](https://hackmd.io/@jfy133/B156Z2mfP#/)


***


# Selecting and assigning publications
Samples to be added to the AncientMetagenomeDir must be from published studies, and should only include sample level information. Preprints often have not made data available and we make the assumption that peer-review has correctly evaluated any submitted metagenome as valid. Samples must also be accessible on public databases (e.g. EBI ENA or NCBI SRA).
If you are contributing already published work by others, rather than your own papers, there is a list of published works which are yet to be added to the AncientMetagenomeDir under the [Issues tab](https://github.com/SPAAM-workshop/AncientMetagenomeDir/issues). Here, you can select papers and assign it to your account:


_insert 1.png_

***

# Preparation

## Making a new branch
To begin the process, make a branch that is identical to the master branch which you will edit without impacting the master branch (for an explanation of branches, see the slides linked above). To make a new branch go to the [<> Code tab](https://github.com/SPAAM-workshop/AncientMetagenomeDir/tree/master), by default you will end up at the master branch. Click on the master button and type in the Find or create a branch… bar. Here you can check the paper doesn’t already have a branch (if it does, you need to contact the assignee and check they are happy to collaborate with you), and create a new one for the paper. For example, below I am creating a branch called Ferrari_2018, where I will add the metadata from [Ferrari et al. 2018](https://www.mdpi.com/2073-4425/9/9/436):

_insert 2.png_

## Excel set up
Now you have made the branch make sure you are in it by checking what is written in the Grey Box as shown below:

_insert 3.png_

Within the branch you have created, navigate to the subdirectory the paper has been assigned to. This will be one of the following:  
* ancientmetagenome-anthropogenic
* ancientmetagenome-environmental
* ancientmetagenome-hostassociated 
* ancientsinglegenome-hostassociated 

If you’re not sure you can check this by looking at the labels assigned on the Issues tab.

When in the correct directory, select the .tsv file for this category. Below you can see that I am in the Ziesemer-2015 branch and I am looking at the .tsv file for the ancientmetagenome-hostassociated category:

_insert 4.png_

Click the little pencil icon at the top of the tsv, when you hover over the right icon it will say “Edit this file”: 

_insert 5.png_

This will open up the tsv table in its raw form, copy the first line (make sure you copy all of the first line - scroll right!)

_insert 6.png_

Paste this line into a new excel workbook, this is where we will record all the information for easier copying. In Excel you can then resize the columns and freeze the top row etc. - Whatever makes it easier to work. Then start adding the data entries. 

_insert 7.png_

***

# Collect metadata

If you haven’t already, go to the publication you are working on and have a quick read through, pull up the supplementary data etc. 
When filling in the data, each sample from the publication will get a new row. For guidance on what information to add to each column see the .README for a handy guide (each list (e.g. ancientmetagenome-anthropogenic) has its own .README so make sure you’re checking the right one). 

## Some tips
* Do not add spaces at the end of data entries, for example the geo_loc_name column is checked against a predetermined list of countries, so if you type “Netherlands ” rather than just “Netherlands” they’ll be an issue as it won’t match. 
  * To check the columns that must match a predetermined list see [AncientMetagenomeDir/assets/enums/](https://github.com/SPAAM-workshop/AncientMetagenomeDir/tree/master/assets/enums)

* Recording the site latitude and longitude can be a bit tricky if not recorded in the paper. Here’s what you should do if this is the case:
  * If there is a map of the site in the paper, try and approximate on Google maps (latitude, longitude): 
_insert 8.png_
  * If the site name is a local town, or the described site location is near a local town click in the middle of that area and only record the latitude and longitude to 2 decimal places (we usually ask for 3 decimal places when location is well described). If only a very rough location is described or indicated on a map (e.g. a region), put the midpoint and use 2 decimal places

* All dates included will be recorded to the nearest 100 years BP. 
  * To help you with date conversions from those recorded in different formats, you can use this [Date Conversion tool](https://nikhausmann.shinyapps.io/BP_to_BC_and_more/) by Nik Hausmann. If you want to convert from AD (or CE) to BP then type the date as -BC. For example here I am converting 1700AD to BP: _insert 9.png_
  * When there is a date range given, I have been calculating the midpoint, and inputting that date into the tool linked above. For example, if the range is 1028 - 1172 CE, the mid point is 1100 CE. This is inputted into the Date Conversion tool under the BC to BP tab as -1100 BC which comes out as 850 BP. This would be rounded up to 900BP for the database.

* Be sure to record the correct archive_accession. Check out the .README where you’ll see a screenshot of where to find the secondary sample accession IDs within different databases. These  normally should be ‘SRA sample’ IDS (i.e. ERS or SRS for the ENA and NCBI SRA respectively), however please ask the coreteam if you are in doubt or have a different archive. Careful: You may have multiple ERS/SRS codes per sample as some people upload each library as a different ‘sample’. Always go with the sample accession rather than the run accession.

* If you have more than one sample (e.g. a tooth and bone, tooth and calculus, two teeth) taken from the same individual, this counts as two data entry rows - just make sure you have got the sample_name down accurately. 

_Some time later..._

Now all your data is added, your sheet should look something like this: 

_insert 10.png_

***

# Upload metadata 

Upload the data you have recorded to github by navigating to correct .tsv in the branch you created. Here, click the edit icon (as above) and simply copy the rows from your excel and paste into the .tsv (not the header row!). Here I have added Ziesemer2015 entries to the bottom of the ancientmetagenome-hostassociated.tsv:

_insert 11.png_

## Commit changes 

You then need to commit your changes, to do this use the commit box at the bottom of the edited .tsv, add some kind of header to the top smaller box (the lead author and date is probably the most sensible choice), you can also add additional comments if you want to. For example, maybe you are only committing half the samples at this point. Below I had encountered duplicated samples which I have flagged in this comments box:

_insert 12.png_

Click the green Commit changes button. You will then appear as a contributor at the top of the page (mini yay :tada: )

_insert 13.png_ 

## Update Change log

To keep track of which publications are included in particular versions we are keeping a change log. To update the CHANGELOG.md, navigate back to your branch (not the master branch!) and click on the CHANGELOG.md: 

_insert 14.png_ 

As before, click the little pencil to Edit this file: 

_insert 15.png_

Add the details of the publication you are working on to the bottom of the row following the same format as above. You need to include the first author surname, date and the DOI: 

_insert 16.png_

Commit this change just as you did above:

_insert 17.png_ 

## Update enumns

If you are recording a species, or material that has not been recorded before, you will need to add it to the predetermined list. Edit in the same way that you edited the CHANGELOG.md with the name of the new “thing” (species, material, etc.)

***

# Making a pull request 

So that your additions can be reviewed and merged with the main .tsv file, you need to make a pull request (sometimes called PR). If you have just committed, when you go to the pull requests tab you will see a banner detailing your branch, click Compare & pull request. 

_insert 18.png_ 

Then you will need to fill out a short form saying what you have done and summarising what information you are adding. Just put an x in between the correct square brackets (make sure there is no space: [x] and not [x ]): 

_insert 19.png_

Only fill the boxes to the Correction header. You can leave the box for "Does your PR pass validation checks?" blank 

Click Create pull request

## Pull request automatic checks

When you have made the pull request, automatic checks take place against AncientMetagenomeDir/assets/enums/, you can see the results of these checks at the bottom of your given PR page or you can go back to the Pull requests tab to check on their status. 

Here’s the bottom of the pull request: 

_insert 20.png_

Here’s the Pull requests tab: 

_insert 21.png_

You can see in the screenshot above that Ziesemer 2015 has a little red cross by its side. This means the checks have failed. Duggan2016 below, has a little green tick - the tests have passed. 


## Identifying problems and fixing failed checks
So what do you do when you have a little red cross?
To view the error (and then hopefully fix it) click on your branch under the Pull request tab. Here click on the Checks tab, then click check_dataset in the side bar shown below.

_insert 22.png_

This will take you to the Actions tab, from here expand check_dataset and click on the bar below. In my example below, I clicked on ancientMetagenomeDirCheck. This will open up some code in the right hand window:

_insert 23.png_

Look for the line which gives a ValidationError, here it will explain what is wrong. In the example here ‘dental calculus ‘ is not a recognised term. This is because the entry in AncientMetagenomeDir/assets/enums/ lists ‘dental calculus’ with no space at the end! 

_insert 24.png_

To fix this, we need to go back to the .tsv and delete that extra space with a new commit. When this is done do not make another pull request, instead go back to the Pull request tab where the checks will be automatically run again (i.e. github assumes anything on your branch is a part of the PR, so changes after opening of the PR are automatically updated).
If you have an orange dot, it means the checks are running:

_insert 25.png_

After the checks, if you get another red cross, repeat the steps in “Identifying problems and fixing failed checks” , until you get a green tick to say you have passed all the checks: 

_insert 26.png_

***

# Request reviewers

The final step is to request reviewers, click on your pull request and then click the little cog next to Reviewers on the right hand banner. To find reviewers, post a message in the slack group and find a willing volunteer! To add reviewers simply click their names in the drop down box shown below. If in doubt request @spaam-workshop/ancientmetagenomedir-coreteam.

_insert 27.png_

## Making reviewer requested changes

The reviewers will make comments on your data and add suggestions for changes, you can see how this looks here:

_insert 28.png_

Edit the .tsv file and commit the recommended changes. When these changes have been approved you can merge the pull request. To do this scroll down to the bottom of the Pull request tab and click Merge pull request

_insert 29.png_

Confirm the merge:

_insert 30.png_

When prompted then you can delete the branch you have been working on as all the information has been added nicely to the master branch.  

_insert 31.png_ 

Annndddd that's it! You made it!!! :tada: :star_struck: :star:
