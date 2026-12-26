# Lab 4.2 : Manage Ansible Inventory

#### 1. Create a custom inventory file in the working directory.

**Server Inventory Specifications**
| Hostname | Location | Purpose | Environment |
| :--- | :--- | :--- | :--- |
| pod-aqmal101-managed1 | Bogor | Webservers | Testing |
| pod-aqmal101-managed2 | Jakarta | Webservers | Development |


- Create the working directory, and change into it.
    ```powershell
    student@pod-username-controller ~$ mkdir ~/managing-inventory  
    student@pod-username-controller ~$ cd ~/managing-inventory   
    ```
    ![create dir](../../images/4/lab-4.2/mkdir.png)

- Create an inventory file in the working directory.
    
    Use the Server Inventory Specifications table as a guide. In addition, create a new group called Indonesia from the combined location group and add pod-username-contoller as ungrouped host.
    ```powershell
    student@pod-username-controller:~/managing-inventory$ vim inventory
    ```

    ```yaml
    pod-username-controller
    
    [Bogor]  
    pod-username-managed1  
    
    [Jakarta]  
    pod-username-managed2

    [WebServers]  
    pod-username-managed[1:2] 
    
    [Testing]  
    pod-username-managed1 
    
    [Development]  
    pod-username-managed2
    
    [Indonesia:children]    
    Jakarta
    Bogor
    ```
    ![inventory](../../images/4/lab-4.2/inventory.png)

#### 2. Verify the managed hosts or groups in the custom the inventory file.

- Check the list of all hosts.

    ```powershell
    student@pod-username-controller:~/managing-inventory$ ansible all -i inventory --list-hosts  
    ```
    ```powershell
    hosts (3):
        pod-username-controller
        pod-username-managed1
        pod-username-managed2
    ```
    ![all hosts](../../images/4/lab-4.2/all.png)


- Check the list of ungrouped hosts.
    ```
    student@pod-username-controller:~/managing-inventory$ ansible ungrouped -i inventory --list-hosts
    ```
    ```powershell
    hosts (1):
        pod-username-controller
    ```
    ![all hosts](../../images/4/lab-4.2/all.png)

- Check host pod-username-managed1 in the list of hosts in the inventory file.
    ```powershell
    student@pod-username-controller:~/managing-inventory$ ansible pod-username-managed1 -i inventory --list-hosts
    ```    
    
    ```powershell
    hosts (1):
        pod-username-managed1
    ```
    ![host pod-man1](../../images/4/lab-4.2/pod-man1.png)

- Check the list of hosts in the Development group.
    ```powershell
    student@pod-username-controller:~/managing-inventory$ ansible Development -i inventory  --list-hosts
    ```
    ```powershell
    hosts (1):
        pod-username-managed2
    ```
    ![group Development](../../images/4/lab-4.2/group_Dev.png)

- Check the list of hosts in the Testing group.
    ```powershell
    student@pod-username-controller:~/managing-inventory$ ansible Testing -i inventory  --list-hosts
    ``` 
    ```powershell
    hosts (1):  
        pod-username-managed1
    ```
    ![group Testing](../../images/4/lab-4.2/group_Test.png)

- Check the list of hosts in the Indonesia group.
    ```powershell
    student@pod-username-controller:~/managing-inventory$ ansible Indonesia -i inventory --list-hosts  
    ```
    ```powershell
    hosts (2):  
        pod-username-managed2
        pod-username-managed1  
    ```
    ![group Indonesia](../../images/4/lab-4.2/group_Idn.png)

    ## Summary
    In this sub modul, we learn how to create custom inventory, inventory is ansible analogy use to store value list of node/server/VM that to be managed or automated by controller node. We learn to create inventory that contain multiple group.