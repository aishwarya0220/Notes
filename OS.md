# Why Virtualization enabled from BIOS? it isolates software from main OS.

Docker uses WSL-2 or Hyper-V to launch a hidden lightweight linux enin the pc. w/o virtualization enabled, it would have to

simulate its own env, making the containers sluggish.

# Process vs Thread

- Process - it is a program that is currently executing. eg. when open chrome, os creates one or more processes to run it; processes are generally isolated from each other and cant access another process's memory w/o using inter-process communication

- Thread - is the smallest unit of CPU execution within a process; process can contain multiple threads; eg. a browser might use: One thread for handling the user interface, One thread for networking, One thread for rendering, One thread for background tasks;
Threads belonging to the same process share: Code, Data, Heap, Open files/resources, etc; But each thread has its own: Program counter, CPU registers, Stack, Thread state; can be thought of as process = house and thread = people working inside the house(Different houses have separate resources, while people in the same house share many resources)

# Process state model

During its lifetime, a process moves through different states(5)
1) new = process is being created
2) ready = ready to execute but waiting for cpu
3) running = process is currently being executed by the cpu
4) waiting/blocked = process cant continue until some event occurs(eg. waiting for i/o operation; when wait finished, waiting -> ready)
5) termination = finished execution or killed

# Context switching

- it occurs when CPU stops executing one process/thread and starts executing another.

- Context - it is information needed to resume a process/thread later.

- why performed - bcoz cpu has to share its time among multiple threads; gives illusion to users that multiple programs running simulatenously on a single cpu core; context switching is performed even on multicore cpu

- it comes at a cost - The OS has to: Save the old task's state, update scheduling information, load the new task's state, resume the new task. Therefore, too many context switches can reduce performance.

- - Process vs. Thread Context Switching

- Thread CS - generally cheaper bcoz when switching between threads of the same process, they share the same address space and many resources

- Process CS - more expensive bcoz when switching between different processes, the OS may also need to change the memory-management context/address space, depending on the architecture and OS