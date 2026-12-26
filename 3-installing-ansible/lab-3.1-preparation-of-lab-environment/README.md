# Lab 3.1 : Preparation of Lab Environment

This guide is intended to independently setup the Automation with Ansible lab environment on a Virtual Box. This training uses 3 virtual machine with detailed specifications as follows.

| No | VM | Specs | NAT Network (enp0s3) | Host Only Network (enp0s8) | Internal Network (enp0s9) |
| --- | --- | --- | --- | --- | --- |
| 1 | Ansible-controller | 1vCPU, 1GB RAM | 192.168.0.11/24 | 10.10.10.11/24 | 10.7.7.10/24 |
| 1 | `Ansible-managed1` | 1vCPU, 1GB RAM | 192.168.0.12/24 | 10.10.10.12/24 | 10.7.7.20/24 |
| 1 | `Ansible-managed2` | 1vCPU, 1GB RAM | 192.168.0.13/24 | 10.10.10.13/24 | 10.7.7.30/24 |

---

## Setup NAT
1. To create a new **NAT Network**, click **File** menu, select the **Tools** option and select **Network Manager Option**.
2. On the **Network** tab, select **NAT Network** menu and select **Create**.
3. Then enter the network ip that will be used `192.168.0.0/24` and click **ok**.

    ![setup NAT](../../images/3/lab-3.1/setup_nat.png)
    

## Setup Host Only
1. For Host-Only Network configuration, select **Host-Only Network** in menu.

2. In Host-Only Network Menu on the Adapter tab enter IP `10.10.10.1`, netmask `255.255.255.0`, Disable DHCP and then **Apply**.
    
    ![setup Host Only](../../images/3/lab-3.1/setup_host_only.png)

## Import VM
1. To import a vm, click the **File** menu and select **Import Appliance...**

2. On the import virtual Appliance tab, in the File column enter the ova file that was downloaded previously, then click Next, change the name to `Ansible-controller` then **Finish** and wait for the process.
    ![import appliance](../../images/3/lab-3.1/import_file.png)
    ![set name appliance](../../images/3/lab-3.1/setname.png)


## Clone VM
1. Right-click on the `Ansible-controller` vm and select **Clone**.
    ![clone vm](../../images/3/lab-3.1/clone_ans1.png)

2. Change the name to ``Ansible-managed1`` and click **Next**
3. In Clone Type select Full Clone and click Finish
    ![set name for ansible clone 1](../../images/3/lab-3.1/set_ans_clone1.png)

4. Right-click on the `Ansible-controller` vm again and select `Clone`
    ![set name for ansible clone 2](../../images/3/lab-3.1/clone_ans2.png)

5. Change the name to ``Ansible-managed2`` and click **Next**
6. In Clone Type select **Full Clone** and click **Finish**
    ![set name for ansible clone 2](../../images/3/lab-3.1/set_ans_clone2.png)



## Network Configuration and Hosts Configuration on VM Ansible-controller
1. Turn on the vm `Ansible-controller` with click start
2. The console will then open, and login. 
3. Edit `/etc/netplan/50-cloud-init.yaml` replace as below
    ![50-cloud-init.yaml](../../images/3/lab-3.1/50-cloud-init.yaml1.png)
4. Use the `sudo netplan apply` command to apply the latest network configuration, then Verify with the ip a command.
5. Change hostname to `pod-username-controller`
    ![change hostname](../../images/3/lab-3.1/pod1-hostname-before.png)
    ![change hostname](../../images/3/lab-3.1/pod1-hostname-after.png)
6. Map host on `/etc/hosts`
    ![image](../../images/3/lab-3.1/maphost_pod.png)


### Network Configuration and Hosts Configuration on VM `Ansible-managed1`
1. Turn on the vm `Ansible-managed1` with click start
2. The console will then open, and login. 
3. Edit `/etc/netplan/50-cloud-init.yaml` replace as below
    ![image](../../images/3/lab-3.1/50-cloud-init.yaml2.png)
4. Use the sudo netplan apply command to apply the latest network configuration, then Verify with the ip a command.
5. Change hostname to `pod-username-managed1`
6. Map host on `/etc/hosts`
    ![image](../../images/3/lab-3.1/maphost_pod.png)


