# Day 71 — Ansible Roles, Jinja2 Templates, Galaxy & Vault

> Practical learning notes on building reusable Ansible automation, rendering dynamic configuration, using community roles, and protecting secrets.
>
> **Learning path:** 90DaysOfDevOps · **Day:** 71

## Learning objectives

By completing this lab, you should be able to:

- Organize automation into reusable Ansible roles.
- Render dynamic configuration with Jinja2 templates and Ansible facts.
- Install and manage community roles with Ansible Galaxy.
- Encrypt sensitive variables with Ansible Vault.
- Load variables from `group_vars` and troubleshoot variable scope.
- Validate and execute playbooks across multiple hosts.

## 1. Why Ansible roles matter

As automation grows, keeping every task, handler, variable, and template in one playbook becomes difficult to maintain. An **Ansible role** groups related automation into a predictable directory structure.

Roles improve:

- **Reusability:** use the same automation across environments.
- **Maintainability:** separate tasks, handlers, templates, and variables.
- **Consistency:** apply the same configuration across many servers.
- **Collaboration:** make automation easier to review and share.

A playbook describes what should happen and on which hosts. A role packages a reusable part of how that configuration is implemented.

## 2. Jinja2 templates

Ansible uses Jinja2 to generate configuration files dynamically.

| Syntax | Purpose | Example |
|---|---|---|
| `{{ variable }}` | Render a variable | `{{ app_name }}` |
| `{% if condition %}` | Conditional block | `{% if enable_tls %}` |
| `{% for item in list %}` | Loop over values | `{% for server in backends %}` |
| `{{ value \| default('value') }}` | Fallback value | `{{ http_port \| default(80) }}` |

Ansible facts can also be rendered, such as `ansible_hostname` and `ansible_default_ipv4.address`.

### Example: Nginx virtual host template

Create `templates/nginx-vhost.conf.j2`:

```jinja2
# Managed by Ansible - do not edit manually
server {
    listen {{ http_port | default(80) }};
    server_name {{ ansible_hostname }};

    root /var/www/{{ app_name }};
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }

    access_log /var/log/nginx/{{ app_name }}_access.log;
    error_log /var/log/nginx/{{ app_name }}_error.log;
}
```

Create `template-demo.yml`:

```yaml
---
- name: Deploy Nginx using a Jinja2 template
  hosts: web
  become: true

  vars:
    app_name: terraweek-app
    http_port: 80

  tasks:
    - name: Install Nginx
      ansible.builtin.package:
        name: nginx
        state: present

    - name: Create web root
      ansible.builtin.file:
        path: "/var/www/{{ app_name }}"
        state: directory
        owner: root
        group: root
        mode: "0755"

    - name: Deploy virtual host configuration
      ansible.builtin.template:
        src: templates/nginx-vhost.conf.j2
        dest: "/etc/nginx/conf.d/{{ app_name }}.conf"
        owner: root
        group: root
        mode: "0644"
      notify: Restart Nginx

    - name: Deploy index page
      ansible.builtin.copy:
        content: "<h1>{{ app_name }}</h1><p>Host: {{ ansible_hostname }} | IP: {{ ansible_default_ipv4.address }}</p>"
        dest: "/var/www/{{ app_name }}/index.html"
        owner: root
        group: root
        mode: "0644"

  handlers:
    - name: Restart Nginx
      ansible.builtin.service:
        name: nginx
        state: restarted
```

Run:

```bash
ansible-playbook template-demo.yml --syntax-check
ansible-playbook template-demo.yml --diff
```

Verify on the web server:

```bash
sudo cat /etc/nginx/conf.d/terraweek-app.conf
sudo nginx -t
curl http://<web-server-address>
```

The `ansible.builtin.package` module is used instead of hard-coding `yum`, allowing Ansible to select the package manager supported by the target. The package must still exist in the host's configured repositories.

## 3. Ansible role structure

Generate a role skeleton:

```bash
ansible-galaxy init roles/webserver
```

Typical structure:

```text
roles/
└── webserver/
    ├── defaults/
    │   └── main.yml       # Low-precedence defaults; easy to override
    ├── files/
    │   └── index.html     # Static files
    ├── handlers/
    │   └── main.yml       # Service restarts and other handlers
    ├── meta/
    │   └── main.yml       # Metadata and dependencies
    ├── tasks/
    │   └── main.yml       # Main task list
    ├── templates/
    │   └── index.html.j2  # Jinja2 templates
    ├── vars/
    │   └── main.yml       # Higher-precedence role variables
    └── README.md
```

