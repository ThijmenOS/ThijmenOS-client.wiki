when something goes wrong in the os and something unexpected happens and error is thrown to the users. This error message always consists an error code which can be used to find the couse of the error

1: settings could not load
2: desktop could not load
3: parameter error
4: unknown error
5: no resource access
6: process crashed
7: process not found

| Error code| reference |
|---|---|
| #1 | [settings could not load](#Error-1) |
| #2 | [desktop could not load](#Error-1) |
| #3 | [parameter error](#Error-3) |
| #4 | [unknown error](#Error-4) |
| #5 | [No resource access](#Error-5) |
| #6 | [Process crashed](#Error-6) |
| #7 | [Process not found](#Error-7) |

## Error-1
settings could not load

## Error-2
_Desktop could not be loaded from the drive_

This error occurs when the desktop files can't be found or read. common problems are:
1. Check if the directory exists in the application files under `C/Users/<username>/Desktop`
2. Check if ThijmenOS has read rights to the directory
3. Check if ThijmenOS client can make connections to the server

## Error-3
system call is called with incorrect parameters

## Error-4
An unknown error has occured
