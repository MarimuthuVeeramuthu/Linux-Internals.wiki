### Welcome to the Linux-Internals wiki!
**IPC:**
* PIPE
* FIFO


**FIFO:**
Basic Concepts:
A named pipe works much like as regular pipe, but does have some noticeable differences.
Named pipe exists as a device special file in the file system.
process of different ancestry can share data through a named pipe.
when all I/O is done by sharing processes, the named pipe remains in the file system for later use.

