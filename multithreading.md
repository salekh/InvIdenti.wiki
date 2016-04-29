# Multithreading and its Significance in Invidenti

## How it works

In general, each ready thread receives a time slice (called a quantum) of the CPU. If a thread decides to wait for something, it relinquishes the CPU voluntarily. Otherwise, when a hardware timer determines that a running thread’s quantum has completed, an interrupt occurs and the thread is preempted to allow another ready thread to run. If there are multiple CPUs, multiple threads can execute at the same time. Therefore, especially for multi-core CPU architectures, a parallelized approach such as multithreading presents a far better alternative to make full use of the system's resources compared to sequential processing.

> The diagram below shows the CPU Usage of the Singular Value Decomposition (SVD) process for a sequential approach. As we can see, out of 4 cores of the CPU, only 2 are being effectively used. In practice 68% - 76% of the total CPU remains idle during the process. This leads to underutilization of the system's resources, while the process still consumes a lot of time due to sequential processing. This can be handled effectively using a parallelized approach.

![CPU Usage in Sequential Approach](https://github.com/salekh/InvIdenti/raw/master/Documentation/graphics/Lei%20CPU%20usage.png)

## Challenges

The main challenge for a programmer in concurrent programming, is that all concurrent programs exhibit unpredictable behavior. This means that bugs can occur due to race-conditions, i.e. different threads which are executing at the same time and trying to access and modify the same resource. This leads to inconsistencies which are difficult to pin-point without tracing the entire sequence of active program execution.

> While trying to parallelize the Singular Value Decomposition process in InvIdenti, I stumbled across several bugs. One of the major ones which kept me guessing was the one shown in the diagram. The code snippet that caused the error to happen was the following:

```java
public void generateTextVector(String str)
    {
        docs.clear();
        /*
          code for generateTextVector method
        */
    }
```
> Each independently executing thread would try to  clear the docs variable, which created a lot of instability and unexpected behavior in the program. Bugs like these can be difficult to detect and sometimes, can only be spotted after a detailed study of their sequence diagrams.

![Bug that appeared during Multithreading process](https://github.com/salekh/InvIdenti/raw/master/Documentation/graphics/Bug_while_multithreading.png)

## An overview of Advantages and Disadvantages of Multithreading

**Advantages of Multithreading** | **Disadvantages of Multithreading**
:---: | :---:
Better Responsiveness | More complicated code 
Resource Sharing | Deadlocks and race-conditions, which are hard to debug
Better utilization of resources in a Multiprocessor architecture | Context switching overhead 
Can overlap I/O and computation | Exhibit unpredictable behavior

## Evaluation

When we look at the disadvantages of Multithreading, we begin to see a glaring pattern. Most of the disadvantages can be tackled by ensuring **good programming practices** and **lucid documentation** of the project. This would make it easy to track bugs that may occur due to race conditions.