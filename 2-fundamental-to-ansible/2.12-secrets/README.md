# What is Ansible Vault?
Ansible Vault is a feature that allows you to encrypt and decrypt files, variables, or strings. This ensures your secrets are protected even if your code is stored in version control like Git.

### 1. Creating a Vault File
To store secrets in a separate file:
```powershell
ansible-vault create secret.yml
```
You’ll be prompted to set a password. After that, an editor opens where you can add your secrets in YAML format:

```powershell
db_password: supersecret123
api_key: abcdef123456
```

### 2. Editing an Existing Vault
To update or add new secrets:
```powershell
ansible-vault edit secret.yml
```

You’ll need the vault password to open the file.

### 3. Using Vault Variables in a Playbook
You can include vault files like any other variable file:

```powershell
- hosts: all
  vars_files:
    - secret.yml
  tasks:
    - name: Show DB password
      debug:
        msg: "The DB password is {{ db_password }}"
```

### 4. Running Playbooks with Vault
When running playbooks that use vault files, you must provide the vault password:

```powershell
ansible-playbook playbook.yml --ask-vault-pass
```

Or you can use a password file:
```powershell
ansible-playbook playbook.yml --vault-password-file /path/to/password_file
```

### 5. Encrypting Individual Variables
Sometimes you want to encrypt a single variable inline:
```powershell
ansible-vault encrypt_string 'supersecret123' --name 'db_password'
```

This outputs an encrypted block that you can paste directly into your playbook or variable file:

```powershell
db_password: !vault |
          $ANSIBLE_VAULT;1.1;AES256
          61346362613364333462346262346163...
```

### Best Practices
Keep your vault password secure and separate from code.
Use separate vault files for different environments (dev, staging, production).
Avoid committing unencrypted secrets to version control.
For automation, use a vault password file with restricted access.

### Source
[Managing Secrets in Ansible with Vault, Athreya aka Maneshwar, DEV Community, 2025](https://dev.to/lovestaco/managing-secrets-in-ansible-with-vault-3481)