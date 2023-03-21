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
