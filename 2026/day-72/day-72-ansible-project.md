# Day 72 — Ansible Project: Automate Docker and Nginx Deployment

> **Challenge:** TrainWithShubham · #90DaysOfDevOps · #DevOpsKaJosh  
> **Project:** Deploy a static website on AWS EC2 using Ansible, Docker, and Nginx.

## 1. Project overview

The goal of this project was to automate the deployment of a web application on an Ubuntu EC2 instance. Ansible configures the server, installs Docker, deploys a static website into a Docker container, and configures host-level Nginx as a reverse proxy.

The deployment is repeatable from a single playbook:

```bash
ansible-playbook site.yml --ask-vault-pass
```

### What I implemented

- Ansible inventory and configuration for managed EC2 instances.
- Reusable roles for common server configuration, Docker, and Nginx.
- Docker installation and container management using `community.docker`.
- A static HTML website deployed from an Ansible Jinja2 template.
- Nginx reverse proxy from public port `80` to the Docker-published port `8080`.
- Ansible Vault for Docker Hub credentials.
- HTTP checks to verify the application and reverse proxy.

## 2. Architecture

```text
                         Internet
                            |
                            | HTTP :80
                            v
                 AWS EC2 — web-server
                 Public IPv4: <EC2_PUBLIC_IP>
                            |
                            v
                  Host Nginx — port 80
                    Reverse proxy
                            |
                            | http://127.0.0.1:8080
                            v
                  Docker container
                  Nginx — container :80
                            |
                            v
                    /usr/share/nginx/html
                         index.html
```

Ansible runs from the control node and connects to the managed EC2 instance over SSH.

```text
Ansible control node
       |
       | SSH
       v
AWS EC2 managed node
  ├── Common role
  ├── Docker role
  │    ├── Docker Engine
  │    ├── Website files
  │    └── Application container
  └── Nginx role
       └── Reverse-proxy configuration
```

**Important distinction:** There are two Nginx services in this setup:

1. Host Nginx listens on EC2 port `80`.
2. Nginx inside the Docker container listens on container port `80`. Docker publishes it on host port `8080`.

## 3. Project directory structure

The project evolved during implementation. The main files and folders used for the working deployment were:

```text
ansible-docker-project/
├── ansible.cfg
├── inventory.ini
├── site.yml
├── group_vars/
│   ├── all.yml
│   └── web/
│       └── vault.yml
└── roles/
    ├── common/
    │   └── tasks/
    │       └── main.yml
    ├── docker/
    │   ├── defaults/
    │   │   └── main.yml
    │   ├── tasks/
    │   │   └── main.yml
    │   └── templates/
    │       └── index.html.j2
    └── nginx/
        ├── defaults/
        │   └── main.yml
        ├── tasks/
        │   └── main.yml
        └── templates/
            ├── nginx.conf.j2
            └── reverse-proxy.conf.j2
```

The exact directory layout can differ depending on how the roles were generated and refined. Keep the paths in the playbook and role tasks consistent with the actual repository.

## 4. Configuration and inventory

### `ansible.cfg`

Example configuration:

```ini
[defaults]
inventory = inventory.ini
host_key_checking = False
roles_path = roles
interpreter_python = auto_silent
```

If a local Vault password file is used, it can be configured with:

```ini
vault_password_file = .vault_pass
```

Do not commit `.vault_pass`.

### `inventory.ini`

Use the actual private IP addresses and SSH key path for your EC2 environment. Example only:

```ini
[web]
web-server ansible_host=<WEB_SERVER_PRIVATE_OR_PUBLIC_IP> ansible_user=ubuntu ansible_ssh_private_key_file=~/.ssh/<KEY_FILE>

[app]
app-server ansible_host=<APP_SERVER_IP> ansible_user=ubuntu ansible_ssh_private_key_file=~/.ssh/<KEY_FILE>

[db]
db-server ansible_host=<DB_SERVER_IP> ansible_user=ubuntu ansible_ssh_private_key_file=~/.ssh/<KEY_FILE>

[all:vars]
ansible_python_interpreter=/usr/bin/python3
```

For this deployment, Docker and Nginx were configured on the `web-server` host. The other inventory hosts received the common role.

### `group_vars/all.yml`

Example application variables:

