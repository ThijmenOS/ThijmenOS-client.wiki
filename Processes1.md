## A Process
A process in ThijmenOS is an application in execution, which means that the javascript code is actively running within the OS. But the processes contains more then this running code. It also contains the application window, memory, allocated files and other resources it might need.

## Process states
A process can be in multiple states. For example it can be in an waiting state, waiting for some I/O input comletion.
1. New: The process is being created
2. Running: The code is being executed
3. Waiting: The process must wait for some event to occur
4. Ready: The process is ready to start running and be pickup by the CPU
5. terminated: The process is finished
![image](https://user-images.githubusercontent.com/76557818/235917233-95250be4-9cd6-4d9a-932a-1b5a6b724d50.png)

## Child processes
A process can create child processes, When a child process is created by its parent it can inherit all or a subset of the recources the partent had. For example memory allocation or file access
There are two possibilities for child creation:
1. The child process is a exact duplicate of the parent (which means the same program is loaded in the process)
2. The child process has a new progam loaded in it

## Process termination
A process can terminate via different ways.
1. It can be terminated by the parent process
2. It can terminate by it self

When a process terminates it returns a state value to its parent (mostly an integer) And all the recources like memory, open files and I/O are deallocated

## IPC
there are two main ways for inter process communication
1. Shared memory
This is a memory region that is shared between multiple processes and information can be exchanged by reading and writing to that memory.

2. Message passing
This is the exchange of messages between processes via the kernel.

![image](https://user-images.githubusercontent.com/76557818/235919514-7a6c52ca-b89a-4a0a-afb8-86b2e0ac2765.png)

### Shared memory
The shared memory block lays in the allocated memory space of the creating process. So if A wants to communicate with B, then the memmory space lays in the allocated space of process A

### Direct message passing
The sending process explicitly refers to the target process by name, and the target process explicitly calls the receive method of the name.
```
process A
send(pid, message);

process B
receive(pid)
```

### Indirect message passing
messages are sent to a mailbox or a port and can be removed from that. Each mailbox has an unique id and two processes can only communicate with a shared mailbox

### Blocking
When communicating among processes there are several types of sends in order to prevent simultanius reading or writing
1. Blocking send: Sending process blocks until the receiving process or mailbox receives it
2. Nonblock send: The sending process continues after sending a message
3. Blocking receive: The receiving process blocks unit the message is available
4. Non blocking receive: The receiving process either receives a message, null

### Message buffering
Message buffering is a queue where messages wait until they are picked up. There are several types of buffers
1. Zero capacity
There is only place for 1. The sending message must block until the message is received
2. Bounded capacity
There is space for n messages. If n not exeeded, the process can continue, if n is exeeded the process must block
3. Unbounded capacity
There is space for unlimited messages (until hardware restrictions)

## ThijmenOS Implementation
when a process is being executed, a process class is made where all properties and resources are stored of that process and the class is initialised with the `New` state. This class contains
```
class process {
    int pid
    window applicationWindow
    array<file> openFiles
    state processState
    int parrentPid
    array<int> childPids
}
```
when a process is ready for execution, the code is loaded into a web worker, this directly acts as a thread in an conventional OS. So an application can use multiple web workers to balance the load. 

Then process can communicate among each other using the IPC methods


