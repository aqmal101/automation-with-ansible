# Quiz 4.2 - Playbook

#### 1. Create new folder quiz-2 for working directory.
![create directory](../../images/4/quiz-4.2/create_dir.png)
#### 2. Create a new file ansible.cfg
define the location of inventory on that file. also, create inventory that stored the pod-username-managed2.
![create configuration](../../images/4/quiz-4.2/ansible.cfg.png)

#### 3. Create the playbook named quiz-2_variables.yml
and define the following variables in the vars section.

List of vars:
```
required_Pkg:
- apache2
- python3-urllib3
web_Service: apache2
content_File: "adinusa lab quiz variables - username"
dest_File: /var/www/html/index.html
```

#### 4. Create an task block that uses those vars. 
Create the first task that installed required packages.

#### 5. Create the tasks 
to make sure that the services are started and enabled.
Add a task that ensures specific content exists in `pod-username-managed2`. Use copy module to copy the `content_File` to `dest_File` variable.

#### 6. Define another play for the task to be performed on the localhost. 
This play will test access to the web server that should be running on the pod-username-managed2 host. This play does not require privilege escalation.
![create playbook](../../images/4/quiz-4.2/playbook.png)

#### 7. Add a task that tests the web service running on http://pod-username-managed2/index.html
from the control node using the uri module. Check for a return status code of 200. After that, save and run the playbook.
![check playbook](../../images/4/quiz-4.2/playbook_check_syntax.png)
![run playbook](../../images/4/quiz-4.2/playbook_run.png)


### Verification
- Make sure you have `ansible.cfg`, `inventory`, and `quiz-2_variables.yml` file in the `quiz-2` directory.
- Make sure `apache2`, and `python3-urllib3` packages are installed.
- Make sure the `apache2` service is running.
- Make sure the `/var/www/html/index.html` file is exist in the managed `pod-username-managed2`.
- Test webserver on `pod-username-managed2`. make sure the 'adinusa lab quiz variables - username' text its appears.

## Summary 
in this sub modul we challenged to work with playbook, first of all we have to create folder `quiz-2` as work directory, in this folder we must have  `ansible.cfg`, `inventory`, and `quiz-2_playbook.yml` init.

Playbook must contain task to make sure `apache2` and `python3-urllib3` is running properly, its begin with get latest version to the packages so the web is up to date and ended with start the `apache2` service. `package_required`, `web_service`, `content_file` and `destination_file` must written in variable.

Playbook also contain task to test web service from control node (`localhost`) and using `uri` module with status code is `200`.