Objective: Our objective in this lab was to gain experience using and modifying Powershell scripts. In this lab we worked with Cmdlets to create files, write in said files, and to view these files. We also created a file allowing us to scrape websites and practiced using this file in the Powershell. 

Commands Used:
get-command: the get-command cmdlet "gets" all of the "commands" avaliable on the system.
get-command *file*: gets all the commands with the word file in them.
get-filehash [file path]: used to show the hash of the chosen file . 
test-path [file path]: used to check is a certain file exists at a particular location. It tests wether elements of a path exist.
get-date: gets the date as weekday, month, dd, yyyy, time

Important Information:
-When you add commands to a powershell script they will execute in order from top to bottom. 
-Data scraping involves extracting data into readable format.