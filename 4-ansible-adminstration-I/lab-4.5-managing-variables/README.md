# Lab 4.5 : Managing Variables

#### 1. Create a directory.
```powershell
student@pod-username-controller:~$ cd ~
student@pod-username-controller:~$ mkdir data-variables/
student@pod-username-controller:~$ cd data-variables/
```
![create directory for ansible](../../images/4/lab-4.5/create_dir.png)

#### 2. Create ansible local configuration.
```powershell
student@pod-username-controller:~$ vim ansible.cfg
```
```yml
[defaults]
inventory = ./inventory
remote_user = student
host_key_checking = False
```
![create ansible configuration](../../images/4/lab-4.5/ansible.cfg.png)

#### 3. Create an inventory.
```powershell
student@pod-username-controller:~$ vim inventory
```
```yml
[webserver]
pod-username-managed2
```
![create inventory](../../images/4/lab-4.5/inventory.png)

#### 4. Create playbook.
```powershell
student@pod-username-controller:~$ vim playbook.yml
```
```yml
---
- name: Install and Ensure the Apache2 service started
  hosts: webserver
  become: true
  vars:
    web_pkg: apache2
    web_service: apache2
    python_pkg: python3-urllib3

  tasks:
    - name: Required packages are installed and up to date
      apt:
        update_cache: yes
        force_apt_get: yes
        name:
          - "{{web_pkg}}"
          - "{{python_pkg}}"
        state: latest

    - name: The {{web_service}} service is started and enabled
      service:
         name: "{{web_service}}"
         enabled: true
         state: started

    - name: Web content is in place
      copy:
        content: "Hello World! ansible is fun."
        dest: /var/www/html/index.html

- name: Verify the web server is accessible
  hosts: localhost
  tasks:
    - name: Testing web server
      uri:
        url: http://pod-username-managed2
        status_code: 200
        return_content: yes
      register: Result

    - name: Print Ouput web server
      debug:
        var: Result.content
```

![create playbook](../../images/4/lab-4.5/playbook.png)

#### 5. Running playbook.
```powershell
student@pod-username-controller:~$ ansible-playbook --syntax-check playbook.yml
student@pod-username-controller:~$ ansible-playbook playbook.yml
```
![syntax check playbook ](../../images/4/lab-4.5/playbook_syntax_check.png)
![run playbook ](../../images/4/lab-4.5/run_playbook.png)

#### 6. Verify webserver.
```powershell
student@pod-username-controller:~$ curl pod-username-managed2
```
![verify webserver with curl](../../images/4/lab-4.5/curl.png)


## Summary


## Troubleshoot
![error package](../../images/4/lab-4.5/error_proccess.png)

#### Error:
```yml
E: Could not get lock /var/lib/dpkg/lock-frontend.
It is held by process 1755 (unattended-upgr)
```
- `/var/lib/dpkg/lock-frontend` adalah lock yang digunakan untuk mencegah beberapa proses pengelolaan paket berjalan bersamaan.
- `process 1755` adalah PID proses yang sedang memegang lock.
- `unattended-upgr` merupakan proses pembaruan paket otomatis Ubuntu.

#### Reason:
Error happen during ansible also get `apache2` and `python3-urllib` 

```powershell
apt-get install apache2=2.4.52-1ubuntu4.29 python3-urllib3=1.26.5-1~exp1ubuntu0.8
```
#### Troubleshoot Steps:
1. View running process, run with ansible (remotly)
    ```powershell
    ansible pod-aqmal101-managed2 -b -m command -a "ps -fp 1755"
    ```
    ![view running 1755](../../images/4/lab-4.5/view_running_proccess_node2.png)

2. Check who handle APT lock
    ```powershell
    ansible pod-aqmal101-managed2 -b -m shell -a "ps -ef | grep -E 'apt|dpkg|unattended' "
    ```

3. Check is the process still running
    ```powershell
    ansible pod-aqmal101-managed2 -b -m command -a "systemctl status unattended-upgrades"
    ```
    ![view running 1755](../../images/4/lab-4.5/view_running_proccess_node2.png)

4. Recomended Step\
  add `lock_timeout` in task API playbook
  example:
    ```yml
    ...
     tasks:
    - name: Required packages are installed and up to date
      apt:
        update_cache: yes
        force_apt_get: yes
        name:
          - "{{web_pkg}}"
          - "{{python_pkg}}"
        state: latest
        update_cache: true
        lock_timeout: 300
    ```
    > Ansible will wait maximal 300 seconds to get APT lock.

