# TODO - 10-05-2023
Created a first version of the message bus. and it works quite well.

1. Create task manager to track processes and its workings ✔
2. Investigate why file explorer does not always load correctly ✔
3. Improve message bus implementation
4. Add exit code to waitpid method ✔
5. Import overall exit codes and messages

added exit code to waitpid and created task mananger alongside needed kernel commands. Now the taskmanager can see which processes are running and kill them.

1. Make root process available
2. Make only parent processes kill their childs (and root processes)
3. Add better feedback for when a process gets killed. (let the process that gets killed handle save operations and such)

# TODO - 08-05-2023
I re-implemented the processes and the ThijmenOS low level api. I struggles with the feedback to parent processes that the child process has exited. I have resolved this by creating a kernel method that indicates if a specific process with pid has exited. I am still working on the FileSelect dialog. I now have when you open the Debug application the FileSelect dialog get openend, als when it gets closed also the Debug app get terminated.
Now I need to make a message bus so that the file dialog can send the selected file over to the debug app.

[]. Implement Message bus according to implementation plan