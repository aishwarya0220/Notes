# Why Virtualization enabled from BIOS? it isolates software from main OS.

Docker uses WSL-2 or Hyper-V to launch a hidden lightweight linux enin the pc. w/o virtualization enabled, it would have to

simulate its own env, making the containers sluggish.

# Process vs Thread

- Process - it is a program that is currently executing. eg. when open chrome, os creates one or more processes to run it; processes are generally isolated from each other and cant access another process's memory w/o using inter-process communication

- Thread - is the smallest unit of CPU execution within a process; process can contain multiple threads; eg. a browser might use: One thread for handling the user interface, One thread for networking, One thread for rendering, One thread for background tasks;
Threads belonging to the same process share: Code, Data, Heap, Open files/resources, etc; But each thread has its own: Program counter, CPU registers, Stack, Thread state; can be thought of as process = house and thread = people working inside the house(Different houses have separate resources, while people in the same house share many resources)

- Multiprocessing - uses multiple CPU cores to run independent programs in true parallel; if processes need to communicate then need ipc; relatively has stronger isolation thus bug in one process is less likely to directly corrupt another process's memory

- Multithreading - runs multiple instruction sequences inside a single program to handle tasks concurrently; commn b/w threads is relatively easier <- adv and also danger bcoz of sync issues; since threads share the same process resources, a serious failure in one thread can potentially bring down the entire process

- CPU Cores - CPU core is an individual processing unit inside a computer's processor (CPU) that reads, decodes, and executes instructions on its own. Think of a CPU as an office and each core as a worker—having more cores lets your system juggle more tasks at the same time instead of forcing everything into one line

- CPU bound tasks - execution speed is limited by the processing power of the CPU

- I/O bound tasks - execution speed is limited by time spent waiting for external input/output operations like disk reads or network requests; threads can be useful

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

# CPU scheduling

- process used by an operating system to decide which task or program gets to use the processor at any given time

- 5 fundamental metrics:

1) arrival time(AT) - Time at which the process enters the ready queue
2) burst time(BT) - amt of cpu time the process needs
3) completion time(CT) - Time at which the process finishes execution
4) turnaround time(TAT) - Total time spent by the process in the system; tat = ct - at
5) waiting time(wt) - Time spent waiting in the ready queue; wt = tat - bt

- FCFS - may lead to convoy effect if initial jobs have v.high burst time thus causing jobs followed by it to wait

- SJF - job with lowest bt has highest priority; OS doesnt inherently know bt of processes and thus usually estimates; long process may keep waiting if short processes continually arrive leading to starvation

It has two types -- 
1) non-preemptive sjf - once cpu gets a job, it keeps it until it is finished
2) preemptive sjf - if a new process arrives whose remaining burst time is shorter, the current process can be interrupted. eg. current job's(p1) bt = 8, cpu works 2 sec but new job(p2) arrives with 3 bt so p1 is preempted and p2 runs

- Round robin - each process gets a fixed amt of cpu time called time quantum; if job finishes b4 its quantum expires, next job is started; its performance depends heavily on the chosen time quantum, which can cause high context-switching overhead if set too low or poor responsiveness if set too high

- Priority scheduling - every process has a priority value; scheduling can be non/preemptive; 

# Concurrency: race conditions, critical section, mutex vs. semaphore

- Concurrency - multiple tasks are in progress during overlapping periods of time; doesnt necessarily mean they execute at same instant as cpu may change its allocation in between the processes; simplified as dealing with multiple tasks at once; becomes dangerous when multiple threads access shared data and at least one of them modifies it; this leads us to race conditions

        Time →
        ─────────────────────────────>

        Thread A: ███       ███
        Thread B:     ███       ███


- Race condition - is a flaw where multiple processes or threads access and change shared data at the same time, and the final outcome depends on the exact order or timing of their execution. eg of counter++ wherein two threads read counter = 5, add 1 and write 6 thus final result appears as 6 instead of 7; this happens bcoz of interleaving -> describes how the CPU switches back and forth between different active processes or threads

- Critical section - part of the program where shared data is accessed/modified and thus must be executed with appropriate synchronizn; following mechanisms are used to protect this section:

1) mutex(mutual-exclusn) - is essentially a lock that allows only one thread at a time to enter a protected critical section; implemented like - mutex.lock() shared_data_operation mutex.unlock(); follows an ownership concept

2) semaphore - are integer variables used to solve the critical section problem through two atomic operations: wait and signal; types:
- - counting semaphore - Tracks a numerical count of available resource units. Each time a process allocates a resource, wait() decrements the counter. When the count drops to 0, all instances are busy, and further processes must wait. Releasing a resource via signal() increments the counter back up

- - binary - an initial value of 1 means the resource is free. When a process enters the critical section, wait() changes the value to 0. Any subsequent process trying to access it gets blocked until the first process calls signal(), resetting the value to 1

# Parallelism

- refers to the actual, physical execution of multiple tasks or threads at the exact same time across multiple processing units or CPU cores; simplified as doing multiple tasks at the same time; thus parallelism is a way of achieving concurrency, but concurrency does not require parallelism.

        Core 1              Core 2

        Thread A            Thread B
        ██████████          ██████████
        ██████████          ██████████

# Deadlock: the four necessary conditions, prevention vs. avoidance

