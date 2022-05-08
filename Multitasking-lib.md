include <multitasking/task.h> to use

## Create a task
### `task_t* task_add(void* function, enum task_priority priority, uint32_t parent_pid);`
Creates a task which is then scheduled, task is automatically terminated if it's function returns
#### Parameters:
1. `void* function` on first switch to the task, it starts by calling the function received
2. `enum task_priority priority` defines ticks task runs at once, before switching to next task: TASK_PRIORITY_LOW=1 tick, TASK_PRIORITY_MEDIUM=2 ticks, TASK_PRIORITY_HIGH=3 ticks, TASK_PRIORITY_VERY_HIGH = 4 ticks
3. `uint32_t parent_pid` just used for searching purposes, if a task gets killed, all tasks with parent_pid equal to pid of killed task get terminated
#### Returns:
Pointer to task

## Pause and resume a task
### `void task_pause(task_t* task);`
Pauses a task
#### Parameters:
1. `task_t* task` pointer to task which should get paused
### `void task_resume(task_t* task);`
Resumes a task, sets its state to sleeping first, on next switch task_state gets checked and if it was not sleeping before, the task will continue
#### Parameters:
1. `task_t* task` pointer to task which should get resumed
## Sleep a task
### `void task_sleep(task_t* task, uint32_t ticks);`
Sets task's task_state to sleeping till ticks+pit_tick_get()
#### Parameters:
1. `task_t* task` pointer to task, which should sleep
2. `uint32_t ticks` time, the task should sleep in ticks
### void schedule_sleep(uint32_t ticks)
When called by a task, it sets the current task (so the caller) to task_state sleep and waits for next task_switch, when the task that called scheedule_sleep gets switched-to again it checks if it's already finished the time it should sleep and then returns
#### Parameters:
1. `uint32_t ticks` time, the task should sleep in ticks
## Kill a task
### `void task_kill(uint32_t pid);`
Terminates a task and all it's children
#### Parameters:
1. `uint32_t pid` pid of the task which should get terminated (and parent_pid of all the tasks that should also get terminated)
