## Scope on ThijmenOS
In ThijmenOS filesystem security means that the kernel checks every command regarding the file system for the right permissions. Whenever a command is executed for for example a create directory command, the permissions on the parent directory are validated.
This validation means that it checks if the current logged in user is the owner of the file, or is in the group the file belongs to and then it checks if the right access levels are present on the file.

There are several actors in the os. There is:

| Actor | description |
| ------------- | ------------- |
| root | this is for system level files which shouldn't be touched by any other actor. these file are for example the .access file itself or the root settingsfile  |
| user  | this is to which system user the file belongs to, users are always registered in the settings and have a valid account. Typically the user on a file is the creator of it.  |
| group | a group can consist of multiple users, for example a group called admins has two users |


<img width="500" alt="image" src="https://user-images.githubusercontent.com/76557818/216450848-46d7e583-7bde-4b0a-9393-9a07d7ea3749.png">

