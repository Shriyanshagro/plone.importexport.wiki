# Participants

* Franco Pellegrini (Mentor)
* Shriyansh Agrawal (Student)

# Meeting

The meeting started at 13:40 UTC and lasted for 45 minutes. We jumped right away to what was done over the previous week.
Doing an export of content to a CSV file, with blobs and zipped hsa been completed.

# This week

Shriyansh will focus in the import part, the idea is to get this same zip file and be able to get all the content created in the site.
Also, he would write tests around the functionality and do some code cleanup.


# Found issues

* How to decide which fields to exclude. For now, all fields for an exported content type are included in the export. In the future, there will be an advanced UI where this can be limited.

* Authentication issues. How to access data when the user doing the export has no permission. At the moment, the system will just create a log entry informing that content was not exported because of missing permissions.

* How to read the uploaded file?. The uploaded file can be obtained from the request object.

* Should compare existing content with the ones coming from the import zip? For now we will not pay attention to existing content. If there is content already with the same id, it will be overwritten.