Only create the directories the role needs.

### `defaults/main.yml` vs `vars/main.yml`

| File | Precedence | Recommended use |
|---|---|---|
| `defaults/main.yml` | Low | Configurable defaults that inventory or the calling playbook can override |
| `vars/main.yml` | High | Role values that should generally not be overridden |

Put configurable values such as the default HTTP port and application name in `defaults/main.yml`.

## 4. Build a reusable webserver role

### Role defaults

Create `roles/webserver/defaults/main.yml`:

```yaml
---
http_port: 80
app_name: myapp
max_connections: 512
app_env: development
```

### Role tasks

Create `roles/webserver/tasks/main.yml`:

```yaml
---
- name: Install Nginx
  ansible.builtin.package:
    name: nginx
    state: present

- name: Create web root
  ansible.builtin.file:
    path: "/var/www/{{ app_name }}"
    state: directory
    owner: root
    group: root
    mode: "0755"

- name: Deploy virtual host configuration
  ansible.builtin.template:
    src: vhost.conf.j2
    dest: "/etc/nginx/conf.d/{{ app_name }}.conf"
    owner: root
    group: root
    mode: "0644"
  notify: Restart Nginx

- name: Deploy index page
  ansible.builtin.template:
    src: index.html.j2
    dest: "/var/www/{{ app_name }}/index.html"
    owner: root
    group: root
    mode: "0644"

- name: Ensure Nginx is started and enabled
  ansible.builtin.service:
    name: nginx
    state: started
    enabled: true
```

### Handler

Create `roles/webserver/handlers/main.yml`:

```yaml
---
- name: Restart Nginx
  ansible.builtin.service:
    name: nginx
    state: restarted
```

A handler runs when notified by a task, typically when a configuration file changes. This avoids unnecessary restarts on every playbook run.

### Templates

Create `roles/webserver/templates/index.html.j2`:

```html
<h1>{{ app_name }}</h1>
<p>Server: {{ ansible_hostname }}</p>
<p>IP: {{ ansible_default_ipv4.address }}</p>
<p>Environment: {{ app_env | default('development') }}</p>
<p>Managed by Ansible</p>
```

Create `roles/webserver/templates/vhost.conf.j2`:

```jinja2
server {
    listen {{ http_port }};
    server_name {{ ansible_hostname }};

    root /var/www/{{ app_name }};
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }

    access_log /var/log/nginx/{{ app_name }}_access.log;
    error_log /var/log/nginx/{{ app_name }}_error.log;
}
```

For a custom `nginx.conf.j2`, start from the configuration supplied by your target distribution and preserve required modules and include directives. Do not replace a working production configuration with an incomplete example.

### Call the role from a playbook

Example `web-servers.yml`:

```yaml
---
- name: Configure web servers
  hosts: web
  become: true

  roles:
    - role: webserver
      vars:
        app_name: terraweek
        http_port: 80
        app_env: learning
```

Run:

```bash
ansible-playbook web-servers.yml --syntax-check
ansible-playbook web-servers.yml
```

Verify with `curl http://<web-server-address>`.

## 5. Ansible Galaxy

