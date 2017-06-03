## Participants

* Alexander Loechel
* Franco Pellegrini (Mentor)
* Shriyansh Agrawal (Student)

## Meeting

Meeting started at 14:10PM UTC, lasted for 45 minutes. Shriyansh explained he started the week sick, so it was a slow week.
He was able to experiment with data formats, and he asked clarification on Zope content vs. Plone content.
He noticed that plone.importexport already implements JSON export through a serialazer from restapi, so he thought of an implementation idea to just use this, and then write a conversion between JSON and CSV to be the final exported result.


## Some possible problems we found

* plone.restapi not yet in core, but PLIP in place for that (https://github.com/plone/Products.CMFPlone/issues/680)
* JSON format does not have a schema, where CSV does (columns), however, easy solutions can be implemented.

## This week:

* plone.importexport does not implement a way of importing content using JSON, so Shriyansh will work on that
* Also, do some experiments with converting JSON to CSV and back again, so next week he can implement it.

## Next meetings

Need to decide the date and time. We will use this hangouts https://hangouts.google.com/hangouts/_/plone.org/gsoc-projecimportexport
