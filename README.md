# Threads and Multithreading Laboratory

## Student Information

- Name: Yestin Paraguya
- Section:
- Date: 17 December 2026

## Laboratory Description

The four Python scripts cover starting threads, running two workers concurrently, waiting for a worker with join(), and protecting a shared counter with Lock().

## Completed Tasks

### Task 1 — Single thread

`python task1_single_thread.py`

The worker printed 1 through 5 in order. “Program completed.” appeared after the last number because the main thread waited at t1.join().

![Figure 1. Task 1 single-thread execution in the VS Code integrated terminal](screenshots/task1.png)

**What is the purpose of threading.Thread()?**

threading.Thread() creates a thread object and tells it which function to run. In Task 1, target=display_numbers assigns the function that prints 1 through 5. The thread starts only when t1.start() is called.

**What happens when start() is executed?**

t1.start() starts the worker in a separate thread of execution. Python calls display_numbers in that worker while the main thread can move to its next statement. In this script, that next statement is t1.join().

**What is the purpose of join()?**

t1.join() pauses the calling thread until t1 finishes. Here the main thread waits until the worker has printed all five numbers and returned. Only then can the main thread print “Program completed.”

**What happens if join() is removed?**

Without join(), the main thread can print “Program completed.” while the worker is still counting. In the test run without join(), that message appeared between Number: 1 and Number: 2. The worker is non-daemon by default here, so Python still waits for it to finish before the process exits.

### Task 2 — Multiple threads

`python task2_multiple_threads.py`

Both workers printed 1 through 5 in order within their own threads. Their lines appeared between one another, and the completion message came last because both workers were joined.

![Figure 2. Task 2 concurrent worker execution in the VS Code integrated terminal](screenshots/task2.png)

**How many threads are created in the program?**

The program creates two worker threads, t1 and t2. They run task1 and task2. Including the main thread, there are three threads while both workers are active.

**Do the two threads execute independently?**

Yes, in the sense that each worker has its own function and loop and can make progress without waiting for the other to finish. They run in the same process and share its resources, including terminal output. The two join() calls make the main thread wait for both workers.

**Why might the output order change when the program is executed again?**

Starting t1 first does not reserve the next print for it. The operating system can schedule either ready worker, and waking from sleep does not guarantee an immediate turn. The lines from the two workers can switch places between runs, but each worker still prints its own numbers in order from 1 to 5.

**What is the difference between sequential and concurrent execution?**

Sequential execution finishes one task before starting the next. With concurrent execution, the tasks make progress over the same period. In Task 2, both workers start before either join() call, so one can print while the other is sleeping.

### Task 3 — Thread synchronization using join()

`python task3_thread_synchronization.py`

With t1.join() in place, “Download completed.” appeared before “Main program continues.” The worker used a three-second sleep to simulate a download.

![Figure 3. Task 3 with join() in the VS Code integrated terminal](screenshots/task3.png)

After removing only t1.join(), the main thread printed “Main program continues.” before the worker printed “Download completed.” The waiting message still appeared because that line only prints text. The worker finished before the Python process exited.

![Figure 4. Task 3 with join() removed in the VS Code integrated terminal](screenshots/task3_without_join.png)

**Why does the main program wait when join() is used?**

The main thread calls t1.join() after starting the download worker. That call blocks the main thread until the worker returns from download_file(). This puts “Download completed.” before “Main program continues.”

**What happens when join() is removed?**

The main thread continues as soon as it reaches the next print, so it can finish its own work before the download worker. In the run without join(), “Main program continues.” appeared before “Download completed.” The waiting message still appeared because it is a print statement. The non-daemon worker continued until it finished.

**In what situations is thread synchronization necessary?**

Synchronization is needed when one thread depends on the result of another, or when several threads access shared state. For example, code that opens a downloaded file should wait for the download to finish. A shared counter needs a lock around each update so two threads cannot overwrite each other's work.

### Task 4 — Shared resource management using Lock()

`python task4_thread_lock.py`

Both threads finished their 100,000 increments, and the locked version printed Final Counter: 200000. The shared lock protected each increment, and the main thread joined both workers before printing.

