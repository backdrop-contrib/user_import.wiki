Under **User accounts > Import > Configure** (admin/people/user_import/configure):

* Uploads Directory

   This option provides a directory where files can be uploaded, and then selected when setting up 
   an import. The uploads directory will be in your Private files directory:

   `[path to private files]/user_import/uploads/selectable`

* Automated Imports

   If this is set then each import template will have the option to create a matching directory which 
   will be scanned for any files that have been uploaded to it, and when a file is found it will 
   automatically be used to create new user accounts. Directories are scanned during cron runs.

   Scanned directories will be in:

   `[path to private files]/user_import/uploads/[name of directory]`