```yaml
---
timezone: Asia/Kolkata
project_name: nexus-web
app_env: development

docker_app_image: nginx
docker_app_tag: alpine
docker_app_name: myapp
docker_app_port: 8080
docker_container_port: 80
```

Keep any existing common package variables in this file as needed. On Ubuntu, use `apt` tasks rather than `yum` tasks.

## 5. Master playbook

### `site.yml`

The master playbook applies common configuration to all managed hosts, then configures Docker and Nginx on the web host.

```yaml
---
- name: Apply common configuration
  hosts: all
  become: true
  roles:
    - common
  tags:
    - common

- name: Install Docker and deploy application
  hosts: web
  become: true
  roles:
    - docker
  tags:
    - docker

- name: Configure Nginx reverse proxy
  hosts: web
  become: true
  roles:
    - nginx
  tags:
    - nginx
```

Make sure the inventory group is actually named `web`. If your inventory uses `web-server` as a host group instead, change `hosts:` to match it.

## 6. Common role

The common role performs baseline setup on all managed servers.

Typical tasks:

- Update the APT package cache.
- Install common utilities.
- Set the hostname.
- Set the timezone.
- Create a deployment user.

Example Ubuntu task file:

### `roles/common/tasks/main.yml`

```yaml
---
- name: Update APT package cache
  ansible.builtin.apt:
    update_cache: true
    cache_valid_time: 3600
  become: true

- name: Install common packages
  ansible.builtin.apt:
    name:
      - vim
      - curl
      - wget
      - git
      - htop
      - jq
      - unzip
    state: present
  become: true

- name: Set timezone
  community.general.timezone:
    name: "{{ timezone }}"
  become: true

- name: Create deploy user
  ansible.builtin.user:
    name: deploy
    groups: sudo
    append: true
    shell: /bin/bash
    state: present
  become: true
```

The `wheel` group is commonly used on some Linux distributions, but Ubuntu uses `sudo`. The `append: true` option preserves existing supplementary group memberships.

## 7. Docker role

The Docker role installs Docker Engine, starts the service, prepares the website files, and runs the application container.

### Required collection

Install the Docker collection on the Ansible control node:

```bash
ansible-galaxy collection install community.docker
```

Some tasks may also use `community.general`, for example the timezone module:

```bash
ansible-galaxy collection install community.general
```

### `roles/docker/defaults/main.yml`

```yaml
---
docker_app_image: nginx
docker_app_tag: alpine
docker_app_name: myapp
docker_app_port: 8080
docker_container_port: 80
```

### Website template

The static site was created as a Jinja2 template:

```text
roles/docker/templates/index.html.j2
```

Ansible copies the rendered template to the managed host at:

```text
/opt/myapp/index.html
```

A simplified deployment task:

```yaml
- name: Create website directory
  ansible.builtin.file:
    path: /opt/myapp
    state: directory
    owner: deploy
    group: docker
    mode: "0755"
  become: true

- name: Deploy static website
  ansible.builtin.template:
    src: index.html.j2
    dest: /opt/myapp/index.html
    owner: deploy
    group: docker
    mode: "0644"
  become: true
```

### Run the application container

The HTML file is mounted read-only into the Nginx container:

```yaml
- name: Run application container
  community.docker.docker_container:
    name: "{{ docker_app_name }}"
    image: "{{ docker_app_image }}:{{ docker_app_tag }}"
    state: started
    restart_policy: always
    ports:
      - "{{ docker_app_port }}:{{ docker_container_port }}"
    volumes:
      - /opt/myapp/index.html:/usr/share/nginx/html/index.html:ro
  become: true
```

**YAML indentation matters:** `volumes` must be nested under `community.docker.docker_container`, at the same indentation level as `name`, `image`, `ports`, and `state`. If it is aligned with the module name, Ansible reports `conflicting action statements`.

The Docker role also installs Docker's APT repository and packages on Ubuntu, enables and starts the Docker service, pulls the image, and checks that the application responds. The exact package and repository tasks depend on the Ubuntu release and Docker installation method.

## 8. Nginx reverse proxy role

Host-level Nginx accepts public HTTP requests on port `80` and forwards them to the Docker-published port `8080`.

### Example reverse-proxy template

`roles/nginx/templates/reverse-proxy.conf.j2`:

