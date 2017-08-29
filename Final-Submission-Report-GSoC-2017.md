I spent this summer developing [plone.importexport](https://github.com/Shriyanshagro/plone.importexport) add-on For Plone Organisation, under Google Summer OF Code 2017 programme.

# Problem Addressed
Currently webmasters, the primary users of this addon, find it difficult to import/extract data from 
Plone sites and usually end up with raising requests in community support for the same. So an 
addon which would ease import/export process and could be added in Plone.core would be 
appreciated. 

# Solution Proposed
This Project solved the above mentioned problem by developing a method to allow an editor to import content, export content or move content securely between sites. The exposed feature of this addon is to provide an easy-to-use UI for nontechnical users as well. In addition, this also checks for designated permission access and log all possible errors. This import/export feature will be applicable to all the Plone 5 default content-types and any regular Dexterity type.

The orginal proposal of the project is [here](https://docs.google.com/document/d/1qKr0EQCk-xfxy_hCOUwu-xnPp8srYFkMM7XctYJ98t4/edit?usp=sharing)

# Related Prs:

I worked on a forked repository of collective/plone.importexport. And all my work is under a single PR: https://github.com/collective/plone.importexport/pull/1

## Documentation
Ducumentation on Usage and installation guide is update on Project [Readme](https://github.com/Shriyanshagro/plone.importexport#ploneimportexport)

## Issue and risks

This addon has a few [open issues](https://github.com/Shriyanshagro/plone.importexport/issues), one of which is very critical and affects the import functionality while others are related to UI enhancements. So at current status a full import would not be possible and errors will be logged in an import-log file.

These issue are already well addressed on the project repo. And are more to be raised and demands fix from Plone's [plone.restapi](https://github.com/plone/plone.restapi/) module

## Tests
During the course of developement. I also developed tests module for this add-on, which has a significant(close to 100%) coverage of module

## Organisational details

Links to minutes of meetings of weekly meetings and progress reports is at: https://github.com/Shriyanshagro/plone.importexport/wiki

All conversation and challenges I faced during the course of project is under this forum: https://community.plone.org/t/content-import-and-export/3789?u=shriyanshagro