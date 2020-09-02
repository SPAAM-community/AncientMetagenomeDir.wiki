# Introduction

This document describes the release procedure for AncientMetagenomeDir. Releases are made periodically (~every three months). Names of releases are derived from [this wiki page](https://github.com/SPAAM-workshop/AncientMetagenomeDir/wiki/Release-Name-List).

:warning: this release procedure currently requires knowledge of command-line git and admin privileges, however this maybe made automatic using Github Actions in the future.

# Preparation

Clone (or pull, if already cloned) the 'data-frozen' master (typically when a given release [milestone](https://github.com/SPAAM-workshop/AncientMetagenomeDir/milestones) is at 100%).

```bash
git clone https://github.com/SPAAM-workshop/AncientMetagenomeDir.git 
```

Change into the pulled directory

```bash
cd AncientMetagenomeDir
```


Update the `Latest Release` badge on ~line 6, e.g.

```markdown
[![latest_release](https://img.shields.io/badge/Latest%20Release-v20.09-yellow)](https://github.com/SPAAM-workshop/AncientMetagenomeDir/releases)
```

to

```markdown
[![latest_release](https://img.shields.io/badge/Latest%20Release-v20.12-yellow)](https://github.com/SPAAM-workshop/AncientMetagenomeDir/releases)
```

Also remove the `[Unreleased]` tag in the CHANGELOG.md next to the corresponding release, on ~line 6. e.g.

```
## Release v20.12: Ancient City of Nessebar [Unreleased]
```

to

```
## Release v20.12: Ancient City of Nessebar
```


Push these changes to master

```bash
git add README.md
git commit -m "Update release info"
git push
```

Run the following command to make a `.zip` archive containing just the table directories (and contents, changelog, and README(s)).

```bash
zip -r AncientMetagenomeDir_v20_09.zip ancientmetagenome-*/ CHANGELOG.md  README.md
``` 

# Make Release

Go to the [GitHub releases page](https://github.com/SPAAM-workshop/AncientMetagenomeDir/releases), press 'Draft New Release'.

Fill in the release information as in this example:

Tag: v20.09
Release Title: v20.09: Ancient Ksour of Ouadane
Describe this release: A release description with some basic stats (can be generated the R notebook from `assets/analysis`), and the information from the milestone (see above).

Upload the ZIP file in the 'Attach binaries' section.

Then press publish release!

# Clean up

<!-- TODO
1) Add zenodo ID in edit release
2) Update citation as on Zenodo
2) see below
Remove zip, add new `[]` unreleased version to CHANGELOG
<--

