## Participants
* Shriyansh Agrawal (GSOC Student)
* Franco Pellegrini (GSOC Primary Mentor)
* Dylan Jay (GSOC Mentor)

## Meeting
The meeting started at 14:10 PM UTC and lasted for 45 minutes. We introduced ourselves and did a bit of Q&A on good ideas for the project.

* Have collective.importexport as a base for ideas
This product was developed by Dylan, and can help to get code or understand how to get and save data in Plone

* Avoid complicated UI, have the minimum needed for the moment
The idea is to have the functionality first, and then focus on the look and feel.

* focus in one format, CSV for now (JSON embedded if needed)
This is something that was very much discussed in the [Plone Community Post](https://community.plone.org/t/content-import-and-export/3789/49) and we decided to stick with CSV, that will eventually have JSON embedded if the data format requires it.
One key aspect of this product is to be user friendly

* a lot of thought into the UI, be very mindful of feedback to the user
Something to take into consideration for the long run, there should not be a situation where the functionality does something and the user doesn't know why. Permissions issues, assumptions, results, etc, should all be either printed in the screen or saved in a LOG file (Preferably, both).

* Use TDD?
Being that there are a lot of data formats to consider, it could be a good idea to start with TDD right from the beginning. Maybe look at [Collective Cover](https://github.com/collective/collective.cover/tree/master/src/collective/cover/tests) for ideas

## Plan for the first month

* Focus in data formats
Be able to export/import Plone basic data formats, such as strings, integers, and rich text.

* Try to Export data and Blobs
Blobs should be supported, so design a way to do so. Several files and a path column with the location in the CSV?
    
* Internal stuff (No UI yet)
Focus in the functionality and leave the fancy out for now

## Next meetings

We decided to have a weekly meeting, we haven't yet decided a day and time

We will use this hangouts https://hangouts.google.com/hangouts/_/plone.org/gsoc-projecimportexport
