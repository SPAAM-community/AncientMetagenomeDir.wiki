Originally written by Eleanor Green (@eg715), with contributions from the SPAAM Community

---

# Introduction

The AncientMetagenomeDir is a project led by the [SPAAM community](https://spaam-workshop.github.io/#/). The Directory is accessed via [Github](https://github.com/SPAAM-workshop/AncientMetagenomeDir). This document is to serve as a guide to contributing new publications to the Directory. To follow these instructions you will need:

* To have a Github account 
* To be logged into that Github account 
* Be a member of the SPAAM-workshop organization
  * Contact any of the coreteam (@spaamworkshop/ancientmetagenomedir-coreteam) or James Fellows Yates (fellows@shh.mpg.de) to be added. 

## Slides

The slides linked below were created by James Fellows Yates. All the content in this document was created based on these slides and patient discussions with the SPAAM community - thank you all! 
* [A practical intro to Git(Hub) slides](https://hackmd.io/@jfy133/H19kmDalw#/)
* [Pull Requests and Review slides](https://hackmd.io/@jfy133/B156Z2mfP#/)

***

# Selecting and assigning publications

Samples to be added to the AncientMetagenomeDir must be from published studies, and entries should only include sample level information. Preprints often have not made data available and we make the assumption that peer-review has correctly evaluated any submitted metagenome as valid. Samples must also be accessible on public databases (e.g. EBI ENA or NCBI SRA).
If would like to contribute already published work by others, rather than your own papers, there is a list of published works which are yet to be added to the AncientMetagenomeDir under the [Issues tab](https://github.com/SPAAM-workshop/AncientMetagenomeDir/issues). If the publication is not yet there (either under open or close issues), feel free to make an issue, and request feedback from (@spaamworkshop/ancientmetagenomedir-coreteam) so the community can evaluate if the publication is valid for inclusion.

Once a publication is approved, and you've selected a publication you would like to add, you can select papers and assign it to your account (so others know you're working on it!):

<p align=center>
<img src="https://raw.githubusercontent.com/SPAAM-workshop/AncientMetagenomeDir/master/assets/tutorials/step_by_step/1.png" width=75%>
</p>

***

# Preparation

## Making a new branch

To begin the process, make a branch that is identical to the <ins>master branch</ins>, which you will edit without impacting the <ins>master branch</ins> (for an explanation of branches, see the slides linked above). To make a new branch go to the [<> Code tab](https://github.com/SPAAM-workshop/AncientMetagenomeDir/tree/master). Click on the <ins>master</ins> button and type in the <ins>Find or create a branch…</ins> bar. Here you can check the paper doesn’t already have a branch (if it does, you need to contact the assignee and check they are happy to collaborate with you), and create a new one for the paper. For example, below I am creating a branch called <ins>Ferrari_2018</ins>, where I will add the metadata from [Ferrari et al. 2018](https://www.mdpi.com/2073-4425/9/9/436):

<p align=center>
<img src="https://raw.githubusercontent.com/SPAAM-workshop/AncientMetagenomeDir/master/assets/tutorials/step_by_step/2.png" width=75%>
</p>

## Excel/Spreadsheet set up

Now you have made the branch make sure you are in it by checking what is written in the grey box at the top of the page.

Within the branch you have created, navigate to the subdirectory the paper has been assigned to. This will be one of the following:  

* ancientmetagenome-anthropogenic
* ancientmetagenome-environmental
* ancientmetagenome-hostassociated 
* ancientsinglegenome-hostassociated 

If you’re not sure you can check this by looking at the labels assigned on the Issues tab.

When in the correct directory, select the <ins>.tsv</ins> file for this category. Below you can see that I am in the Ziesemer-2015 branch and I am looking at the <ins>.tsv</ins> file for the ancientmetagenome-hostassociated category:

<p align=center>
<img src="https://github.com/SPAAM-workshop/AncientMetagenomeDir/blob/master/assets/tutorials/step_by_step/4.png" width=75%>
</p>

Click the little pencil icon at the top of the <ins>.tsv</ins>, when you hover over the right icon it will say <ins>Edit this file</ins>: 

<p align=center>
<img src="https://github.com/SPAAM-workshop/AncientMetagenomeDir/blob/master/assets/tutorials/step_by_step/5.png" width=75%"
</p>

This will open up the <ins>.tsv</ins> table in its raw form, copy the first line (make sure you copy all of the first line - scroll right!). 

<p align=center>
<img src="https://github.com/SPAAM-workshop/AncientMetagenomeDir/blob/master/assets/tutorials/step_by_step/6.png" width=75%"
</p>

Paste this line into a new Excel workbook, this is where we will record all the information for easier copying. In Excel you can then resize the columns and freeze the top row etc. - Whatever makes it easier to work. Then start adding the data entries.

<p align=center>
<img src="https://github.com/SPAAM-workshop/AncientMetagenomeDir/blob/master/assets/tutorials/step_by_step/7.png" width=75%"
</p>

***
# Collect metadata

If you haven’t already, go to the publication you are working on and have a quick read through, pull up the supplementary data etc. 
When filling in the data, each sample from the publication will get a new row. For guidance on what information to add to each column see the <ins>README.md</ins> for a handy guide (each list, e.g. ancientmetagenome-anthropogenic has its own <ins>README.md</ins>, so make sure you’re checking the right one). 

## Some tips
* Do not add spaces at the end of data entries, for example the "geo_loc_name" column is checked against a predetermined list of countries, so if you type “Netherlands ” rather than just “Netherlands” they’ll be an issue as it won’t match. 
  * To check the columns that must match a predetermined list see [AncientMetagenomeDir/assets/enums/](https://github.com/SPAAM-workshop/AncientMetagenomeDir/tree/master/assets/enums)

* Recording the site latitude and longitude can be a bit tricky if not recorded in the paper. Here’s what you should do if this is the case:
  * If there is a map of the site in the paper, try and approximate on Google maps (latitude, longitude): 

    <p align=center>
    <img src="https://github.com/SPAAM-workshop/AncientMetagenomeDir/blob/master/assets/tutorials/step_by_step/8.png" width=50%>
    </p>

  * If the site name is a local town, or the described site location is near a local town click in the middle of that area and only record the latitude and longitude to 2 decimal places (we usually ask for 3 decimal places when location is well described). If only a very rough location is described or indicated on a map (e.g. a region), put the midpoint and use 2 decimal places

  * If just a Country is listed as the sample location with no further information, input the coordinates of the middle of that particular Country but with no decimal places

* All dates included will be the uncalibrated radiocarbon dates recorded to the nearest 100 years BP. 
  * To help you with date conversions from those recorded in different formats, you can use this [Date Conversion tool](https://nikhausmann.shinyapps.io/BP_to_BC_and_more/) by [Nik Hausmann](https://twitter.com/NiklasHausmann). With this tool you can easily convert BC (or BEC) and AD (or CE) dates to BP. It's brilliant! 

  * When there is a date range given, I have been calculating the midpoint, and inputting that date into the tool linked above. For example, if the range is 1028 - 1172 CE, the mid point is 1100 CE. This is inputted into the Date Conversion tool under the AD to BP tab which comes out as 850 BP. This would be rounded up to 900BP for the database.

  * For samples more recent than 1850, the age should be assigned as 100BP, e.g. something dating to 1944 would be assigned as 100BP

  * If the sample age is not reported, this sample should **not** be included. This is particularly relevant to sediment studies - taking a midpoint between two dated layers is not sufficient due to bioturbation

* Be sure to record the correct <ins>archive_accession</ins>. Check out the <ins>.README</ins> where you’ll see a screenshot of where to find the secondary sample accession IDs within different databases. These  normally should be ‘SRA sample’ IDs (i.e. ERS or SRS for the ENA and NCBI SRA respectively), however please ask the coreteam if you are in doubt or have a different archive. **Careful:** You may have multiple ERS/SRS codes per sample as some people upload each library as a different ‘sample’. If this is the case be sure to include all the sample accessions comma separated list: ERRXXXX,ERRXXXXX,ERRXXXX. Always go with the sample accession rather than the run accession.

* If you have more than one sample (e.g. a tooth and bone, tooth and calculus, two teeth) taken from the _same_ individual, this counts as _two data entries_ on two separate rows - just make sure you have got the <ins>sample_name</ins> down accurately. 

_Some time later..._

Now all your data is added, your sheet should look something like this: 

<p align=center>
<img src="https://github.com/SPAAM-workshop/AncientMetagenomeDir/blob/master/assets/tutorials/step_by_step/10.png" wdith=75%>
</p>

***

# Upload metadata 

Upload the data you have recorded to Github by navigating to correct <ins>.tsv</ins> in the branch you created. Here, click the <ins>edit</ins> icon (as above) and simply copy the rows from your Excel and paste into the <ins>.tsv</ins> (don't copy the header row!). Here I have added Ziesemer2015 entries to the bottom of the <ins>ancientmetagenome-hostassociated.tsv</ins>:

<p align=center>
<img src="https://github.com/SPAAM-workshop/AncientMetagenomeDir/blob/master/assets/tutorials/step_by_step/11.png" width=75%>
</p>

## Commit changes 

You then need to commit your changes, to do this use the commit box at the bottom of the edited <ins>.tsv</ins>, add some kind of title to the top smaller box (the lead author and date is probably the most sensible choice), you can also add additional comments if you want to. For example, maybe you are only committing half the samples at this point. Below I had encountered duplicated samples which I have flagged in this comments box:

<p align=center>
<img src="https://github.com/SPAAM-workshop/AncientMetagenomeDir/blob/master/assets/tutorials/step_by_step/12.png" width=75%>
</p>

Click the green <ins>Commit changes</ins> button. You will then appear as a contributor at the top of the page (mini yay :tada: )

<p align=center>
<img src="https://github.com/SPAAM-workshop/AncientMetagenomeDir/blob/master/assets/tutorials/step_by_step/13.png" width=40%>
</p>

## Update Change log

To keep track of which publications are included in particular releases of AncientMetagenomeDir. we are keeping a change log. To update the <ins>CHANGELOG.md</ins>, navigate back to your branch (not the master branch!) and click on the <ins>CHANGELOG.md</ins>: 

<p align=center>
<img src="https://github.com/SPAAM-workshop/AncientMetagenomeDir/blob/master/assets/tutorials/step_by_step/14.png" width=75%>
</p>

As before, click the little pencil to <ins>edit</ins> this file: 

<p align=center>
<img src="https://github.com/SPAAM-workshop/AncientMetagenomeDir/blob/master/assets/tutorials/step_by_step/15.png" width=75%>
<p>

Add the details of the publication you are working on to the bottom of the row of the given list, following the same format as above. You need to include the first author surname, date and the DOI: 

<p align=center>
<img src="https://github.com/SPAAM-workshop/AncientMetagenomeDir/blob/master/assets/tutorials/step_by_step/16a.png" width=75%>
</p>

Commit this change just as you did above:

<p align=center>
<img src="https://github.com/SPAAM-workshop/AncientMetagenomeDir/blob/master/assets/tutorials/step_by_step/17.png" width=75%>
</p>

## Update enumns

If you are recording a species, or material that has not been recorded before, you will need to add it to the predetermined list. To do this you will need to create a new branch just for the additional enums. As before, create a new branch from the Master branch, navigate to <ins>AncientMetagenomeDir/assets/enums</ins> and add to the necessary list (see a list's README for specifications). Edit the list in the same way that you edited the <ins>CHANGELOG.md</ins> with the name of the new “thing” (species, material, etc.). 

If you're not sure whether you need to update a list, don't worry - you will be informed during validation checks (see [below](#identifying-problems-and-fixing-failed-checks)!).

***

# Making a pull request 

So that your additions can be reviewed and merged with the main <ins>.tsv</ins> file, you need to make a pull request (sometimes called PR). If you have just committed, when you go to the <ins>pull requests</ins> tab you will see a banner detailing your branch, click <ins>Compare & pull request</ins>. You also need make a pull request for the branch you made to update the enums (if applicable). 

<p align=center>
<img src="https://github.com/SPAAM-workshop/AncientMetagenomeDir/blob/master/assets/tutorials/step_by_step/18.png" width=75%>
</p>

Then you will need to fill out a short form saying what you have done and summarising what information you are adding. Just put an x in between the correct square brackets (make sure there is no space: [x] and not [x ], or you can also tick the boxes by clicking after opening).

Also look out for markdown comments that ask you to replace comments with some information e.g. to post the number of the proposed publication issue ID. Markdown comments look like this `<!-- SOME COMMENT -->`.

<p align=center>
<img src="https://github.com/SPAAM-workshop/AncientMetagenomeDir/blob/master/assets/tutorials/step_by_step/19a.png" width=75%>
</p>

Only fill the boxes _before/until_ the <ins>Correction</ins> header, this bit is only if you're making a correction to a previously submitted and merged publication. 

In the checklist, there will also be the option to tell the reviewer you need new enums adding. Tick the box for <ins>"(If applicable) Made a separate PR to add new categories to controlled lists (stored under /assets/enums, e.g. material or archive)? If so the corresponding PR is here:"<ins> and add the name of the branch you created for the enums addition. See [below](#identifying-problems-and-fixing-failed-checks), if you're still unsure if you need to make a enum PR. (You can always edit your PR comment after making the PR!).

Click <ins>Create pull request</ins>

## Pull request automatic checks

When you have made the pull request, automatic checks take place against <ins>AncientMetagenomeDir/assets/enums/</ins>, you can see the results of these checks at the bottom of your given PR page or you can go back to the <ins>Pull requests</ins> tab to check on their status. 

Here’s the bottom of the pull request: 

<p align=center>
<img src="https://github.com/SPAAM-workshop/AncientMetagenomeDir/blob/master/assets/tutorials/step_by_step/20.png" width=75%>
<p>

Here’s the <ins>Pull requests</ins> tab: 

<p align=center>
<img src="https://github.com/SPAAM-workshop/AncientMetagenomeDir/blob/master/assets/tutorials/step_by_step/21.png" width=75%>
<p>

You can see in the screenshot above that Ziesemer 2015 has a little red cross by its side. This means the checks have failed. Duggan2016 below, has a little green tick - the tests have passed. 

## Identifying problems and fixing failed checks

So what do you do when you have a little red cross?

To view the error (and then hopefully fix it) click on your branch under the <ins>Pull request</ins> tab. Scroll down to under the PR form you filled in, here you will see comments from the <ins>github-actions</ins> bot detailing your error:

<p align=center>
<img src="https://github.com/SPAAM-workshop/AncientMetagenomeDir/blob/master/assets/tutorials/step_by_step/22a.png" width=75%>
</p>

Here you can see the specific line the error appears on and what is wrong. In the example above ‘skull‘ and 'Rattus rattus' are not recognised terms. This is because they are not listed in AncientMetagenomeDir/assets/enums/. When my enums branch is merged this won't be a problem. See [above](#update-enumns) for instructions on how to update the enum.

Another common mistake made in the main TSV is leaving a space at the end of a controlled field, e.g. in the country name. To fix this, we need to go back to the <ins>.tsv</ins> and delete that extra space with a new commit. When this is done **do not make another pull request**, instead go back to the <ins>Pull request</ins> tab where the checks will be automatically run again (i.e. github assumes anything on your branch is a part of the PR, so changes after opening of the PR are automatically updated).
If you have an orange dot, it means the checks are running:

<p align=center>
<img src="https://github.com/SPAAM-workshop/AncientMetagenomeDir/blob/master/assets/tutorials/step_by_step/25.png" width=75%>
</p>

After the checks, if you get another red cross, repeat the steps listed in <ins>"Identifying problems and fixing failed checks”</ins> , until you get a green tick to say you have passed all the checks: 

<p align=center>
<img src="https://github.com/SPAAM-workshop/AncientMetagenomeDir/blob/master/assets/tutorials/step_by_step/26.png" width=75%>
</p>

Request @spaam-workshop/ancientmetagenomdir-coreteam as a reviewer (see below) if you have any difficulties.

***

# Request reviewers

The final step is to request reviewers, click on your pull request and then click the little cog next to <ins>Reviewers</ins> on the right hand banner. To find reviewers, post a message in the slack group and find a willing volunteer! To add reviewers simply click their names in the drop down box shown below. If in doubt, request @spaam-workshop/ancientmetagenomedir-coreteam, or request a sub-field specific team (see the suggestions in the PR comment box).

<p align=center>
<img src="https://github.com/SPAAM-workshop/AncientMetagenomeDir/blob/master/assets/tutorials/step_by_step/27.png" width=75%>
</p>

## Making reviewer requested changes

The reviewers will cross-reference the data is correct, will make comments on your data and add suggestions for changes if needed, you can see how this looks here:

<p align=center>
<img src="https://github.com/SPAAM-workshop/AncientMetagenomeDir/blob/master/assets/tutorials/step_by_step/28.png" width=75%>
</p>

Edit the <ins>.tsv</ins> file and commit the requested changes. 

When these changes have been approved ,and checks have passed for a final time, you can merge the pull request! To do this scroll down to the bottom of the <ins>Pull request</ins> tab and click <ins>Merge pull request</ins>.

<p align=center>
<img src="https://github.com/SPAAM-workshop/AncientMetagenomeDir/blob/master/assets/tutorials/step_by_step/29.png" width=75%>
</p>

Confirm the merge:

<p align=center>
<img src="https://github.com/SPAAM-workshop/AncientMetagenomeDir/blob/master/assets/tutorials/step_by_step/30.png" width=75%>
</p>

When prompted then you can delete the branch you have been working on as all the information has been added nicely to the <ins>master branch</ins>.

<p align=center>
<img src="https://github.com/SPAAM-workshop/AncientMetagenomeDir/blob/master/assets/tutorials/step_by_step/31.png" width=75%>
</p>

Annndddd that's it! You made it!!! :tada: :star_struck: :star:
