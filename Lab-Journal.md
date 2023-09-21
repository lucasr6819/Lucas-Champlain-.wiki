# What is a process
* • Program instance handled by the CPU.
* • The processor handles the processes 
* • A process requires a number of resources at startup.
* o Time from the processor
* o Memory space
* o I/O Devices
* o Files

# Process Management 

*   to properly manage processes, an OS must:
* o Process creation & termination
* o Provide necessary resources
* o Control process progress
* o Process scheduling
* o Process switching
* o Interrupt/Exception handling
* o Support interprocess dialogue

# Process Management 

* • A process can be placed into one of five states:
* o Executing: has control of a CPU and is running
* o Waiting: is ready to run, but needs to wait for a
* CPU (waiting on the CPU to finish something)
* o Blocked: waiting on I/O
* o Suspended: process can run, but OS chooses not
* to run it (usually waiting for another process)
* o Ready: Can run, but hasn’t been allocated CPU
* time (Ready to go but the OS hasn’t put

# How are processes managed?
* • Each entry in the PCB contains the following information:
* • Process State
* • Process ID
* • Program Counter
* • CPU register values
* • Memory Management Information
* • I/O Status Information
* • List of Open Files
* • Processor Scheduling Information

* # Process Scheduling
* • What are our objectives?
* o Maximize throughput
* o Minimize overhead
* o Balance resource use
* • But strike balance between utilization and
* response time!
* o Enforce priorities
* o Avoid indefinite postponement
* o Give preference to processes holding key resources
* o Degrade gracefully under stress
* o Be predictable

