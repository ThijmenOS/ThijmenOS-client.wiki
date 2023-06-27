# Syscalls

1. memAlloc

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