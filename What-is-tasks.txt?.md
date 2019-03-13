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

## The Task keyword
The `Task`keyword tells the program that a new task will start. Everything within the `{ }` is a property of that task. `Cisco Trunk` is the name. Anything after the `Task` keyword will be set as the name of the task.

## The Vlans Keyword
`vlans[1,10,20]` specifies which VLANs are required for the config to be valid. In this example, VLAN 1, 10 and 20 is required, and the program will check if these are found in the config. If there are additional VLANS found in the config, but they are not listed in the `tasks.txt` file, the program will keep the vlan in its memory but it will not use it compare it to anything. The config requires each VLAN to be untagged on at least 1 port. 

## The Trunk Keyword
`trunk[10,20]` specifies which VLANS that must be trunked on at least 1 port for the config to be valid. There is no requirement to which port a vlan must be trunked on. Same with `vlans[]`, unused trunked VLANS will just be kept in memory and not used. 

## Commands
```
hostname
ip
```
Anything that is not `vlans[]` or `trunk[]` are treated as commands that must be present in the config for it to be valid. 
In this example, `hostname` and `ip` is commands, and the progam will try to find these commands in the config. The program will search for lines in the config that __starts with__ the command entered in `tasks.txt`. if you have `hostname Tobias` in the config, the program will find it valid when it finds just `hostname`. However, if you have `hostname Tobias` in the task, the program will only find the config valid if it can find `hostname Tobias` This is because that the second parameter of the `hostname` command will always be different for every user, so using incomplete commands is sometimes the best way to ensure that everybody can use the task.