### Network Configuration and Hosts Configuration on VM `Ansible-managed2`
1. Turn on the vm `Ansible-managed2` with click start
2. The console will then open, and login. 
3. Edit `/etc/netplan/50-cloud-init.yaml` replace as below
    ![image](../../images/3/lab-3.1/50-cloud-init.yaml3.png)
4. Use the sudo netplan apply command to apply the latest network configuration, then Verify with the ip a command.
5. Change hostname to `pod-username-managed2`
6. Map host on `/etc/hosts`
        ![image](../../images/3/lab-3.1/maphost_pod.png)

Create and Distribute SSH Keygen
Execute on all nodes

1. Create a ssh-keygen so you can ssh without a password
    ```powershell
    student@pod-username-controller:~$ ssh-keygen
    student@pod-username-managed1:~$ ssh-keygen
    student@pod-username-managed2:~$ ssh-keygen
    ```

2. Copy all public key from regular user to all nodes

    ```powershell
    student@pod-username-controller:~$ ssh-copy-id student@pod-username-controller
    student@pod-username-controller:~$ ssh-copy-id student@pod-username-managed1
    student@pod-username-controller:~$ ssh-copy-id student@pod-username-managed2
    ...
    student@pod-username-managed1:~$ ssh-copy-id student@pod-username-controller
    student@pod-username-managed1:~$ ssh-copy-id student@pod-username-managed1
    student@pod-username-managed1:~$ ssh-copy-id student@pod-username-managed2
    ...
    student@pod-username-managed2:~$ ssh-copy-id student@pod-username-controller
    student@pod-username-managed2:~$ ssh-copy-id student@pod-username-managed1
    student@pod-username-managed2:~$ ssh-copy-id student@pod-username-managed2
    ```


3. Check if the host can access without using a password (passwordless).

    ```powershell
    student@pod-username-controller:~$ ssh student@pod-username-controller "whoami; hostname"
    student@pod-username-controller:~$ ssh student@pod-username-managed1 "whoami; hostname"
    student@pod-username-controller:~$ ssh student@pod-username-managed2 "whoami; hostname"
    ...
    student@pod-username-managed1:~$ ssh student@pod-username-controller "whoami; hostname"
    student@pod-username-managed1:~$ ssh student@pod-username-managed1 "whoami; hostname"
    student@pod-username-managed1:~$ ssh student@pod-username-managed2 "whoami; hostname"
    ...
    student@pod-username-managed2:~$ ssh student@pod-username-controller "whoami; hostname"
    student@pod-username-managed2:~$ ssh student@pod-username-managed1 "whoami; hostname"
    student@pod-username-managed2:~$ ssh student@pod-username-managed2 "whoami; hostname"
    ```

4. Create swap file. Only executed in the controller
    ```powershell
    #creating a file which will be used for swap:
    sudo fallocate -l 2G /swapfile

    #Only the root user should be able to write and read the swap file. Set the correct permissions by typing:
    sudo chmod 600 /swapfile

    #Use the mkswap utility to set up a Linux swap area on the file:
    sudo mkswap /swapfile

    #Activate the swap file using the following command:
    sudo swapon /swapfile

    #To make the change permanent open the /etc/fstab file. add to new line don't change anything already exist:
    #sudo vim /etc/fstab
    #and paste the following line:
    ...
    /swapfile swap swap defaults 0 0
    ...
    #verify
    sudo swapon --show
    ```

### Configuring nusactl requirements
Execute this config only in pod-username-controller

1. Create the `/home/student/.nusactl/hosts.yaml` file

    ```powershell
    student@pod-username-controller:~$ vim /home/student/.nusactl/hosts.yaml
    ...
    nodes:
    pod-controller: "10.7.7.10" #IP enp0s9 controller
    pod-managed1: "10.7.7.20" #IP enp0s9 Managed1
    pod-managed2: "10.7.7.30" #IP enp0s9 Managed2
    ssh-key: "/home/student/.ssh/id_rsa" # must be static path
    ssh-passwd: "academy123" # change the password and password must be same every node
    ```
    > Note : Be careful this yaml file is sensitive to indents and spaces make sure it is the same as the guide.

2. automate ssh-add automatically when logged in

    ```powershell
    sudo apt install -y keychain && echo "eval $(keychain -q --eval id_rsa)" >> .bashrc && source .bashrc
    ```