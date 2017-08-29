I spent this summer developing [plone.importexport](https://github.com/Shriyanshagro/plone.importexport) add-on For Plone Organisation, under Google Summer OF Code 2017 programme.

First of all, I would like to thank my mentors Franco Pellegrini, Alexander Loechel and Dylan Jay, Cris Ewing and the plone community for guiding me through the project helping me rectify my mistakes and most importantly maintaining a friendly and positive atmosphere within the community.

During the course of 3 months, I have learned and interacted with a lot more people from the community on the [forum](https://community.plone.org/t/content-import-and-export/3789?u=shriyanshagro)

# Problem Addressed
Currently, webmasters, the primary users of this addon, find it difficult to import/extract data from 
Plone sites and usually end up with raising requests in community support for the same. So an addon which would ease import/export process and could be added in Plone.core would be appreciated. 

# Solution Proposed
This Project solved the above-mentioned problem by developing a method to allow an editor to import content, export content or move content securely between sites. The exposed feature of this addon is to provide an easy-to-use UI for nontechnical users as well. In addition, this also checks for designated permission access and log all possible errors. This import/export feature will be applicable to all the Plone 5 default content-types and any regular Dexterity type.

The orginal proposal of the project is [here](https://docs.google.com/document/d/1qKr0EQCk-xfxy_hCOUwu-xnPp8srYFkMM7XctYJ98t4/edit?usp=sharing)

# Pull Request

I worked on a forked repository of collective/plone.importexport. And all my work is under a single PR: https://github.com/collective/plone.importexport/pull/1

# Tasks completed

## Open Issues

This addon has a three [open issues](https://github.com/Shriyanshagro/plone.importexport/issues), that should be covered as part of the project:

* Critical issue which affects the import functionality:
1. [Missing content after importing](https://github.com/Shriyanshagro/plone.importexport/issues/4) - So at current status a full import would not be possible and errors will be logged in an import-log file. This issue demands fix from Plone's [plone.restapi](https://github.com/plone/plone.restapi/) module and people are already onto it and would be fixed in some time.

* These issues are not of high priority and require minimal changes to be done for UI Enhancement:
2. [Improve "Import" functionality](https://github.com/Shriyanshagro/plone.importexport/issues/2)
3. [creating new against existing content](https://github.com/Shriyanshagro/plone.importexport/issues/7)


## Documentation
Documentation on Usage and installation guide is updated on Project [Readme](https://github.com/Shriyanshagro/plone.importexport#ploneimportexport)

## Tests
During the course of development. I also developed tests module for this add-on, which has a significant(close to 100%) coverage of module

## Organisational details

Links to minutes of meetings of weekly meetings and progress reports are at https://github.com/Shriyanshagro/plone.importexport/wiki

All conversation and challenges I faced during the course of project is under this forum: https://community.plone.org/t/content-import-and-export/3789?u=shriyanshagro

## What Now?
I plan to contribute to Plone in my free time even after GSoC. Plone is already considered one of the best CMS. If more time and work is put in its development, it can achieve much greater heights.