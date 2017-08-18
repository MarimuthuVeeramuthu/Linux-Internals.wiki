### Welcome to the Linux-Internals wiki!
**IPC:**
* PIPE
* FIFO


**FIFO:**
A named pipe is really just a special kind of file (a FIFO file) on the local hard drive. Unlike a regular file, a FIFO file does not contain any user information. Instead, it allows two or more processes to communicate with each other by reading/writing to/from this file.

### Basic Concepts:
* A named pipe works much like as regular pipe, but does have some noticeable differences.
* Named pipe exists as a device special file in the file system.
* process of different ancestry can share data through a named pipe.
* when all I/O is done by sharing processes, the named pipe remains in the file system for later use.

### Advantages:-
* you don't have to start the reading/writing processes at the same time
* you can have multiple readers/writers which do not need common ancestry
* as a file you can control ownership and permissions
### Is using named pipes more efficient than using files?
Even though the named pipe is visible on the file system, that doesn't mean they exist as a data stream that flows into the file system.

Consider /proc and /dev as examples. There are a lot of things in those places that are not binary collections of data written to a literal file system.

They're just a file-system oriented API to Kernel Space.

For instance, you can read and write to /dev/mem, but that doesn't mean the contents of your RAM are sitting around somewhere on whatever hard drive the /dev/ file system's INodes are on. ( And this was still true before /dev/ became a special filesystem type with udev and friends, where /dev/ was a collection of files on a physical hard drive )

Obviously, if /dev/sda is a file, and the node /dev/sda is stored on an EXT4 Filesystem, and that file system is stored on /dev/sda6 ... then the hard drive can't rightly contain an entire copy of the entire physical drive inside a single file inside one of its partitions.

So here, the "named pipes" do store the name of the pipe on a physical device. Performing IO on these "files" results in The Kernel underwriting that IO into other processes instead of underwriting that data to the EXT4 Block allocator.

So the data itself never lands on a physical hard drive. 


Typically, the Kernel "blocks" the process that is writing to the named pipe until another process attaches to read from the named pipe, and then the Kernel holds both those processes hands and passes blocks of memory between them directly.

Sometimes you might get the Kernel buffering this data in memory to an extent. But you don't have to ever worry about how fast your rust is spinning when doing IO on a named pipe.

Is it faster than using a temporary file?

In short, yes. 

In very ideal conditions, a temporary file may be close to the performance of a named pipe, because when you write to a file, the writes typically write to RAM first, and then the kernel does the actual work of writing it to disk at its leisure, and subsequent reads from other processes can theoretically read that same data straight from RAM even if the data has not yet been written out to rust.

But there's no guarantee that it will happen like that, and its very dependent on your choices with regards to file system settings. 

If you're very data-corruption conscious running a database server, you're likely going to want your system to write all IO to disk ASAP so that in the event you have a crash, you don't lose a single bit of it.

And its also different, because with a Temporary file as your IO mechanism, there's no "block until the recipient is ready to listen" behaviour, you can just write as much as you want, and the reader can read it when they get around to it.

But that could make things faster for you, depending on what you're doing. But also has its own fun complications and limitations with regards to races.

Also, keep in mind how much slower Hard Drives are than ram. I recall there was some approximation of "You could empty and fill your ram 100s of times in the time it takes you to seek to read a single block of data from Hard Disk". I'm not sure if this is still true in the era of SSDs, but its worth keeping in consideration that Hard Drives are Treacle and RAM is Lightning. ;) 

### Does named pipe modify the filesystem?
The file object itself is created in the filesystem, but no data is stored in a file system. From the mkpipe(3) manpage:

   A  FIFO special file is similar to a pipe, except that it is created in
   a different way.  Instead of being an anonymous communications channel,
   a  FIFO  special  file  is  entered  into  the  file  system by calling
   mkfifo().
About the only time the data might be stored on disk is during hibernation when memory is written to the swap space, including buffers - however this an corner case.
