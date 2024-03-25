# Introduction

The AncientMetagenomeDir is a project led by the [SPAAM community](https://spaam-workshop.github.io/#/). The Directory is accessed via [Github](https://github.com/SPAAM-workshop/AncientMetagenomeDir). This document is to serve as a guide to contributing new publications to the Directory. To follow these instructions you will need:

* To have a Github account 
* To be logged into that Github account 
* Be a member of the SPAAM-workshop organization
  * Contact any of the coreteam (@spaamworkshop/ancientmetagenomedir-coreteam) or James Fellows Yates (jfy133@gmail.com) to be added. 

# Preparation

Adding library metadata occurs after (or during) adding sample-level metadata. Please see the [samples tutorial](https://github.com/SPAAM-community/AncientMetagenomeDir/wiki/Adding-a-Publication:-Step-by-Step-Guide-(Samples)) before going through this walkthrough.

Make sure you have the GitHub repository open and switched to your branch of the publication you have added the sample metadata for.

During this tutorial we will be modifying a library-level metadata table. This is stored in the `library` folder of the corresponding AncientMetagenomeDir section (i.e., microboimes, microbial genomes, or environmental DNA). Have this table open, and copy and paste the **entire** table into your preferred spreadsheet tool (as with the sample metadata instructions).

In addition, we recommend to have open (if not already):

- Publication itself
- Publication supplementary information
- The [ENA](https://www.ebi.ac.uk/ena/browser) or [SRA](https://www.ncbi.nlm.nih.gov/Traces/study/) run browsers, already with the corresponding project/study accession number added
- The corresponding README for the library metadata table

## Semi-Automated

> :warning: automated posting of 'raw' library metadata is not yet implemented, please see the manual instructions below!

During the automated consistency checks that are carried out during a Sample metadata pull request, you will also recieve an automated comment that contains an attachment of a TSV (tab separate value) table. This file includes relevant library metadata from the ENA (and SRA) databases, that are already available alongside the FASTQ file files themselves. 

Download this and open it.

In most cases, you will be able to just copy and paste over many of the columns from this file, and also from the sample metadata table you already prepared, into the corresponding `libraries` AncientMetagenomeDir TSV column. If you _do not_ get such a file, normally this means the library metadata and FASTQ files has been uploaded to a non ENA/SRA database. In this case, check the 'Manual' instructions below.

## Manual

In some cases, the semi-automated library level table pulling will fail, in this case we need to pull the metadata of the libraries and sequencing files ourselves.

- If the publication you're adding has SRA/ENA sample accession codes (i.e., starting with `ERS`/`SRS`), 
  - Look for the project accession code (beginning e.g., with `PRJNA` or `PRJNB`)
  - Search the accession code [ENA](https://www.ebi.ac.uk/ena/browser) or [SRA](https://www.ncbi.nlm.nih.gov/Traces/study/) run browsers
  - Download the table in TSV or CSV format (whatever you prefer) and open in your favourite spreadsheet manager.
- If your publication has some other accession codes (i.e., from other databases), sorry but we can't automate that yet 😢.
  - You will have to extract the information manually from the paper itself, like for sample metadata information
  - However, just like with sample metadata, we use the READMEs and JSON enums files to define specifications, so follow these for guidance

# Copying Over Columns

Once you have both the AncientMetagenomeDir library metadata table and automagically-generated ENA/SRA TSV table open, first look to check that all sample accession columns from your _sample_ metadata submission are present in the auto-generated _library_ table. If there are extras (e.g., modern samples, or blanks), delete those rows. If you see there are samples reported in the paper, but don't have a corresponding library entry, note this down to manually investigate later.

Once you've checked each sample has a library accession, look across the columns and for any matching column names, copy the column over from the auto-generated table into the corresponding column in AncientMetagenomeDir library metadata table.

Once they are all copied over, do a quick check that all the content of each copied column corresponds to the guidelines in the library-level README guidelines.

> :warning: All library metadata will also undergo a consistency check after you commit the changes, but it saves you fixing stuff later 😉.

# Additional Metadata

In the AncientMetagenomeDir library-level table, there are also columns that do not exist in the auto-generated table. 

Some of these columns can be _inferred_ from columns in the auto-generated table. For example, finding whether a library had a UDG (USER-) enzyme treatment to (fully, or partially) remove damage MAY be described in the auto-generated table columns `library_construction_protocol
` or `library_design_description`.

In other cases, such as for finding information about `strand_type` or `library_polymerase`, you will have most likely search in the original publication method's section for this information. 

In both cases, make sure to check the guidelines in the README and, if applicable, the corresponding column's [`enum`](https://github.com/SPAAM-community/AncientMetagenomeDir/tree/master/assets/enums) file.

# Finishing up

Once you've filled in all the columns, go back to your branch on Git(Hub) (or local clone), and paste your filled in 'working' AncientMetagenomeDir library table at the **end** of the table on the branch. 

Save the changes (and push, if working on a clone).

Once you've done this, check back on your Sample pull-request. The automated check should have also been executed and will check for the consistency in terms of categories or formatting of the various columns.

# Review

As with the sample metadata, you should request review for the library metadata as well as normal. 

Monitor the PR for any requested changes - generally these will be less extensive than for sample metadata. Once you make an corrections, tests pass, and get an approval - merge it in and have a break 🎉! 

Thanks again for contributing!