![Figure 5. Task 4 with the shared lock in the VS Code integrated terminal](screenshots/task4.png)

All five unlocked trials printed Final Counter: 200000 on CPython 3.14.3 with the global interpreter lock enabled. No lost update appeared in these trials. A correct count in a few runs cannot guarantee that an unprotected update is safe under a different implementation or scheduling pattern.

![Figure 6. Task 4 without the lock across five runs in the VS Code integrated terminal](screenshots/task4_without_lock.png)

**What is a shared resource?**

A shared resource is something more than one thread can access. In Task 4, both workers use the same global counter. A file, a queue, or a record in memory can also be shared.

**What is a race condition?**

A race condition happens when the result depends on how operations from different threads are interleaved. For example, if both threads read a counter of 10, they might each calculate and write 11. The counter would have increased once after two updates.

**What is the purpose of threading.Lock()?**

threading.Lock() creates a lock that only one thread can acquire at a time. In Task 4, both workers use the same lock. Each worker acquires it on entering with lock:, updates the counter, and releases it when the block ends.

**What is a critical section?**

A critical section is the part of the code that reads or updates shared data and needs protection from conflicting access. Here it is counter += 1 inside with lock:. The protected operation includes reading the old value, adding one, and saving the new value.

**Why is synchronization important when multiple threads access shared data?**

Synchronization keeps threads from interfering with one another's updates. The lock protects each increment, and the two join() calls make the main thread wait for all increments before it reads the final count. With 100,000 increments per worker, the result is 200,000.

## Guide Questions

**1. What is the difference between a process and a thread?**

A process is a running program with its own address space and resources. A thread is a unit of execution within that process. Threads in one process share code, data, and open files, while each thread has its own stack, program counter, and register state.

**2. What are the advantages of using multithreading?**

Threads can keep an application responsive while other work is in progress and let workers share data without sending it between separate processes. They are generally cheaper to create than separate processes. They also help overlap waiting for input or output. On a multicore system, the workload and runtime determine whether useful work can run in parallel.

**3. How does multithreading improve application responsiveness?**

A slow operation such as a download can run in a background thread while the main thread keeps handling input and repainting the screen. The application stays usable during the wait. The main thread should wait for the worker only when it needs the result.

**4. What is the difference between concurrency and parallelism?**

Concurrency means tasks make progress during overlapping periods. A single CPU can do that by switching between them. Parallelism means they run at the same instant, for example on two CPU cores. The mixed output in Task 2 demonstrates concurrency on its own.

**5. Why is a lock necessary when multiple threads access shared data?**

A lock is needed for updates that must be done as one operation when multiple threads can reach the same data. In Task 4, both workers would otherwise be able to read the same counter value during overlapping updates in an execution that interleaves those steps. The shared lock makes each worker finish its update before another can enter.

**6. What might happen if a thread is not properly synchronized?**

A thread might read a value before it is ready, overwrite another thread's update, or continue in the wrong order. Task 3 makes the ordering issue visible when the main thread continues before the download ends. Poorly coordinated locks can also cause a deadlock, for example when two threads each hold a lock the other needs.

**7. Can multiple threads execute simultaneously on a single-core processor? Explain.**

On a single core with one hardware execution context, only one thread can execute instructions at a given instant. The operating system can switch between ready threads so that several make progress over the same period. That is concurrent execution.

**8. How does the operating system manage kernel-level threads?**

The kernel keeps each native thread's ID, execution state, and scheduling details. It chooses among ready threads, saves and restores their execution state when switching, and takes a blocked thread out of the ready queue until it can run again. On a multicore machine, the scheduler can place ready threads on different cores.

## Learning Outcomes

- Create and start worker threads with Python.
- Recognize concurrent execution in terminal output.
- Use join() to wait for a worker to finish.
- Protect a shared update with a lock.

## Conclusion

Removing join() in Task 3 let the main thread continue while the worker was still busy. Task 4 used a lock for a different job. It protected each change to the counter, while join() decided when the main thread could read the finished count. The unlocked trials happened to reach the same total, so the reason to keep the lock is the guarantee it provides for the update itself.
