# Lab 4.4 : Writing and Running Playbooks

#### 1. Create directory.

```powershell
student@pod-username-controller:~$ cd ~/
student@pod-username-controller:~$ mkdir -p playbook-basic/files
student@pod-username-controller:~$ cd playbook-basic
```
![create directory](../../images/4/lab-4.4/create_dir.png)

#### 2. Create ansible configuration.
```powershell
student@pod-username-controller:~$ vim ansible.cfg
```
```yml   
[defaults]
inventory = ./inventory
remote_user =student
```
![create ansible configuration](../../images/4/lab-4.4/create_ansible_conf.png)

#### 3. Create inventory.
```
student@pod-username-controller:~$ vim inventory
```
```
[web]
pod-username-managed1
```
![create inventory](../../images/4/lab-4.4/create_inventory.png)

#### 4. Create playbook.
```powershell
student@pod-username-controller:~$ echo "This is a test page." > files/index.html
```
```powershell
student@pod-username-controller:~$ vim site.yml
```
![create html page](../../images/4/lab-4.4/create_html.png)

```yml
---
- name: Install and start Apache 2
  hosts: web
  become: true
  tasks:
    - name: apache2 package is present
      apt: name=apache2 state=present

    - name: correct index.html is present
      copy:
        src: ./files/index.html
        dest: /var/www/html/index.html

    - name: Apache 2 is started
      service:
        name: apache2
        state: started
        enabled: true
```
![create playbook](../../images/4/lab-4.4/create_playbook.png)

#### 5. Run playbook.
```powershell
student@pod-username-controller:~$ ansible-playbook site.yml
```
![run playbook](../../images/4/lab-4.4/run_playbook.png)

#### 6. Verify webserver.
```powershell
student@pod-username-controller:~$ curl pod-username-managed1
```
![verify webserver](../../images/4/lab-4.4/verify_webservers.png)

## Summary
This sub modul is learn about writting and running playbooks, the steps is start with create directory, start create ansible configuration with declaration is inventory is in `./inventory` and the remote user on other pod is named `student`, then create inventory to declare group `web` had member is node `pod-aqmal101-managed1`.

Write html file in `files` directory, then create playbook to install and start `Apache 2` with host is in group `web` (pod-aqmal101-managed1), run task with `become` access right, the task is started with install `apache2`, copy index html from `./files/index.html` to `/var/www/html/index.html`, end with running `apache2` and apache will run automatically when boot started. 

To check running service you can use this command:
| Task | Command|
| --- | --- |
| View `web` group service via Ansible |	``ansible web -b -m service_facts`` |
| View `all` service in managed node | `ansible all -b -m service_facts` |
| View `all` service in managed node, with additional command filter | `ansible all -b -m command -a "systemctl list-units --type=service --state=running"` |
| Apache2 status check | `systemctl status apache2` |
| To check is Apache active | `systemctl is-active apache2` |
| View all running service | `systemctl list-units --type=service --state=running` |