# TODO - 08-05-2023
I re-implemented the processes and the ThijmenOS low level api. I struggles with the feedback to parent processes that the child process has exited. I have resolved this by creating a kernel method that indicates if a specific process with pid has exited. I am still working on the FileSelect dialog. I now have when you open the Debug application the FileSelect dialog get openend, als when it gets closed also the Debug app get terminated.
Now I need to make a message bus so that the file dialog can send the selected file over to the debug app.

[] Implement Message bus according to implementation plan