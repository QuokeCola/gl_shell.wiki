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

In this tutorial, we will create a job combined with GUI and command line.

First, click on “File” -> “Home Directory”. This webpage shows your files in the Great Lakes cluster. You can upload the code you want to run on the Great Lakes cluster here. However, simply uploading the code will not make the great cluster run the code. In this case, we will compose a bash script for SLURM to make great lakes execute our code. 

![image](https://github.com/QuokeCola/gl_shell/assets/43491767/3059a270-0e4a-4aee-b52d-04b2a5d71627)

## Submitting our code to SLURM

Remember that the Great Lakes uses SLURM as the workload manager. SLURM can be regard as a factory manager. When submitting the code, you need to also tell the manager how many workshops (node), how many workers (cores) and how long you will need to execute the code. And here is a SLURM header template:
```sh
#!/bin/bash
#SBATCH --account=okwudire0 
#SBATCH --time=00:30:00
#SBATCH --nodes=1
#SBATCH --ntasks-per-node=8
#SBATCH --mem=6000m
#SBATCH --job-name=YOUR_JOB_NAME
#SBATCH --mail-type=ALL

### Your following shell scripts starts here
```

Now we will explain the code line by line. 

`#!/bin/bash` just tell the cluster what types of shell you will use. For some scripts, `#!/bin/sh` will be used. This can be regard as a standard format. You can leave this unchanged. 

The lines start with `#SBATCH` is for telling the manager (SLURM) the information "how many workshops (node), how many workers (cores) and how long you will need to execute the code".

```
#SBATCH --account=okwudire0 
```
`--account=xxx` tells SLURM which account is used to submit the code so it can charges from that account. `okwudire0` is our group's SLURM account. Another option is `engin1`. `engin1` is a shared account for Engineering department. You can check the [[link](https://caen.engin.umich.edu/rc/account/coe-shared/)] here for more details. Basically `engin1` has more restriction.

```
#SBATCH --time=00:30:00
```

`--time` tells SLURM how long the code will execute. Note that when the wall time was hit, SLURM will kill the process and maybe you could not get the result (if the code is only going to produce the result at the end). However, really long wall time might make your code queued for a long time becasue SLURM could not find a good time slot for your job. So make good estimation of the job how long it will run.

```
#SBATCH --nodes=1
```
`--node` tells SLURM how many nodes (computers) you will use. For now, we will use 1. To run a job with cross nodes, you need to use some system level packages suchs as MPI, which will be mentioned later.

```
#SBATCH --ntasks-per-node=8
```
`--ntasks-per-node` tells SLURM how many cores it need for a node. The cores will share the same memory and is able to execute code parallely. Core level computing can be implemented by code. For example, in C++, `std::thread thread_object (callable);` can be used create multi-thread programs. The thread can be run on different cores to speed up the code.

```
#SBATCH --mem=6000m
```
`--mem` tells SLURM how much memory it is required. If you have insufficient memory, your code might be killed and the job will fail.

```
#SBATCH --job-name=YOUR_JOB_NAME
```
`--job-name` tells SLURM the name of your submitted job. The job you submitted will show in "jobs->active jobs" page. You can choose what ever job name you want, just don't make yourself confusing.
![image](https://github.com/QuokeCola/gl_shell/assets/43491767/2d157098-f1f1-4ae7-bac3-0c8f76641873)

```
#SBATCH --mail-type=ALL
```
The great lakes will send emails to you about the status of your job. `--mail-type` tells SLURM what types of events should notify you, for this job. 

> `--mail-type=<type>`

> Notify user by email when certain event types occur. Valid type values are `NONE`, `BEGIN`, `END`, `FAIL`, `REQUEUE`, `ALL` (equivalent to `BEGIN, END, FAIL, INVALID_DEPEND, REQUEUE, STAGE_OUT`), `INVALID_DEPEND` (dependency never satisfied), `STAGE_OUT` (burst buffer stage out and teardown completed), `TIME_LIMIT`, `TIME_LIMIT_90` (reached 90 percent of time limit), `TIME_LIMIT_80` (reached 80 percent of time limit), and `TIME_LIMIT_50` (reached 50 percent of time limit). Multiple type values may be specified in a comma separated list. The user to be notified is indicated with `--mail-user`.

> `--mail-user=<user>`

> User to receive email notification of state changes as defined by `--mail-type`. The default value is the submitting user.

[[source](https://slurm.schedmd.com/salloc.html)] -- In the middle of page


