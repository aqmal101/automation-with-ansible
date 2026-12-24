# Modules
Modules (also referred to as “task plugins” or “library plugins”) are discrete units of code that can be used from the command line or in a playbook task.

Let's see how to execute three different modules from the command line.

```powershell
ansible workerservers -m service -a "name=httpd state=started"
ansible workerservers -m ping
ansible workerservers -m command -a "/sbin/reboot -t now"
```

Each module supports taking arguments. Nearly all modules take key=value arguments, space delimited. Some modules take no arguments, and the command/shell modules simply take the string of the command you want to run.

For a list of all available modules, run this command from terminal :

```powershell
ansible-doc -l
```

Accessing the documentation for each module from terminal run command:
```powershell
ansible-doc service
```