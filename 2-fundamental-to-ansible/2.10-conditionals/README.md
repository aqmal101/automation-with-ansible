# Conditionals
In a playbook, you may want to execute different tasks, or have different goals, depending on the value of a fact (data about the remote system), a variable, or the result of a previous task. You may want the value of some variables to depend on the value of other variables. Or you may want to create additional groups of hosts based on whether the hosts match other criteria. You can do all of these things with conditionals.

- Basic example conditional

    ```powershell
    tasks:
    - name: Configure SELinux to start mysql on any port
        ansible.posix.seboolean:
        name: mysql_connect_any
        state: true
        persistent: yes
        when: ansible_selinux.status == "enabled"
    ```

- Conditional based on facts

    ```powershell
    tasks:
    - name: Shut down Debian flavored systems
        ansible.builtin.command: /sbin/shutdown -t now
        when: ansible_facts['os_family'] == "Debian"
    ```