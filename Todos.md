* Primary key should probably be assignmentId, not subjid: subjId creates collisions when merging databases.
* Default server should be gunicorn, since it's easy to use and seems stable.