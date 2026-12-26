# Lab 4.3 : Managing Ansible Configuration Files

#### 1. Create a new directory.
```powershell
student@pod-username-controller:~$ cd ~/
student@pod-username-controller:~$ mkdir -p deploy-review
student@pod-username-controller:~$ cd deploy-review
```
![create directory](../../images/4/lab-4.3/create_dir.png)

#### 2. Create ansible configuration.
```powershell
student@pod-username-controller:~/deploy-review$ vim ansible.cfg
```
```yml
[defaults]
inventory = ./inventory
remote_user = student
host_key_checking = False
```
![create ansible configuration](../../images/4/lab-4.3/ansible.cfg.png)

#### 3. Create inventory.
```powershell
student@pod-username-controller:~/deploy-review$ vim inventory
```
```yml
[servers]
pod-username-managed1
pod-username-managed2
```
![create inventory](../../images/4/lab-4.3/create_inventory.png)

#### 4. Run ansible with ad-hoc command.
```powershell
student@pod-username-controller:~/deploy-review$ ansible servers -m command -a 'id'
...
student@pod-username-controller:~/deploy-review$ ansible servers -m copy \
> -a "content='This server is managed by Ansible. \n' dest=/etc/motd" --become
...
student@pod-username-controller:~/deploy-review$ ansible servers -m command -a 'cat /etc/motd'
```
![view id servers](../../images/4/lab-4.3/ansible_servers_id.png)
![update motd content](../../images/4/lab-4.3/ansible_update_motd.png)
![view motd](../../images/4/lab-4.3/ansible_view_motd.png)

#### 5. Verify.
```powershell
student@pod-username-controller:~/deploy-review$ ssh pod-username-managed1 "whoami; cat /etc/motd"
student@pod-username-controller:~/deploy-review$ ssh pod-username-managed2 "whoami; cat /etc/motd"
```
![verify update result](../../images/4/lab-4.3/verify_result.png)

## Summary
This sub modul is learn about declare ansible inventory configuration, the ansible configuration run automatically marks with `[defaults]`, the inventory is located on same directory `./inventory`, both node use `student` user as remote user, and disable SSH host key checking.

We declare inventory with servers is node `pod-aqmal101-managed1` and `pod-aqmal101-managed2`, then run ansible to display 'id' from `servers` (both node), update both Massage of The Day (`/etc/motd`), and verify the update with ssh to both node. 