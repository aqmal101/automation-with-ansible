# Lab 4.1 : Ad Hoc Command

#### 1. Show Hostname All Node
```powershell
student@pod-username-controller:~$ ansible all -m command -a "hostname"
```
![show hostname all node](../../images/4/lab-4.1/hostname_all.png)

#### 2. Show facts from managed1.
```powershell
student@pod-username-controller:~$ ansible pod-username-managed1 -m setup 
```
![show fact pod managed1](../../images/4/lab-4.1/pod2_setup.png)

#### 3. Check information localhost.
```powershell
student@pod-username-controller:~$ ansible localhost -m command -a 'id'
student@pod-username-controller:~$ ansible localhost -u student -m command -a 'id'
```
![check information about localhost](../../images/4/lab-4.1/check_localhost.png)

#### 4. Update content to file /etc/motd.
```powershell
student@pod-username-controller:~$ ansible pod-username-managed1 --become -u student -m copy -a "content='Executed by Ansible\n' dest=/etc/motd"

student@pod-username-controller:~$ ansible pod-username-managed1 -u student -m command -a 'cat /etc/motd'
```
![update content of Massage of the Day (/etc/motd)](../../images/4/lab-4.1/update_motd.png)

#### 5. Verify.
```powershell
student@pod-username-controller:~$ ssh pod-username-managed1
...

Executed by Ansible
student@pod-username-managed1:~$ exit
logout
Connection to pod-username-managed1 closed.
student@pod-username-controller:~$ 
```
![verify the content of /etc/motd has changed](../../images/4/lab-4.1/verify.png)


### Summary
This sub modul test to understand ad hoc (one line) command to execute task without write on file Playbook. Here we learn command to show hostname from other node, view other node specification, check localhost information with access right excalation `--become` its act like `root` and run command with user such a `student`, we also update content of file from another pod and check to verify. 