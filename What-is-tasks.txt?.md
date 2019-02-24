`Tasks.txt` is the file that lists all the assignments that the program will compare your Cisco switch config.

An example task will look like this:

```
Task Cisco Trunk{
vlans[1,10,20]
trunk[10,20]
hostname
ip
}
```
Let's break it down. 

The `Task`keyword tells the program that a new task will start. Everything within the `{}` is a property of that task. `Cisco Trunk` is the name of the task. Anything after the `Task` keyword will be set as the name of the task.

