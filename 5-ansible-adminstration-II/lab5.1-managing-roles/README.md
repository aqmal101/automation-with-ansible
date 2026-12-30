# Lab 5.1 : Managing Roles

1. Create directory.
    ```powershell
    student@pod-username-controller:~$ cd ~/
    student@pod-username-controller:~$ mkdir role-create
    student@pod-username-controller:~$ cd role-create
    ```

2. Create ansible configuration.

    ```powershell
    student@pod-username-controller:~/role-create$ vi ansible.cfg
    ```
    ```yml
    [defaults]
    inventory=./inventory
    remote_user=student
    ```

3. Create inventory.
    ```powershell
    student@pod-username-controller:~/role-create$ vi inventory
    ```
    ```yml
    [webservers]
    pod-username-managed1
    pod-username-managed2
    ```

4. Create roles.

    ```powershell
    student@pod-username-controller:~/role-create$ mkdir roles
    student@pod-username-controller:~/role-create$ cd roles
    student@pod-username-controller:~/roles-create/roles$ ansible-galaxy init myvhost
    ```

    ```powershell
    student@pod-username-controller:~/roles-create/roles$ rm -rvf myvhost/{defaults,vars,tests}
    student@pod-username-controller:~/roles-create/roles$ cd ..
    ```

    ```powershell
    student@pod-username-controller:~/role-create$ mkdir -p roles/myvhost/files/html-1
    student@pod-username-controller:~/role-create$ mkdir -p roles/myvhost/files/html-2
    student@pod-username-controller:~/role-create$ echo 'simple index vhost1 : pod-username' > \
    > roles/myvhost/files/html-1/index.html
    student@pod-username-controller:~/role-create$ echo 'simple index vhost2 : pod-username' > \
    > roles/myvhost/files/html-2/index.html
    ```

5. Create tasks to playbook.

    ```powershell
    student@pod-username-controller:~/role-create$ vi roles/myvhost/tasks/main.yml
    ```
    
    ```yml
    - name: Ensure apache2 is installed
    apt:
        name: apache2
        state: latest
    - name: Ensure apache2 is started and enabled
    service:
        name: apache2
        state: started
        enabled: true
    - name: vhost-1 file is installed
    template:
        src: vhost-1.conf.j2
        dest: /etc/apache2/sites-available/vhost-1.conf
        owner: root
        group: root
        mode: 0644
    - name: Enable vhost-1
    command: a2ensite vhost-1.conf
    notify:
        - restart apache2
    - name: vhost-2 file is installed
    template:
        src: vhost-2.conf.j2
        dest: /etc/apache2/sites-available/vhost-2.conf
        owner: root
        group: root
        mode: 0644
    - name: Enable vhost-2
    command: a2ensite vhost-2.conf
    notify:
        - restart apache2
    - name: HTML content is installed
    copy:
        src: html-1/
        dest: "/var/www/vhosts/{{ ansible_user }}-1"
    - name: HTML content is installed
    copy:
        src: html-2/
        dest: "/var/www/vhosts/{{ ansible_user }}-2"
    ```

6. Create Handlers.
    ```powershell
    student@pod-username-controller:~/role-create$ vi roles/myvhost/handlers/main.yml
    ```

    ```yml
    - name: restart apache2
    service:
        name: apache2
        state: restarted
    ```

7. Create vhost-1 template.
    ```powershell
    student@pod-username-controller:~/role-create$ vi roles/myvhost/templates/vhost-1.conf.j2
    ```
    ```py
    <VirtualHost *:80>
        ServerAdmin webmaster@vhost-1.{{ ansible_user }}
        ServerName vhost-1.{{ ansible_user }}
        ErrorLog /var/log/apache2/vhost.{{ ansible_user }}-1-error.log
        CustomLog /var/log/apache2/vhost.{{ ansible_user }}-1-common.log common
        DocumentRoot /var/www/vhosts/{{ ansible_user }}-1/

        <Directory /var/www/vhosts/{{ ansible_user }}-1/>
            Options +Indexes +FollowSymlinks +Includes
            Order allow,deny
            Allow from all
        </Directory>
    </VirtualHost>
    ```

8. Create vhost-2 template
    ```
    student@pod-username-controller:~/role-create$ vi roles/myvhost/templates/vhost-2.conf.j2
    ```
    ```
    <VirtualHost *:80>
        ServerAdmin webmaster@vhost-2.{{ ansible_user }}
        ServerName vhost-2.{{ ansible_user }}
        ErrorLog /var/log/apache2/vhost.{{ ansible_user }}-2-error.log
        CustomLog /var/log/apache2/vhost.{{ ansible_user }}-2-common.log common
        DocumentRoot /var/www/vhosts/{{ ansible_user }}-2/

        <Directory /var/www/vhosts/{{ ansible_user }}-2/>
            Options +Indexes +FollowSymlinks +Includes
            Order allow,deny
            Allow from all
        </Directory>
    </VirtualHost>
    ```

9. Run playbook.
    ```powershell
    student@pod-username-controller:~/role-create$ vi use-vhost-role.yml
    ```
    
    ```yml
    - name: Use myvhost role playbook
    hosts: webservers
    become: true
    pre_tasks:
        - name: pre_tasks message
        debug:
            msg: 'Ensure web server configuration.'

    roles:
        - myvhost

    post_tasks:
        - name: post_tasks message
        debug:
            msg: 'Web server is configured.'
    ```

10. Running playbook.

    ```powershell
    student@pod-username-controller:~/role-create$ ansible-playbook use-vhost-role.yml \
    > --syntax-check
    student@pod-username-controller:~/role-create$ ansible-playbook use-vhost-role.yml
    ```

11. Verify vhost.
    ```powershell
    $ student@pod-username-controller:~$ curl -H "Host: vhost-1.student" http://pod-username-managed1
    $ student@pod-username-controller:~$ curl -H "Host: vhost-2.student" http://pod-username-managed1
    $ student@pod-username-controller:~$ curl -H "Host: vhost-1.student" http://pod-username-managed2
    $ student@pod-username-controller:~$ curl -H "Host: vhost-2.student" http://pod-username-managed2
    ```
