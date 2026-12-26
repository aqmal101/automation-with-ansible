# Lab 3.2 - Installing Ansible

> Execute on pod-aqmal101-controller

#### 1. Install the required package.
```powershell
student@pod-aqmal101-controller:~$ sudo apt update
student@pod-aqmal101-controller:~$ sudo apt install -y software-properties-common
```
![update](../../images/3/lab-3.2/apt_update.png)
![install](../../images/3/lab-3.2/apt_install_software-properties-common.png)

#### 2. Configure the PPA on pod-username-controller and install ansible.

```powershell
student@pod-aqmal101-controller:~$ sudo add-apt-repository --yes --update ppa:ansible/ansible
student@pod-aqmal101-controller:~$ sudo apt install ansible
student@pod-aqmal101-controller:~$ ansible --version
```
![add-apt-repository](../../images/3/lab-3.2/add-apt-repo.png)
![ansible install](../../images/3/lab-3.2/apt_install_ansible.png)
![ansible version](../../images/3/lab-3.2/ansible_ver.png)

#### 3. Setup default configuration ansible.
```powershell
student@pod-aqmal101-controller:~$ sudo mkdir -p /etc/ansible
student@pod-aqmal101-controller:~$ sudo vim /etc/ansible/hosts
```
![mkdir](../../images/3/lab-3.2/mkdir_ans_hosts.png)
```
pod-aqmal101-managed1
[webservers]
pod-aqmal101-managed2
```
![ansible hosts](../../images/3/lab-3.2/ans_hosts.png)

#### 4. Show all hosts from inventory.

```powershell
student@pod-aqmal101-controller:~$ ansible all --list-hosts
```
![all hosts](../../images/3/lab-3.2/all.png)

#### 5. Show ungrouped hosts from inventory.
```powershell
student@pod-aqmal101-controller:~$ ansible ungrouped --list-hosts
```
![ungrouped](../../images/3/lab-3.2/ungrouped.png)

#### 6. Show hosts in group webservers.
```powershell
student@pod-aqmal101-controller:~$ ansible webservers --list-hosts
```
![webservers](../../images/3/lab-3.2/webservers.png)

#### 7. Check ping to all node.
```powershell
student@pod-aqmal101-controller:~$ ansible all -m ping
```
![ping](../../images/3/lab-3.2/ping.png)