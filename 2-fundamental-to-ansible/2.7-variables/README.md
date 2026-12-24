# Variables
Ansible uses variables to manage differences between systems. To represent the variations among those different systems, you can create variables with standard YAML syntax, including lists and dictionaries. You can define these variables in your playbooks, in your inventory, in re-usable files or roles, or at the command line. You can also create variables during a playbook run by registering the return value or values of a task as a new variable.

After you create variables, either by defining them in a file, passing them at the command line, or registering the return value or values of a task as a new variable, you can use those variables in module arguments, in conditional “when” statements, in templates, and in loops.

### Valid Variable :

- foo
- foo_env
- foo_port
- foo5, _foo

### Invalid Variable:

- *foo, Python keywords such as async and lambda
- playbook keywords such as environment
- foo-port, foo port, foo.port
- 5foo, 12

### Example usage variables

```powershell
---
- hosts: all
  remote_user: root
  vars:
    favcolor: blue
  vars_files:
    - /vars/external_vars.yml

  tasks:
  - name: This is just a placeholder
    ansible.builtin.command: /bin/echo foo
```