[Ansible Galaxy](https://galaxy.ansible.com/) is a community platform for sharing Ansible roles and collections. Review a community role's documentation, supported platforms, variables, and source before using it in production.

Search and install:

```bash
ansible-galaxy search nginx
ansible-galaxy install geerlingguy.docker
ansible-galaxy list
```

Example playbook:

```yaml
---
- name: Install Docker using a Galaxy role
  hosts: app
  become: true

  roles:
    - geerlingguy.docker
```

### Pin dependencies with `requirements.yml`

```yaml
---
roles:
  - name: geerlingguy.docker
    version: "7.4.1"
  - name: geerlingguy.ntp
```

Install dependencies:

```bash
ansible-galaxy install -r requirements.yml
```

Why use a requirements file?

- It documents external dependencies in source control.
- It makes setup repeatable for developers and CI/CD.
- It allows versions to be pinned.
- It centralizes dependency review and updates.

## 6. Ansible Vault

Ansible Vault encrypts sensitive data such as passwords, API tokens, and private configuration values. Ansible decrypts these values at runtime after the correct Vault password is supplied.

**Important:** Vault protects data at rest. It does not make it safe to print secrets in logs or leave them in plaintext after a template renders.

### Create the variable file

For this example, assume the playbook is in `playbooks/`:

```text
ansible-practice/
├── inventory.ini
├── ansible.cfg
└── playbooks/
    ├── db-setup.yml
    └── group_vars/
        └── db/
            └── secrets.yml
```

Create the directory and file:

```bash
mkdir -p playbooks/group_vars/db
vi playbooks/group_vars/db/secrets.yml
```

Use placeholders in learning material:

```yaml
---
vault_db_password: "REPLACE_WITH_A_STRONG_DATABASE_PASSWORD"
vault_db_root_password: "REPLACE_WITH_A_STRONG_ROOT_PASSWORD"
vault_api_key: "REPLACE_WITH_AN_API_KEY"
```

### Encrypt the existing file

```bash
ansible-vault encrypt playbooks/group_vars/db/secrets.yml
```

Ansible prompts for a Vault password and confirmation. The file must exist before running `ansible-vault encrypt`.

Alternatively, create an encrypted file directly:

```bash
ansible-vault create playbooks/group_vars/db/vault.yml
```

### Verify encryption

```bash
head -n 1 playbooks/group_vars/db/secrets.yml
```

The first line should look similar to:

```text
$ANSIBLE_VAULT;1.1;AES256
```

### Edit, view, decrypt, and rekey

```bash
ansible-vault edit playbooks/group_vars/db/secrets.yml
ansible-vault view playbooks/group_vars/db/secrets.yml
ansible-vault decrypt playbooks/group_vars/db/secrets.yml
ansible-vault rekey playbooks/group_vars/db/secrets.yml
```

Decryption writes plaintext to disk. Prefer `ansible-vault edit` when possible, and ensure files are encrypted before committing.

### Use the Vault variable in a playbook

The inventory needs a group named `db` containing `db-server`:

```ini
[db]
db-server ansible_host=<DATABASE_SERVER_IP>
```

Create `playbooks/db-setup.yml`:

```yaml
---
- name: Configure database
  hosts: db
  become: true

  tasks:
    - name: Confirm that the database password is defined
      ansible.builtin.assert:
        that:
          - vault_db_password is defined
          - vault_db_password | length > 0
        fail_msg: "The database password is missing or empty."
        quiet: true
      no_log: true
```

Run from the project root:

```bash
ansible-playbook -i inventory.ini playbooks/db-setup.yml --ask-vault-pass
```

The assertion confirms that the variable exists without printing its value. In production, pass the secret directly to the database configuration task or an approved secret-management integration. Use `no_log: true` on tasks that could expose secret values.

### Vault password file for automation

For local practice only:

```bash
printf '%s' 'YOUR_VAULT_PASSWORD' > .vault_pass
chmod 600 .vault_pass
```

Add this to `.gitignore`:

```gitignore
.vault_pass
```

Run:

```bash
ansible-playbook -i inventory.ini playbooks/db-setup.yml --vault-password-file .vault_pass
```

A password file enables non-interactive execution, but storing its contents in plaintext on a production runner is not a complete secrets-management strategy. In CI/CD, use protected pipeline secrets or a dedicated secrets manager.

### Common Vault commands

| Command | Purpose |
|---|---|
| `ansible-vault create file.yml` | Create a new encrypted file |
| `ansible-vault encrypt file.yml` | Encrypt an existing file |
| `ansible-vault decrypt file.yml` | Decrypt a file |
| `ansible-vault view file.yml` | View decrypted contents |
| `ansible-vault edit file.yml` | Edit an encrypted file |
| `ansible-vault rekey file.yml` | Change the Vault password |
| `ansible-vault encrypt_string` | Encrypt a single value |

## 7. Combine roles, templates, and Vault

Example inventory:

```ini
[web]
web-server ansible_host=<WEB_SERVER_IP>

[app]
app-server ansible_host=<APP_SERVER_IP>

[db]
db-server ansible_host=<DB_SERVER_IP>
```

Example `playbooks/site.yml`:

```yaml
---
- name: Configure web servers
  hosts: web
  become: true
  roles:
    - role: webserver
      vars:
        app_name: terraweek
        http_port: 80

- name: Configure application servers
  hosts: app
  become: true
  roles:
    - geerlingguy.docker

- name: Configure database servers
  hosts: db
  become: true
  tasks:
    - name: Create database configuration
      ansible.builtin.template:
        src: templates/db-config.env.j2
        dest: /etc/db-config.env
        owner: root
        group: root
        mode: "0600"
      no_log: true
```

Create `playbooks/templates/db-config.env.j2`:

```jinja2
# Database configuration - managed by Ansible
DB_HOST={{ ansible_default_ipv4.address }}
DB_PORT={{ db_port | default(3306) }}
DB_PASSWORD={{ vault_db_password }}
DB_ROOT_PASSWORD={{ vault_db_root_password }}
```

Run:

```bash
ansible-playbook -i inventory.ini playbooks/site.yml --ask-vault-pass
```

**Security note:** The rendered file contains plaintext credentials even though the source variables are encrypted. Restrictive permissions (`0600`) and `no_log: true` reduce exposure, but production systems should prefer a secrets manager or a method that avoids writing long-lived plaintext secrets to disk. Protect backups and logs too.

## 8. Troubleshooting notes from the lab

### Issue 1: `common_packages is undefined`

Example:

```text
Error while resolving value for 'name': 'common_packages' is undefined
```

**Cause:** The playbook referenced `{{ common_packages }}`, but the variable was not defined in a location Ansible loaded.

If `site.yml` is in `playbooks/`, one suitable layout is:

```text
ansible-practice/
└── playbooks/
    ├── site.yml
    └── group_vars/
        └── all.yml
```

Create `playbooks/group_vars/all.yml`:

```yaml
---
common_packages:
  - curl
  - wget
  - vim
  - git
  - unzip
  - tree
```

Use it in the playbook:

```yaml
- name: Install common packages
  ansible.builtin.package:
    name: "{{ common_packages }}"
    state: present
```

Check variables and syntax:

```bash
ansible-inventory -i inventory.ini --list
ansible-playbook -i inventory.ini playbooks/site.yml --syntax-check
```

Ansible can load `group_vars` relative to the inventory source or the playbook directory. Keep the layout consistent with how you invoke Ansible and verify the variable is loaded.

### Issue 2: Vault cannot find `group_vars/db/secrets.yml`

Example:

```text
Unable to read source file .../group_vars/db/secrets.yml:
No such file or directory
```

**Cause:** `ansible-vault encrypt` encrypts an existing file. It does not create missing directories or files.

**Fix:**

```bash
mkdir -p playbooks/group_vars/db
vi playbooks/group_vars/db/secrets.yml
ansible-vault encrypt playbooks/group_vars/db/secrets.yml
```

Alternatively, use `ansible-vault create` to create an encrypted file directly.

### Issue 3: `vault_db_password is undefined`

**Cause:** The variable was not loaded. Possible reasons include a missing file, a variable-name mismatch, an incorrect `group_vars` location, or a play targeting a group that does not match the directory name.

Checklist:

1. Confirm the encrypted file exists.
2. Confirm the YAML key is exactly `vault_db_password`.
3. Confirm the play targets the `db` inventory group.
4. Confirm `db-server` belongs to `[db]`.
5. Confirm `group_vars/db/` is in a location Ansible loads for this play.
6. Run with `--ask-vault-pass` or the configured Vault password source.

Example:

```text
playbooks/
├── db-setup.yml
└── group_vars/
    └── db/
        └── secrets.yml
```

### Issue 4: Package installation fails

If a package such as `tree` cannot be found, verify the target operating system and configured repositories. On Debian/Ubuntu systems, package metadata may need refreshing; on RHEL-family systems, check DNF/YUM repositories. Use the package module for cross-platform tasks and OS-appropriate repository refresh tasks when needed.

## 9. Useful commands

```bash
# Ansible version
ansible --version

# Inventory structure and variables
ansible-inventory -i inventory.ini --graph
ansible-inventory -i inventory.ini --list

# Connectivity test
ansible all -i inventory.ini -m ping

# Playbook syntax validation
ansible-playbook -i inventory.ini playbooks/site.yml --syntax-check

# Preview changes
ansible-playbook -i inventory.ini playbooks/site.yml --check --diff

# Run playbook
ansible-playbook -i inventory.ini playbooks/site.yml

# Generate a role skeleton
ansible-galaxy init roles/webserver

# Install Galaxy dependencies
ansible-galaxy install -r requirements.yml

# Encrypt Vault variables
ansible-vault encrypt playbooks/group_vars/db/secrets.yml

# Run a playbook using Vault
ansible-playbook -i inventory.ini playbooks/db-setup.yml --ask-vault-pass
```

## 10. Roles vs playbooks vs ad-hoc commands

| Tool | Best for | Example |
|---|---|---|
| Ad-hoc command | Quick one-off operation | `ansible web -m ping` |
| Playbook | Repeatable sequence of tasks and host orchestration | `ansible-playbook site.yml` |
| Role | Reusable, organized unit of automation called by playbooks | `roles/webserver/` |

## 11. Interview questions

**1. What is an Ansible role?**  
A reusable directory structure that groups tasks, handlers, variables, templates, files, and metadata for a specific automation function.

**2. What is the difference between `defaults` and `vars`?**  
Role defaults have low variable precedence and are intended to be overridden. Role vars have higher precedence and are harder to override.

**3. What is a Jinja2 template?**  
A text file containing variables and template expressions that Ansible renders into a configuration file using supplied variables and facts.

**4. What is an Ansible handler?**  
A task triggered by a notification, commonly used to restart or reload a service only when a related task changes something.

**5. What is Ansible Galaxy?**  
A platform and workflow for finding, installing, and managing reusable Ansible roles and collections.

**6. Why use `requirements.yml`?**  
It records dependencies and versions so roles can be installed consistently across developer machines and CI/CD jobs.

**7. What is Ansible Vault?**  
A feature that encrypts sensitive data so it is not stored in plaintext in source control.

**8. Does Vault keep a secret encrypted after a template renders it?**  
No. The rendered destination can contain plaintext. Protect the destination with restrictive permissions, avoid logging secrets, and consider a secrets manager.

**9. What does `no_log: true` do?**  
It suppresses task output that could reveal sensitive data. It should be used carefully because it also reduces diagnostic detail.

**10. How do you troubleshoot an undefined variable?**  
Check spelling, variable scope, inventory group membership, `group_vars` and `host_vars` locations, role defaults, and whether the correct Vault file and password are loaded.

## 12. Lab verification checklist

- [ ] Created a Jinja2 template and rendered it on a target host.
- [ ] Confirmed rendered variables and Ansible facts.
- [ ] Generated a role using `ansible-galaxy init`.
- [ ] Added role defaults, tasks, templates, and handlers.
- [ ] Called the custom role from a playbook.
- [ ] Verified Nginx configuration with `nginx -t`.
- [ ] Installed a community role from Ansible Galaxy.
- [ ] Pinned dependencies in `requirements.yml`.
- [ ] Created a Vault-encrypted variables file.
- [ ] Confirmed the encrypted file begins with the Vault header.
- [ ] Ran a playbook using `--ask-vault-pass`.
- [ ] Confirmed no secret values were printed in task output.
- [ ] Excluded Vault password files and plaintext secrets from Git.
- [ ] Captured sanitized screenshots of successful execution.

## 13. Git hygiene and publishing

Review changes before committing:

```bash
git status
git diff --check
```

A safe `.gitignore` should include local Vault password files and retry artifacts:

```gitignore
.vault_pass
*.retry
```

**Commit:** playbooks, role source, safe templates, `requirements.yml`, encrypted variables (if permitted by your project policy), documentation, and sanitized screenshots.

**Never commit:** `.vault_pass`, Vault passwords, plaintext credentials, private keys, production tokens, or screenshots/logs that expose secrets.

Example commit workflow:

```bash
git add 2026/day-71/day-71-roles-templates-vault.md
git commit -m "docs: add Day 71 Ansible roles templates and vault notes"
git push
```

### Learning in public

> Built a reusable Ansible webserver role and explored how roles, Jinja2 templates, handlers, and defaults make automation easier to maintain. I also used Ansible Galaxy to manage community roles and Ansible Vault to protect sensitive variables. Along the way, I debugged undefined variables and file-path issues — practical reminders that inventory structure and variable scope matter just as much as playbook tasks.

`#90DaysOfDevOps` `#DevOpsKaJosh` `#TrainWithShubham` `#Ansible` `#DevOps`

---

**Key takeaway:** Roles make automation reusable, templates make configuration dynamic, Galaxy helps manage shared automation, and Vault protects secrets at rest. Reliable Ansible projects depend on clear inventory structure, correct variable scope, repeatable dependencies, and careful secret handling.
