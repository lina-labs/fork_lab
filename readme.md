# Overview

This project is a practice implementation of **fork()** and **inter-process (IPC)** in **Linux**.
The parent process reads command-line arguments, creates exacly one child process using fork(), and communicates with the child through a single POSIX shared memory region.
A synchronization mechanism is implemented to ensure correct coordination between the parent and child during execution.