```nginx
upstream docker_app {
    server 127.0.0.1:{{ docker_app_port }};
}

server {
    listen 80;
    server_name _;

    location / {
        proxy_pass http://docker_app;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

The Nginx role should:

1. Install Nginx.
2. Remove or disable the default site if it conflicts with the application site.
3. Deploy the main Nginx configuration.
4. Deploy the reverse-proxy configuration.
5. Validate the configuration using `nginx -t`.
6. Start and enable the Nginx service.
7. Reload Nginx when configuration changes.

Example validation task:

```yaml
- name: Test Nginx configuration
  ansible.builtin.command: nginx -t
  changed_when: false
  become: true
```

A configuration test should pass before reloading Nginx. Avoid leaving multiple server blocks with conflicting `server_name` values on the same listen address.

**Template reminder:** Do not paste Markdown code-fence markers such as ```` ```nginx ```` into an actual `.conf.j2` file. The file should contain only Nginx configuration syntax.

## 9. Ansible Vault: protect credentials

Vault encrypts sensitive variables so that credentials are not stored as readable plaintext in the repository.

Create the file:

```bash
mkdir -p group_vars/web
ansible-vault create group_vars/web/vault.yml
```

Inside the editor, add your own Docker Hub credentials:

```yaml
vault_docker_username: YOUR_DOCKERHUB_USERNAME
vault_docker_password: YOUR_DOCKERHUB_ACCESS_TOKEN
```

Encrypt an existing plaintext file if needed:

```bash
ansible-vault encrypt group_vars/web/vault.yml
```

Run the playbook and enter the Vault password when prompted:

```bash
ansible-playbook site.yml --ask-vault-pass
```

Useful Vault commands:

```bash
ansible-vault view group_vars/web/vault.yml
ansible-vault edit group_vars/web/vault.yml
ansible-vault rekey group_vars/web/vault.yml
```

### Git safety

Add sensitive local files to `.gitignore`:

```gitignore
.vault_pass
*.pem
.env
```

Never commit the Vault password file or private SSH keys. The encrypted `vault.yml` can be committed if your repository policy permits it, but keep the Vault password separate and secure. Use a Docker Hub access token rather than your account password where possible.

## 10. Deployment workflow

From the project directory:

### Check inventory connectivity

```bash
ansible all -i inventory.ini -m ping
```

### Validate playbook syntax

```bash
ansible-playbook site.yml --syntax-check --ask-vault-pass
```

### Optional check mode

```bash
ansible-playbook site.yml --check --diff --ask-vault-pass
```

Check mode is a simulation, not a full integration test. Tasks that depend on a repository being created, a package being installed, a container being started, or a service being available may not behave exactly as they do during a real deployment.

### Deploy

```bash
ansible-playbook site.yml --ask-vault-pass
```

### Run selected tags

```bash
ansible-playbook site.yml --tags common --ask-vault-pass
ansible-playbook site.yml --tags docker --ask-vault-pass
ansible-playbook site.yml --tags nginx --ask-vault-pass
ansible-playbook site.yml --skip-tags common --ask-vault-pass
```

Tags are useful for targeted runs, but ensure dependent configuration is already in place before running only one role.

## 11. Verification and test results

I verified the application from the Ansible control node using Ansible's `uri` module. The module executes the request on the managed `web-server`, so `localhost` refers to the web server itself.

### Test the Docker-published port

```bash
ansible web-server -i inventory.ini -m uri \
  -a "url=http://localhost:8080 status_code=200"
```

**Observed result:** `SUCCESS`, HTTP `200`, `content_type: text/html`, and `server: nginx/1.31.11`.

### Test host Nginx on port 80

```bash
ansible web-server -i inventory.ini -m uri \
  -a "url=http://localhost status_code=200"
```

**Observed result:** `SUCCESS`, HTTP `200`, `content_type: text/html`, and `server: nginx/1.28.3`.

### Check the container

```bash
ansible web-server -i inventory.ini -b -m command -a "docker ps"
```

The running container was named `myapp`, using the Nginx image, with port mapping:

```text
0.0.0.0:8080->80/tcp
```

### Check Nginx service

```bash
ansible web-server -i inventory.ini -b -m shell \
  -a "systemctl status nginx --no-pager"
```

### Check listening ports

