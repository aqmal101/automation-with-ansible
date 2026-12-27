# Lab 4.6 : Using Jinja 2 Template

#### 1. Create directory.
```powershell
student@pod-username-controller:~$ cd ~
student@pod-username-controller:~$ mkdir jinja2-template
student@pod-username-controller:~$ cd ~/jinja2-template
```
![create directory jinja](../../images/4/lab-4.6/create_dir.png)

#### 2. Create inventory.
```powershell
student@pod-username-controller:~$ vim inventory
```
```yml
[webservers]
pod-username-managed1
```
![create inventory](../../images/4/lab-4.6/inventory.png)

#### 3. Create playbook.
```powershell
student@pod-username-controller:~$ vim site.yml
```
```yml
---
- name: install and start apache2
  hosts: webservers
  become: true

  tasks:
    - name: ensure apache2 package is present
      apt:
        name: apache2
        state: present
        update_cache: yes
        force_apt_get: yes

    - name: restart apache2 service
      service: name=apache2 state=restarted enabled=yes

    - name: copy index.html
      template: src=<username>.html.j2 dest=/var/www/html/<username>.html
```

![create playbook site.yml](../../images/4/lab-4.6/create_playbook.png)

#### 4. Create Jinja 2 template.
```powershell
student@pod-username-controller:~$ vim <username>.html.j2
```
```yml
Hello World!
This is <username> site.
```
![create jinja2 template](../../images/4/lab-4.6/aqmal101.html.j2.png)

#### 5. Run playbook.
```powershell
student@pod-username-controller:~$ ansible-playbook -i inventory site.yml
```
![run playbook](../../images/4/lab-4.6/ansible_run.png)


#### 6. Verify.
```powershell
student@pod-username-controller:~$ curl pod-username-managed1/<username>.html
```
![curl](../../images/4/lab-4.6/curl.png)



## Summary
This sub modul is learn to use `jinja2 template`, its starts declare inventory with `pod-managed2` as a webservers, then declare task to install package `apache2`, restart services and then copy html from local to remote destination. Before running playbook, checking the syntax to make sure the syntaxs is correct and there is no typo, then run playbook and verify result with `curl`.
