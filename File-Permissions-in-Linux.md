Objective: The objective of our lab was to practice working with file permissions and the commands used to manipulate such permissions.

In this lab we made a text file with some simple text on it that way we could use this file to manipulate the permissions. Some important topics cover in this lab include the break down of the dashes, r's, and w's when looking at the contents of the directory. The general format for this is "- rwx rwx rwx". With the first dash indicating that it is a regular file. If it was a d then it would mean it is the directory. The next section containing the first set of rwx is what indicates whether the file owner has read, write, and execution privileges. If any of the three were to be dashes that means that there is no privileges for whatever letter it is replacing. The second grouping is showing what permissions the group owner of the file has, and the third grouping shows the permissions all other users have. Most of the time the third one will be r-- as all other users will most likely only have read privileges. 

Commands Used:
-echo "Hello world!" > sys140.txt : this command creates a text file named sys140 that contains the words Hello world!
-chmod: this command allows one to set the permissions of files and directories
-chown: this command is used to change the owner association of files and directories
-ls -l: this command was used to list the contents of the directory
-chmod u-r sys140.txt: this command takes away read privileges from users. The u specifies that we want to target the users while the "-" is indicating that we want to remove a permission, and finally the r indicates what permission we are taking away being the read permission. Followed by the file that we want to make this change to
-chmod u+r sys140.txt: does the opposite of the command above and gives users the permission to read the sys140.txt file
-chmod u-w sys140.txt: this command is used to remove the write permissions of users for the sys140.txt file
-chmod u+w sys140.txt: this command is used to give the write permissions to users for the sys140.txt file
-sudo chown root sys140.txt: this command is being used to change the owner of the sys140.txt file from myself to root.
-sudo chown <username> sys140.txt: this command is being used to change the owner of the sys140.txt file from root back to myself