```bash
ansible web-server -i inventory.ini -b -m shell \
  -a "ss -lntp | grep -E ':80|:8080'"
```

Expected listeners:

- `0.0.0.0:80` — host Nginx.
- `0.0.0.0:8080` — Docker proxy.

### Public browser test

After confirming AWS networking and inbound HTTP access, open:

```text
http://<EC2_PUBLIC_IP>
```

**Observed result:** The NEXUS static website loaded successfully in the browser through the EC2 public IP.

## 12. AWS networking checklist

For public HTTP access, application health on `localhost` is not enough. Verify the AWS network path as well:

- The EC2 instance has a public IPv4 address.
- Its subnet route table has `0.0.0.0/0` pointing to an Internet Gateway.
- The attached Security Group allows inbound TCP port `80` from the intended client range.
- Network ACLs allow inbound HTTP and return traffic on ephemeral ports.
- The instance firewall (for example UFW) is not blocking port `80`.

The Security Group used during this project showed inbound TCP `80` from `0.0.0.0/0` and `::/0`. SSH was also open to `0.0.0.0/0` during the lab; restrict SSH to a trusted source IP for a safer setup.

## 13. Troubleshooting notes and lessons learned

### 1. Ubuntu uses `sudo`, not `wheel`

**Problem:** User creation failed because the `wheel` group did not exist.

**Fix:** Use `groups: sudo` on Ubuntu and `append: true` when adding supplementary groups.

### 2. Docker packages were unavailable during check mode

**Problem:** A simulated run did not actually create the Docker repository or install packages, so dependent steps could fail in check mode.

**Lesson:** Check mode is useful, but validate repository and package installation with a real controlled deployment.

### 3. APT package manager lock

**Problem:** An unattended package update held the APT lock.

**Lesson:** Wait for the package manager operation to finish. Do not delete lock files or kill package processes without understanding what they are doing.

### 4. Nginx configuration errors

**Problem:** Nginx rejected a configuration containing Markdown fence text such as ` ```nginx `.

**Fix:** Keep only valid Nginx directives in `.conf` and `.conf.j2` files, then run:

```bash
sudo nginx -t
```

### 5. Conflicting Nginx server names

**Problem:** Nginx logged a warning about a duplicate `server_name`.

**Lesson:** Inspect enabled site files and included configuration files. Remove or correct duplicate server blocks rather than ignoring configuration warnings.

### 6. `localhost` depends on where the command runs

**Problem:** A curl command run on the Ansible control node against `localhost:8080` tested the control node, not the managed web server.

**Fix:** Use Ansible's `uri` module against the managed host, or SSH to that host before testing localhost.

### 7. Docker container worked, but public access needed separate checks

**Lesson:** A successful HTTP response on `localhost:8080` proves the container endpoint works internally. A successful response on `localhost:80` proves the host reverse proxy works internally. Public access additionally depends on the EC2 public IP, routing, Security Groups, and network ACLs.

### 8. YAML indentation

**Problem:** Ansible returned:

```text
conflicting action statements: community.docker.docker_container, volumes
```

**Fix:** Place `volumes:` inside the `community.docker.docker_container:` module arguments.

## 14. Idempotency

Ansible is designed to converge a system to the declared state. After a successful deployment, run the playbook again:

```bash
ansible-playbook site.yml --ask-vault-pass
```

Review the recap. Tasks that do not need changes should report `ok`, with no unnecessary changes. Some tasks may still report changes if their implementation is not idempotent or if the underlying state has drifted.

**Add your own second-run screenshot below** to document the actual result.

## 15. Screenshots for the GitHub submission

Add screenshots to a folder such as `screenshots/` and embed them here. Do not include private keys, Vault passwords, access tokens, or other secrets in screenshots.

| Screenshot | Suggested filename | What it should prove |
|---|---|---|
| Full playbook run | `screenshots/ansible-deploy.png` | Ansible completed the deployment |
| Second playbook run | `screenshots/ansible-idempotency.png` | Repeat run has no unnecessary changes |
| Docker container | `screenshots/docker-ps.png` | `myapp` is running and port 8080 is published |
| HTTP check | `screenshots/http-health-check.png` | Port 80 returns HTTP 200 |
| Browser result | `screenshots/nexus-live.png` | NEXUS site is accessible using the EC2 public IP |

Example Markdown image:

```markdown
![NEXUS website running on EC2](screenshots/nexus-live.png)
```

## 16. What I would improve for production

This is a learning deployment, not a fully production-hardened architecture. Further improvements:

1. **HTTPS:** Use a domain and configure TLS certificates with Let's Encrypt or an AWS-managed certificate architecture.
2. **CI/CD:** Build a pipeline with GitHub Actions to test, build, and deploy changes automatically.
3. **Secrets management:** Use a managed secret store such as AWS Secrets Manager or Systems Manager Parameter Store for production secrets.
4. **Security:** Restrict SSH access, use least-privilege IAM, patch the OS, and review firewall rules.
5. **Monitoring:** Add metrics, uptime checks, logs, and alerting.
6. **Container operations:** Pin image versions, add health checks, resource limits, and a controlled update strategy.
7. **Backups and recovery:** Document how to restore configuration and application data.
8. **Infrastructure as Code:** Manage EC2, Security Groups, networking, and related AWS resources with Terraform.
9. **Deployment strategy:** Use a load balancer and multiple application instances for higher availability where required.

## 17. Key Ansible concepts used

| Learning day | Concepts |
|---|---|
| Day 68 | Inventory, ad-hoc commands, SSH setup |
| Day 69 | Playbooks, modules, handlers |
| Day 70 | Variables, facts, conditionals, loops |
| Day 71 | Roles, templates, Ansible Galaxy, Vault |
| Day 72 | Combining the concepts into an end-to-end deployment |

## 18. Useful commands reference

```bash
# Inventory and connectivity
ansible-inventory -i inventory.ini --graph
ansible all -i inventory.ini -m ping

