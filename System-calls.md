# Syscalls

### 1. memAlloc

summary: Allocate a block of memory in the system.

params:
   memoryKey: string - the key that is used to query the memory block
   access: Array<MemoryAccess> - how the memory is accessable in further use. 

types:
   MemoryAccess: enum
      MEM_READ - 0,
      MEM_WRITE - 1,

example:
```
//register a read / write memory block
memAlloc("my-mem-key", [0, 1]);
```

### memWrite

summary: write to a allocated block of system memory. this method can only be called after you have allocated a memory block in write access mode.

params:
   memoryKey: string - the key used to query the memory block;
   data: any - the data that needs to be stored in the memory block;

return: 0
   if the memory write has succeeded you will get a 0 integer back

errors:
   "MEMORY_KEY_NOT_FOUND": there exists no memory allocation with the give memory key
   "NO_WRITE_ACCESS_TO_MEMORY_ALLOCATION": The memory allocation either is not yours or the memory allocation is in read only mode
   "PARAMETER_ERROR": One or more parameters are not present in the request


### user
summary:
   this method is used to get the information of the currently signed in user. it returns an error if none users are signed in.

errors:
   NO_USER_SIGNED_IN: No user is signed in

fields:
      id: string,
      username: string,
      email: string,
      homeDir: string,

example:
```
const userInfo = await user();
```

### ls
summary: 
   This methods lists the files in a given directory

params:
   path: string

errors:
   NO_RESOURCE_ACCESS: the user or process does not have access to the target path

return:
   Array<Directory>

types:
   Directory: {
      filePath: string;
      isDir: boolean;
   }   