- Deadlock - occurs when a group of processes/threads are permanently waiting for one another, so none of them can proceed; 4 necessary conditions(all must coexist at same time):
1) mutual exclusion
2) Holding one resource while waiting for another resource; thus p1 may hold j1 and wait for j2 while p2 may hold j2 and wait for j1
3) no preemption - Preemption means forcibly taking a resource away from a process; no preemption means - a resource cannot simply be taken away and the thread must release it voluntarily.
4) circular wait - Processes form a cycle where each is waiting for a resource held by the next

- Deadlock prevention - make atleast one of the 4 conditions impossible; prevent hold & wait by requiring process to req all resources it needs at once(can lead to starvation); no preemption can work but is difficult(cant arbitrarily take away resources safely); prevent circular flow by imposing a global ordering on locks and require every thread to acquire them in that order; 

- Deadlock avoidance - rather than breaking any of the condition, it allow the conditions to potentially exist, but carefully decide whether granting a resource request could lead to an unsafe state; bankers algorithm is of high relevance for this:

- - Bankers algo - system ensures it never runs out of resources to satisfy its customersl does this by proactively simulating resource requests to ensure the system always stays in a safe state; unsafe state doesn't necessarily mean the system is already deadlocked, it means the system can no longer guarantee that deadlock can be avoided

- Dining philosophers - 5 philosophers sit around a table containing 5 forks; each philosopher needs 2 forks to eat; if each pick up left fork simultaneously then nobody can get a right fork leading to a deadlock(circular dpdcy); can prevent by allowing atmost 4 to attempt to eat so that atleast one gets both forks an can release forks later, change resource acquisn order

# Memory management: paging vs. segmentation, virtual memory, page faults, thrashing

- why OS needs memory mgt - to allocate, track, and protect physical RAM efficiently so multiple programs can run at the same time without crashing or interfering with each other

1) Physical memory - refers to RAM <- huge collection of bytes where each byte has a physical address; if all processes directly accessed ram, os would face difficulty in isolating their operations; so instead each process gets its own virtual address space(virtual address); is divided into fixed sized chunks called frames

2) Virtual memory - is an abstractn provided by OS and hardware(hdd,ssd,etc); allows a process to use an address space that is larger than the currently available physical RAM by keeping only needed portions in RAM and storing other portions on secondary storage; is divided into fixed sized chunks called pages; pages and frames are of same size so that pages can be mapped to each physical frame; paging eliminates external fragmentation as process no longer needs contiguous space, provides isolation such that p1 cant normally access p2's memory and modify it, ram used efficiently as not every part of program needs to be in ram simultaneously;

Bigger picture -- 

        Process
        ↓
        Virtual Address
        ↓
        MMU
        ↓
        Page Table
        ↓
        Physical Address
        ↓
        RAM

- Virtual address - is divided into page number(tells us which page) and offset(tells where inside that page); OS uses page-table for translation into phy address with the MMU(memory-mgt-unit) performing the translation; these page-table lookups can be expensive so a small, fast cache called the TLB (Translation Lookaside Buffer) caches recent virtual to physical translations

- Segmentation - while paging divides memory into fixed size blocks, segmentatn divides a program according to logical units(can have variable size). eg. code segment, data, heap, stack segment, etc; its useful bcoz lets the os represent them separately with each segment having diff permissions and purpose. eg. code -> read + execute, data -> read + write; since have variable size, allocating and freeing them can become hefty; thus modern OS have inclined twd paging due to better memory mgt

- Page fault - an interrupt sent to the operating system when a program tries to access a piece of memory data that is not currently loaded into the physical RAM, might be sitting on disk/ssd; doesnt necessarily mean something went wrong, a rough sequency is -> 1. CPU accesses virtual address 2. MMU checks page table 3. Page isn't present 4. Hardware raises page-fault exception 5. OS takes control 6. OS finds the page on storage 7. OS finds a free frame in RAM OR chooses a page to evict 8. Required page is loaded into RAM 9. Page table is updated 10. Instruction is restarted 11. Program continues; issue bcoz page faults are expensive, however 1 or 2 might not be a big deal but if repetitively doe this process then becomes a drag thus comes concept of thrashing; 

- Thrashing - occurs when a system spends most of its time handling page faults and moving pages between memory and storage rather than executing useful work; usually happens bcoz there isn't enough physical memory for the active working sets of processes


# Inter-process communication: pipes, shared memory, message queues

- why need IPC? each process has own virtual address space; sometimes need to communicate eg. Producer process → consumer process, Parent process → child process; thus need IPC

- 3 mechanisms of IPC: 

1) pipes - unidirectional or bidirectional data channel used to stream data sequentially, typically between related parent-child processes; this pipeline is managed by the os; anonymous pipes dont generally have a filesystem visible name and usually used b/w reltd processes; named pipes have an identifier in the filesystem namespace. this allows unrelated processes to communicate through it; pipes are stream oriented(data is read and written as a continuous, unstructured sequence of bytes); kernel is involved

2) shared memory - designated region of physical memory is shared by multiple cooperating processes; processes read and write directly to this common memory space without needing system calls or kernel intervention during the data exchange; fastest ipc(as kernel involved in its setting up and steps away during data transfers) but requires sync mechanisms to prevent race conditions,etc;

3) message passing - mechanism where processes communicate by exchanging discrete data packets (messages) managed by the OS kernel(ref below for meaning); msg queue is one of tools to implement msg passing; it preserves msg boundaries unlike pipes(streams)

- OS and Kernel - OS includes the kernel, user interfaces (like a desktop or command line), system tools, and files while kernel is the central piece that loads first when computer is turned on; it is the core program that talks and manages the hardware