# Syntax and deployment
ansible-playbook site.yml --syntax-check --ask-vault-pass
ansible-playbook site.yml --check --diff --ask-vault-pass
ansible-playbook site.yml --ask-vault-pass

# Tags
ansible-playbook site.yml --tags docker --ask-vault-pass
ansible-playbook site.yml --tags nginx --ask-vault-pass

# Vault
ansible-vault create group_vars/web/vault.yml
ansible-vault encrypt group_vars/web/vault.yml
ansible-vault view group_vars/web/vault.yml
ansible-vault edit group_vars/web/vault.yml

# Runtime verification
ansible web-server -i inventory.ini -m uri -a "url=http://localhost:8080 status_code=200"
ansible web-server -i inventory.ini -m uri -a "url=http://localhost status_code=200"
ansible web-server -i inventory.ini -b -m command -a "docker ps"
```

## 19. GitHub submission

Suggested repository layout:

```text
2026/
└── day-72/
    ├── day-72-ansible-project.md
    └── screenshots/
        ├── ansible-deploy.png
        ├── ansible-idempotency.png
        ├── docker-ps.png
        ├── http-health-check.png
        └── nexus-live.png
```

Before pushing, check that no secrets or private key files are staged:

```bash
git status
git diff --cached
```

Then commit and push:

```bash
git add 2026/day-72/day-72-ansible-project.md 2026/day-72/screenshots/
git commit -m "docs: add Day 72 Ansible Docker Nginx deployment notes"
git push origin <your-branch>
```

If the project files are also part of the submission, add the relevant Ansible files—but never add `.vault_pass`, private SSH keys, or plaintext credentials.

## 20. Learn in public

Suggested LinkedIn post:

> Completed Day 72 of my #90DaysOfDevOps journey!
>
> I brought together Ansible inventory, playbooks, modules, variables, roles, templates, and Vault to automate a Docker + Nginx deployment on AWS EC2.
>
> The deployment installs Docker, runs a containerized static website, and configures Nginx as a reverse proxy. I also used Ansible Vault to protect credentials and verified the application through HTTP health checks.
>
> A great hands-on lesson in repeatable infrastructure automation—and in troubleshooting the difference between an application working locally and being reachable over the public internet.
>
> #DevOpsKaJosh #TrainWithShubham #Ansible #Docker #Nginx #AWS #DevOps

---

**Project outcome:** The NEXUS static website was successfully deployed to an AWS EC2 instance. The Docker endpoint returned HTTP 200 on port `8080`, host Nginx returned HTTP 200 on port `80`, and the site was confirmed accessible through the EC2 public IPv4 address.

![alt text](image.png)