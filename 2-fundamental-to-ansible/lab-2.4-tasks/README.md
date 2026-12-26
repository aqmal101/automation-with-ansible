# Tasks
The units of action in Ansible. You can execute a single task once with an ad-hoc command.

- Example tasks with ad-hoc command

```powershell
ansible atlanta -m ansible.builtin.copy -a "src=/etc/hosts dest=/tmp/hosts"
```

- Example tasks in playbook

```powershell
  tasks:
  - name: ensure apache is at the latest version
    apt:
      name: apache2
      state: latest
  - name: write the apache config file
    template:
      src: /srv/httpd.j2
      dest: /etc/httpd.conf
```