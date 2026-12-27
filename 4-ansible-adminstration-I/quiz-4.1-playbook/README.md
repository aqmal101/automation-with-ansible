# Quiz 4.1 - Playbook


#### 1. Create a new folder named quiz-1 for working directory.
![create directory quiz-1](../../images/4/quiz-4.1/create_dir.png)

#### 2. Create a new file ansible.cfg
Define the location of inventory on that file. also, create inventory that stored the pod-username-managed2.
![create inventory](../../images/4/quiz-4.1/inventory.png)
![create configuration](../../images/4/quiz-4.1/ansible.cfg.png)

#### 3. Create a new playbook named quiz-1_playbook.yml
Add the necessary entries to start a first play named **Quiz Playbook**. define `pod-username-managed2` as target `host` and `student` as the `remote user`, also add require `privilege escalation`.
#### 4. Add the tasks
Add the tasks that installs the latest versions of apache2, mariadb-server, php, and php-mysql packages.
Add the tasks to ensure the apache2 and mariadb services are enabled and running.

![create playbook](../../images/4/quiz-4.1/playbook.png)

#### 5. Add the necessary entries
Add the necessary entries to define the final task for generating web content for testing. Use the copy module to copy the text "`Adinusa quiz Playbook - username`" on the content parameter to `/var/www/html/index.php` on `pod-username-managed2`.

![create index.php](../../images/4/quiz-4.1/create_index.php.png)


#### 6. Define another play for the task to be performed on the control node.
This play will test access to the apache2 web server that should be running on the `pod-username-managed2` host. This play does not require privilege escalation, and will run on the localhost.

![add task to test via localhost](../../images/4/quiz-4.1/playbook_add_localhost.png)

#### 7. Add a task that tests the web service running on http://pod-username-managed2/index.php
from the control node using the uri module. Check for a return status code of 200. After that, save and run the playbook.

![run playbook](../../images/4/quiz-4.1/playbook_run.png)

### Verification
- Make sure you have `ansible.cfg`, `inventory`, and `quiz-1_playbook.yml` file in the `quiz-1` directory.
- Make sure `apache2`, `mariadb-server`, `php`, and `php-mysql` packages are installed.
- Make sure the `apache2` and `mariadb` service is running.
- Make sure the `/var/www/html/index.php` file is exist in the managed `pod-username-managed2`.
- Test webserver on `pod-username-managed2`, make sure the 'Adinusa quiz Playbook - username' text its appears.

## Summary 
in this sub modul we challenged to work with playbook, first of all we have to create folder `quiz-1` as work directory, in this folder we must have  `ansible.cfg`, `inventory`, and `quiz-1_playbook.yml` init.

Playbook must contain task to make sure `apache2` and `mariadb` is running properly, its begin with get latest version to the packages so the web is up to date. We also add `php` and `php-mysql` to the task its is for write text in `index.php` and ended with start the `apache2` and `mariadb`

Playbook also contain task to test web service from control node (`localhost`) and using `uri` module with status code is `200`.

