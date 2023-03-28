## Summary
Processes are independant pieces of code that run in the OS. With these processes you are able to run more types then only applications.

## Types of processes
The base of a process van be two things. A `Web Worker` or an `IFrame` these processes then can communicate to the kernel to request actions like filesystem manipulation or launching other processes. An example could be a background process that launces a window process.

For now there are two types of processes
### 1. The background process
This process is not visible and is ran in the background

### 2. Window process
This process is a visible application that is rendered on the screen.

## How it works
1. The lifecycle of a process begins when the `startProcess` or `spawnWindow` command is ran. these command have to be run with an executable path parameter which has the code that needs to be executed. Then these command will make sure the code can be ran and is place in a application window or an webworker.

2. When this is done, the process is registered and loaded into memory where it can live and manipulated.

## IPC - Interprocess communication
there are situations where two processes need to communicate with each other. This could be implemented in a few ways.
### 1. Shared Memory
in this method, some memory is allocated for both processes, this memory then can be read en written to by both processes and then a communication can be started in order to share for example variables and other data.

A practical implementation for this can be that an entry is made in memory with an owner id array. This array then is populated with the process id's of the processes that share this memory and therefore only they can access it. the owner id of system entries will be the same as the userid of root, 1

### 2. Messaging
With messaging one process sends messages to another process via the kernel. A direct message link is asteblished and the sender process can send messages to the message que. the listener then subscribes to messages from a certain host and listens to the incoming messages from that host.
![image](https://user-images.githubusercontent.com/76557818/228183466-5ac095a7-b02a-4e7c-8883-765b1fa3b8cc.png)

