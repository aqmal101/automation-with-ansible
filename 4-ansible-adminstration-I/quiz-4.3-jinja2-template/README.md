# Quiz 4.3 - Jinja 2 Template

1. Create a new folder in the user home directory. Name it quiz-3.
![create directory](../../images/4/quiz-4.3/create_dir.png)

2. In the `quiz-3` folder, create a playbook with the tasks below and execute to the `pod-username-managed1` and `pod-username-managed2` nodes as a group called webservers
![create inventory](../../images/4/quiz-4.3/inventory.png)
![create configuration](../../images/4/quiz-4.3/ansible.cfg.png)

3. Name the file of playbook with `quiz-3_j2template.yml`

4. Add mariadb 10.11 and nginx repository to the /etc/apt/sources.list.d/ using jinja2 template.
![files template](../../images/4/quiz-4.3/nginx_mariabd_template.png)


5. Name the nginx repository file with nginx.list, and name the file of jinja2 template with nginx.list.j2.
    ```yml
    - name: Add Nginx repository
      template:
        src: files/nginx.list.j2
        dest: /etc/apt/sources.list.d/nginx.list
        owner: root
        group: root
        mode: '0644'
    ```

6. Name the mariadb repository file with mariadb.list, and name the file of jinja2 template with mariadb.list.j2.
    ```yml
     - name: Add MariaDB repository
      template:
        src: files/mariadb.list.j2
        dest: /etc/apt/sources.list.d/mariadb.list
        owner: root
        group: root
        mode: '0644'
    ```

7. Create task that update the repository.
    ```yml
    - name: Update APT repository
        apt:
            update_cache: true
    ```

8. Create task that install nginx=1.24.0~jammy, mariadb-server-10.11 and mariadb-client-10.11.
    ```yml
    - name: Required packages are installed and up to date
      apt:
        update_cache: yes
        force_apt_get: yes
        state: latest
        name:
          - nginx
          - mariadb-server
          - mariadb-client
    ```

9. Create task that make sure to start dan enable service nginx and mariadb-server (ensure the value of state in the service section is started), and make sure to write this on below format:

    ```yml
    - name: example name of service
        service: name=<service> state=<state of service> anotherkey=<another value>
    ```

    ```yml
    - name: The Nginx service is started and enabled
      service: name=nginx state=started enabled=true

    - name: The MariaDB service is started and enabled
      service: name=mariadb state=started enabled=true
    ```

## Verification
Make sure the `ansible.cfg`, `inventory`, `nginx.list.j2`, `mariadb.list.j2`, and `quiz-3_j2template.yml` exist in the `quiz-001-3` directory.

Make sure the `nginx=1.24.0~jammy`, `mariadb-server-10.11`, and `mariadb-client-10.11` packages are installed.

Make sure the `/etc/apt/sources.list.d/nginx.list` and `/etc/apt/sources.list.d/mariadb.list` file is exist in the managed `pod-username-managed1` and `pod-username-managed2`.

Make sure the `nginx` and `mariadb-server` service are running and enabled.

## Summary
in this sub modul we challenged to work with `jinja2 template`, first of all we have to create folder `quiz-3` as work directory, in this folder we must have `ansible.cfg`, `inventory`, and `quiz-3_playbook.yml` init.

Playbook must contain task to make sure `nginx` (`nginx=1.24.0~jammy`), `mariadb-server` (`mariadb-server=1:10.11.11+maria~ubu2204`), `mariadb-client` (mariadb-client=1:10.11.11+maria~ubu2204). Its begin with install GPG for keyring instalation, create directory for keyring, download signing key, convert signing key to GPG keyring. Make sure the `/etc/apt/sources.list.d/nginx.list` and `/etc/apt/sources.list.d/mariadb.list` for file destination.

Change nginx listening port, test configruration, update APT, install, and make sure nginx and mariadb is started and enabled.
