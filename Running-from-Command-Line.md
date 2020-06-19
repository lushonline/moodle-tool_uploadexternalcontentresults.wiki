When importing high volumes of data it is much more efficient to run the import from the command line.

Here is an example of how to run an import from the command line on a Windows Server, assumption is that the PHP.EXE is on the PATH and that the CSV you wish to process is in the root folder on drive c:\

* Open an admin command prompt
* Change into the moodle directory
* Run `php.exe "admin\tool\uploadexternalcontentresults\cli\uploadexternalcontentresults.php" --source="C:\import.csv"`
* The script will report its progress to the command prompt and provide a summary once completed.
