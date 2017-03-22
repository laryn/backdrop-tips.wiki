Suggested procedure for moving a site to new server space:

1. Back-up the existing site by:

	a) Using contributed module ‘Backup and Migrate’ to save site data tables and content as an sql file (only the ‘Quick Backup’ is needed).

	b) Export the current configuration as a gz file by using Configuration Management / Full Export.

	c) Make sure you have an up-to-date copy of the contents of the following directories:

		- files
		- layouts
		- libraries
		- modules
		- themes

2. Upload into the new server space

- Backdrop
- all contributed modules used by the site
- all files (except the config_.... folder)
- layouts
- libraries
- themes

3. Install Backdrop as a new site

4. Activate each module used in the site

5. Import the configuration gz file exported in step 1.

	The Configuration Management function will first load the json files into the staging folder and then check whether they can be loaded as active files. Any discrepancy, such as a missing module, will halt the process with an error message advising, for example, on which module is missing. Either install the missing module and try again, or if perhaps it is a result of a module that is no longer in use, delete the redundant json file from the staging folder before trying again.

6. Import the data tables

	Use Backup and Migrate to restore the site’s data tables saved in step 1.

[Source](https://github.com/backdrop/backdrop-issues/issues/855#issuecomment-269945853)