When a computer with jotaOS installed is switched on, or a Live CD is booted from, the following boot sequence take place, with each firing the next one:
1. [JBoot](https://github.com/jotaOS/jotaOS/wiki/JBoot) is executed. If the computer boots from a Live CD, its JBoot is only one stage. If jotaOS is installed on the hard disk, its two stages will execute.
2. The [prekernel](https://github.com/jotaOS/jotaOS/wiki/prekernel) is launched, which loads essential drivers (ELFs only) into memory.
3. The [kernel](https://github.com/jotaOS/jotaOS/wiki/kernel) is called, which prepares most of the OS core functionality, and prepares the ELFs left in memory by the prekernel for execution.
4. [`init`](https://github.com/jotaOS/jotaOS/wiki/init) is ran, which starts the core processes prepared by the kernel.
5. [`init2`](https://github.com/jotaOS/jotaOS/wiki/init2) is invoked, which will execute non-core processes that might be needed for the environment.
6. [MSS](https://github.com/jotaOS/jotaOS/wiki/MSS) is executed, and the system is ready to be used.