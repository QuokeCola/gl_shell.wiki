# Using Great Lakes Cluster
## Introduction

If you find that your simulation or training code runs extremely slowly, one option is to use clusters. However, the cost of HPC services on the market can be very high; you can easily spend thousands of dollars if you have multiple large pieces of code to run. 
 
![image](https://github.com/QuokeCola/gl_shell/assets/43491767/28dc1843-c4ee-4f7f-9efd-d9975488d839)

Fortunately, the University of Michigan has several clusters available for our research. Among them, the Great Lakes cluster is the largest. 

> “The Great Lakes Slurm cluster is a campus-wide computing cluster that serves the broad needs of researchers across the university. The Great Lakes HPC Cluster replaced Flux, the shared research computing cluster that served over 300 research projects and 2,500 active users.”
Professor Okwudire has applied for a root account for our lab. In this case, we can use this powerful tool to boost our research. Before starting to introduce how to use it, it would be beneficial for us to know the architecture first. In this way, we could figure out the appropriate way to fully utilize the Great Lakes’ performance.

## Architecture of Great Lakes (or Other Clusters)

You might wonder, with 2500 active users, what the cluster looks like and how it can manage to run so many tasks simultaneously? Unlike our personal PC, 

> 'A computer cluster is a set of computers that work together so that they can be viewed as a single system.' 

We call a single 'computer' in the cluster a 'node'. A node in the cluster can be regarded as a single individual computer with a CPU, GPUs, memory, and storage device on it. Note that a node contains multiple cores; these cores share the same memory and can perform parallel computing. Essentially, the code can be run on cores on different nodes. Great Lakes uses [Slurm Workload Manager](https://slurm.schedmd.com/documentation.html) to organize the work that was submitted to the cluster. The figure below shows the architecture:

![Architecture](https://github.com/QuokeCola/gl_shell/assets/43491767/e7ecb74c-bb01-429c-9c87-7856b201c8ad)

The biggest advantage of this system, compared to our PC, is parallel computing. For a cluster, it is common to use server processors (like Intel XEON or AMD EPYC) with more cores than the same generation personal computers. Thus, when running a multi-process program, this allows a single node to run faster than personal computers. Furthermore, the high-speed local network in the cluster system allows nodes to communicate with each other and perform larger-scale computations.

**It is important to know that performing parallel computations in a single node with multiple cores is much easier than incorporating multiple nodes.** Please keep this in mind because this document will introduce how to use the Great Lakes cluster step by step.

## General using

First, we need to create a cluster login account through this [[link](http://arc-ts.umich.edu/login-request)]. Just type your info and the IT team will create an account for you in several days.

Once you have your cluster login account, you can check your account status in these pages: 

https://portal.arc.umich.edu/ (To check the remaining resources, group members, the SLURM account you get access to)

https://greatlakes.arc-ts.umich.edu/pun/sys/dashboard/ (Your Great Lakes cluster interface, for submitting/checking your tasks, checking files).

The second link would be our most used link for submitting and managing our jobs. When you login, you will find a webpage that shows the functions of them.

![image](https://github.com/QuokeCola/gl_shell/assets/43491767/d9cddba4-7544-4aa9-9ef6-addd63196138)
