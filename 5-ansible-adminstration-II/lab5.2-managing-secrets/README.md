# Lab 5.1 : Managing Secrets

1. Create directory.
    ```powershell
    student@pod-username-controller:~$ cd ~/
    student@pod-username-controller:~$ mkdir data-secret
    student@pod-username-controller:~$ cd data-secret
    ```
    ![create directory](../../images/5/lab5.2/create_dir.png)

2. Create ansible configuration.

    ```powershell
    student@pod-username-controller:~/data-secret$ vi ansible.cfg
    ```
    ```yml
    [defaults]
    inventory=./inventory
    remote_user=student
    ```
    ![create configuration](../../images/5/lab5.2/ansible.cfg.png)

3. Create inventory.
    ```powershell
    student@pod-username-controller:~/data-secret$ vi inventory
    ```
    ```yml
    [devservers]
    pod-username-managed1
    ```
    ![create inventory](../../images/5/lab5.2/inventory.png)

4. Create file secret.
    ```powershell
    student@pod-username-controller:~/data-secret$ vi secret.yml
    ```
    ```yml
    username: ansibleuser1
    pw: adinusa88
    ```
    ![create secret for user](../../images/5/lab5.2/secret.png)

5. Encrypt files secret.

    ```powershell
    student@pod-username-controller:~/data-secret$ ansible-vault encrypt secret.yml
    ```

    ```yml
    New Vault password: adinusa88
    Confirm New Vault password: adinusa88
    ```
    ![encrypt secret](../../images/5/lab5.2/vault_encrypt.png)

6. Create playbook.

    ```powershell
    student@pod-username-controller:~/data-secret$ vi create_users.yml
    ```
    
    ```yml
    - name: create user accounts for all our servers
      hosts: devservers
      become: true

      vars_files:
            - secret.yml
      tasks:
        - name: Creating user from secret.yml
          user:
            name: "{{username}}"
            password: "{{pw | password_hash('sha512')}}"
    ```
    ![create playbook](../../images/5/lab5.2/create_playbook.png)

7. Run playbook.
    ```powershell
    student@pod-username-controller:~/data-secret$ ansible-playbook --syntax-check \
    > --ask-vault-pass create_users.yml
    student@pod-username-controller:~/data-secret$ echo 'adinusa88' > vault-pass
    student@pod-username-controller:~/data-secret$ chmod 600 vault-pass
    student@pod-username-controller:~/data-secret$ ansible-playbook \
    > --vault-password-file=vault-pass create_users.yml
    ```
    ![syntax check](../../images/5/lab5.2/ansible_run_ask_vault_pass.png)

8. Verify user.
    ```powershell
    student@pod-username-controller:~$ ssh ansibleuser1@pod-username-managed1
    $ hostname
    $ whoami
    ```
    ![verify user](../../images/5/lab5.2/ssh_ansibleuser1.png)


## Summary
We learn how to managing secret with ansible, first create directory, configuration, inventory, secret file. Secret file contain username and password. then encrypt secret file and enter password.

Create playbook with hosts `devservers` with variable files is `secret.yml` task is to install `python3-passlib` for `localhost` / control node then create user using data from file `secret.yml`. the `python3-passlib` for hashing password.