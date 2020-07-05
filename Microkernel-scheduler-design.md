The scheduler is based on the same idea as CFS, but with some key differences:
1. The ready data structure is not a Red-Black tree, but an actual heap, implemented with nodes, not in consecutive space.
2. `schedule` receives a boolean parameter `reinsert`. It starts popping processes, and when finds one suitable, launches it. `reinsert` tells the scheduler that, before start popping from the heap, it inserts back the current process.
3. The scheduler contains no data structure to keep track of blocked processes, that's the duty of the section of the microkernel (or userspace program) that blocked it.

Jochen Liedtke's ideas are implemented. In specific, direct process switch: when a process sends a message, the scheduler is avoided and the receiver gets called immedately. However, lazy queueing is not: there's no need for it because of point 3.