# Loop

Sometimes you want to repeat a task multiple times. In computer programming, this is called a loop. Common Ansible loops include changing ownership on several files and/or directories with the file module, creating multiple users with the user module, and repeating a polling step until a certain result is reached. Ansible offers two keywords for creating loops: loop and with_.

Ansible loop provides a lot of methods to repeat certain tasks until a condition is met.

- Simple iterative

    ```powershell
    - name: Add several users
    ansible.builtin.user:
        name: "{{ item }}"
        state: present
        groups: "wheel"
    loop:
        - testuser1
        - testuser2
    ```

- Iterative with list of hashes

    ```powershell
    - name: Add several users
    ansible.builtin.user:
        name: "{{ item.name }}"
        state: present
        groups: "{{ item.groups }}"
    loop:
        - { name: 'testuser1', groups: 'wheel' }
        - { name: 'testuser2', groups: 'root' }
    ```