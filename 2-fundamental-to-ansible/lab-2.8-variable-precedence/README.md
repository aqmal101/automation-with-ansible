# Variable Precedence
Ansible variable precedence, sometimes also referred to as variable priority or hierarchy, determines which value will be assigned to a variable when that variable is defined in multiple places. The general principle is that the more specific declarations will override the more general ones.

### What is the order of precedence for Ansible variables?

- Command line values (for example, -u my_user, these are not variables)

- Role defaults (defined in role/defaults/main.yml)

- Inventory file or script group vars

- Inventory `group_vars/all`

- Playbook `group_vars/all`

- Inventory `group_vars/*`

- Playbook `group_vars/*`

- Inventory file or script host vars

- Inventory `host_vars/*`

- Playbook `host_vars/*`

- host facts / cached set_facts

- Play vars

- Play vars_prompt

- Play vars_files

- Role vars (defined in role/vars/main.yml)

- Block vars (only for tasks in block)

- Task vars (only for the task)

- `include_vars`

- set_facts / registered vars

- role (and include_role) params

- include params

extra vars (for example, -e "user=my_user")(always win precedence)

### Source
[Ansible Variable Precedence, Roger Perkin, Network Automation & AI for Network Engineers, 2026](https://www.rogerperkin.co.uk/network-automation/ansible/ansible-variable-precedence/)