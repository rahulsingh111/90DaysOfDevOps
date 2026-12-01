# Ansible Practice Notes: Conditionals, Loops & Server Health Reporting

A practical reference for the Ansible exercises completed across three
Ubuntu servers:

-   `web-server`
-   `app-server`
-   `db-server`

These notes cover conditional task execution, loops, registered command
output, fact usage, and generating server health reports.

------------------------------------------------------------------------

## 1. Lab overview

### Objectives

1.  Run tasks only on selected inventory groups or operating systems.
2.  Create multiple Linux users using Ansible loops.
3.  Gather disk, memory, and service information from remote hosts.
4.  Use registered variables to reuse command output.
5.  Flag disk usage that reaches a defined threshold.
6.  Save a health report on each remote server.

### Prerequisites

-   Ansible installed on the control node.
-   SSH connectivity from the control node to all managed hosts.
-   Managed hosts configured in an inventory file.
-   A remote user with `sudo` privileges when using `become: true`.
-   Python available on managed hosts (normally present on modern Linux
    distributions).

Suggested checks:

``` bash
ansible --version
ansible all -m ping
ansible all -m setup -a "filter=ansible_distribution"
```

Example inventory structure:

``` ini
[web]
web-server ansible_host=WEB_SERVER_PRIVATE_IP

[app]
app-server ansible_host=APP_SERVER_PRIVATE_IP

[db]
db-server ansible_host=DB_SERVER_PRIVATE_IP

[all:vars]
ansible_user=ubuntu
ansible_ssh_private_key_file=~/.ssh/YOUR_KEY.pem
```

Replace the example IPs and key path with the values for your
environment. Keep private keys and credentials out of Git.

------------------------------------------------------------------------

## 2. Conditional tasks (`when`)

Ansible's `when` keyword controls whether a task runs. It is useful when
different servers need different tasks.

### Concepts used

  -----------------------------------------------------------------------
  Feature                             Purpose
  ----------------------------------- -----------------------------------
  `when`                              Runs a task only when an expression
                                      is true

  `group_names`                       Lists the inventory groups to which
                                      the current host belongs

  `ansible_facts`                     Provides facts gathered from a
                                      managed host

  `vars`                              Defines play-level variables

  `default()`                         Supplies a fallback value when a
                                      variable is undefined

  `os_family`                         Identifies a family such as Debian
                                      or RedHat
  -----------------------------------------------------------------------

### Example: `conditional-demo.yml`

This example installs Nginx on web hosts and MySQL on database hosts. It
selects APT or DNF based on the managed host's OS family.

``` yaml
---
- name: Conditional tasks demo
  hosts: all
  become: true
  gather_facts: true

  vars:
    app_env: production

  tasks:
    - name: Install Nginx on Debian-family web servers
      ansible.builtin.apt:
        name: nginx
        state: present
        update_cache: true
      when:
        - "'web' in group_names"
        - ansible_facts['os_family'] == "Debian"

    - name: Install Nginx on RedHat-family web servers
      ansible.builtin.dnf:
        name: nginx
        state: present
      when:
        - "'web' in group_names"
        - ansible_facts['os_family'] == "RedHat"

    - name: Install MySQL server on Debian-family DB servers
      ansible.builtin.apt:
        name: mysql-server
        state: present
        update_cache: true
      when:
        - "'db' in group_names"
        - ansible_facts['os_family'] == "Debian"

    - name: Install a database server on RedHat-family DB servers
      ansible.builtin.dnf:
        name: mariadb105-server
        state: present
      when:
        - "'db' in group_names"
        - ansible_facts['os_family'] == "RedHat"

    - name: Warn when total RAM is below 1 GB
      ansible.builtin.debug:
        msg: "WARNING: This host has less than 1 GB total RAM"
      when: ansible_facts['memtotal_mb'] < 1024

    - name: Run only on Amazon Linux
      ansible.builtin.debug:
        msg: "This is an Amazon Linux machine"
      when: ansible_facts['distribution'] == "Amazon"

    - name: Run only on Ubuntu
      ansible.builtin.debug:
        msg: "This is an Ubuntu machine"
      when: ansible_facts['distribution'] == "Ubuntu"

    - name: Run only in production
      ansible.builtin.debug:
        msg: "Production settings applied"
      when: (app_env | default('development')) == "production"
```

**Package note:** Package names differ by distribution and release. For
example, `mariadb105-server` is not a universal package name. Check the
target OS repositories before using it. If the database requirement is
specifically Oracle MySQL, verify the appropriate repository and package
rather than assuming MariaDB is interchangeable.

### Important OS group distinction

-   Ubuntu/Debian commonly use the `sudo` group for sudo-capable users.
-   RHEL-family systems commonly use the `wheel` group.
-   Do not assume a group exists on every host; verify it or create it
    before assigning users.

### Validate and run

``` bash
ansible-playbook conditional-demo.yml --syntax-check
ansible-playbook conditional-demo.yml --check
ansible-playbook conditional-demo.yml
```

The `--check` option is a simulation and does not guarantee every task
can be fully evaluated without making changes.

------------------------------------------------------------------------

## 3. Loops and user management (`loop`)

The `loop` keyword repeats a task for each item in a list. Each
iteration exposes the current value through `item`.

### Example: `loops-demo.yml`

This example creates three users and installs common packages on
Debian-family hosts.

``` yaml
---
- name: Loops demo
  hosts: all
  become: true
  gather_facts: true

  vars:
    users:
      - name: deploy
        groups: sudo
      - name: monitor
        groups: sudo
      - name: appuser
        groups: users

  tasks:
    - name: Create multiple users
      ansible.builtin.user:
        name: "{{ item.name }}"
        groups: "{{ item.groups }}"
        append: true
        state: present
        create_home: true
      loop: "{{ users }}"

    - name: Install common packages on Debian-family hosts
      ansible.builtin.apt:
        name: "{{ item }}"
        state: present
        update_cache: true
      loop:
        - tree
        - curl
        - git
        - wget
      when: ansible_facts['os_family'] == "Debian"

    - name: Display user and supplementary group
      ansible.builtin.debug:
        msg: "User {{ item.name }} is configured with supplementary group {{ item.groups }}"
      loop: "{{ users }}"
```

**Important:** This exact user list assumes the `sudo` and `users`
groups exist on every target. On RedHat-family systems, use `wheel` for
the administrative group if it exists and is configured for sudo. For a
mixed-OS fleet, define the group per host or select it using OS facts.
Do not blindly use `sudo` or `wheel` on every distribution.

### `groups` and `append`

-   `groups` sets supplementary group membership.
-   `append: true` adds the specified supplementary group without
    removing other supplementary group memberships.
-   `state: present` ensures the user account exists.
-   `create_home: true` ensures a home directory is created.

### Verify user creation

``` bash
ansible all -b -m command -a "id deploy"
ansible all -b -m command -a "id monitor"
ansible all -b -m command -a "id appuser"
```

Validate and run:

``` bash
ansible-playbook loops-demo.yml --syntax-check
ansible-playbook loops-demo.yml --check
ansible-playbook loops-demo.yml
```

------------------------------------------------------------------------

## 4. Server Health Report project

### What the playbook does

The health report playbook:

1.  Gathers facts from every managed host.
2.  Checks filesystem usage for `/`.
3.  Captures memory information using `free -m`.
4.  Lists running systemd services.
5.  Displays a per-host summary.
6.  Prints an alert when root filesystem usage is at least 90%.
7.  Saves a text report under `/tmp` on each managed host.

### Example: `server-report.yml`

``` yaml
---
- name: Server Health Report
  hosts: all
  become: true
  gather_facts: true

  tasks:
    - name: Check root filesystem space
      ansible.builtin.command: df -P -h /
      register: disk_result
      changed_when: false

    - name: Check memory
      ansible.builtin.command: free -m
      register: memory_result
      changed_when: false

    - name: Check running services
      ansible.builtin.command:
        cmd: systemctl list-units --no-pager --type=service --state=running
      register: services_result
      changed_when: false

    - name: Generate health summary
      ansible.builtin.debug:
        msg:
          - "========== {{ inventory_hostname }} =========="
          - "OS: {{ ansible_facts['distribution'] }} {{ ansible_facts['distribution_version'] }}"
          - "IP: {{ ansible_facts.get('default_ipv4', {}).get('address', 'Not available') }}"
          - "Total RAM: {{ ansible_facts['memtotal_mb'] }} MB"
          - "Disk: {{ disk_result.stdout_lines[1] }}"
          - "Running services (first 20):"
          - "{{ services_result.stdout_lines[1:21] }}"

    - name: Flag critical root filesystem usage
      ansible.builtin.debug:
        msg: >-
          ALERT: Root filesystem usage is
          {{ disk_result.stdout_lines[1].split()[4] }}
          on {{ inventory_hostname }}
      when: >
        (disk_result.stdout_lines[1].split()[4]
        | regex_replace('%', '') | int) >= 90

    - name: Save report on the managed host
      ansible.builtin.copy:
        content: |
          =====================================
                  SERVER HEALTH REPORT
          =====================================

          Server: {{ inventory_hostname }}
          OS: {{ ansible_facts['distribution'] }} {{ ansible_facts['distribution_version'] }}
          IP: {{ ansible_facts.get('default_ipv4', {}).get('address', 'Not available') }}
          Total RAM: {{ ansible_facts['memtotal_mb'] }} MB

          DISK USAGE:
          {{ disk_result.stdout }}

          MEMORY DETAILS:
          {{ memory_result.stdout }}

          RUNNING SERVICES (FIRST 20):
          {{ services_result.stdout_lines[1:21] | join('\n') }}

          Checked at: {{ ansible_facts['date_time']['iso8601'] }}

          =====================================
        dest: "/tmp/server-report-{{ inventory_hostname }}.txt"
        owner: root
        group: root
        mode: "0644"
```

### Understanding `register`

`register` stores the result of a task in a variable so later tasks can
use it.

Examples from this playbook:

  Registered variable   Contains
  --------------------- -----------------------------------
  `disk_result`         Result of the `df` command
  `memory_result`       Result of the `free -m` command
  `services_result`     Result of the `systemctl` command

Useful result fields:

-   `stdout`: command output as one string.
-   `stdout_lines`: command output split into lines.
-   `stderr`: standard error output.
-   `rc`: command return code.

### Understanding `changed_when: false`

Read-only commands such as `df`, `free`, and `systemctl list-units`
inspect the server rather than changing it. Setting
`changed_when: false` keeps successful checks from being reported as
configuration changes.

### Understanding the disk alert

The command `df -P -h /` produces predictable,
single-line-per-filesystem output. The playbook reads the root
filesystem's usage percentage from the fifth whitespace-separated field
(`Use%`), removes `%`, converts the result to an integer, and compares
it with `90`.

This is a simple learning example. For production monitoring, consider
handling command failures and parsing filesystem output more
defensively.

### Run and verify

``` bash
ansible-playbook server-report.yml --syntax-check
ansible-playbook server-report.yml
```

Check the generated report files on all hosts:

``` bash
ansible all -b -m shell -a 'ls -lh /tmp/server-report-*.txt'
```

Read one host's report:

``` bash
ansible web-server -b -m command -a \
  "cat /tmp/server-report-web-server.txt"
```

The report is created on each **managed server**, not on the Ansible
control node.

------------------------------------------------------------------------

## 5. Results from the completed lab run

The recorded `server-report.yml` execution completed successfully on all
three hosts.

### Play recap

  Host             OK   Changed   Failed   Unreachable   Skipped
  -------------- ---- --------- -------- ------------- ---------
  `web-server`      6         1        0             0         1
  `app-server`      6         1        0             0         1
  `db-server`       6         1        0             0         1

The one changed task on each host was report-file creation. The disk
alert was skipped because no root filesystem reached the 90% threshold.

### Observed server data

  Host           OS             Private IP shown in run     Total RAM   Root disk usage
  -------------- -------------- ------------------------- ----------- -----------------
  `web-server`   Ubuntu 26.04   `172.31.82.232`                951 MB               30%
  `app-server`   Ubuntu 26.04   `172.31.91.159`                951 MB               33%
  `db-server`    Ubuntu 26.04   `172.31.95.226`                951 MB               35%

All three hosts reported 951 MB of total RAM. This is **total
installed/visible memory**, not current memory utilization. The current
`free -m` output is saved in each report, but the playbook does not yet
calculate a memory-usage percentage.

The service output showed Nginx running on the web and app hosts, and
MySQL running on the database host in the recorded run.

### Report paths

The playbook created these files on the managed hosts:

``` text
/tmp/server-report-web-server.txt
/tmp/server-report-app-server.txt
/tmp/server-report-db-server.txt
```

------------------------------------------------------------------------

## 6. Common errors encountered and fixes

### Error 1: DNF backend could not be detected

Example message:

``` text
Could not detect which major revision of dnf is in use
```

The task was using the DNF module on a host whose gathered facts showed:

``` json
"pkg_mgr": "apt"
```

**Fix:** Select the package module based on the host OS/package manager.
Use `ansible.builtin.apt` for Debian-family hosts and
`ansible.builtin.dnf` for RedHat-family hosts. Do not run DNF on Ubuntu.

### Error 2: `app_env` is undefined

Example:

``` text
'app_env' is undefined
```

The `when` expression referenced a variable that had not been defined.

**Fix:** Define it in `vars`, inventory, or group variables:

``` yaml
vars:
  app_env: production
```

Or provide a fallback:

``` yaml
when: (app_env | default('development')) == "production"
```

### Error 3: `Group wheel does not exist`

Example:

``` text
Group wheel does not exist
```

The loop attempted to add users to `wheel`, but that group was absent on
the Ubuntu hosts.

**Fix:** Use the appropriate existing group. Ubuntu commonly uses
`sudo`; RHEL-family systems commonly use `wheel`. Check group existence
and sudo configuration on each target before assigning membership.

### Error 4: Fact deprecation warnings

Older injected variables such as `ansible_distribution` and
`ansible_memtotal_mb` produced deprecation warnings in the environment
used for the exercise.

**Fix:** Use explicit fact access:

``` yaml
ansible_facts['distribution']
ansible_facts['memtotal_mb']
ansible_facts['distribution_version']
ansible_facts['date_time']['iso8601']
```

------------------------------------------------------------------------

## 7. Ansible commands quick reference

  ------------------------------------------------------------------------------------
  Command                                          Use
  ------------------------------------------------ -----------------------------------
  `ansible --version`                              Check Ansible version

  `ansible all -m ping`                            Test connectivity

  `ansible all -m setup`                           Gather host facts

  `ansible-inventory --graph`                      Display inventory groups

  `ansible-playbook file.yml --syntax-check`       Validate playbook syntax

  `ansible-playbook file.yml --check`              Run in check mode

  `ansible-playbook file.yml`                      Execute playbook

  `ansible-playbook file.yml -v`                   Verbose output

  `ansible-playbook file.yml --limit web-server`   Run against one host

  `ansible all -m command -a "uptime"`             Run an ad-hoc command
  ------------------------------------------------------------------------------------

------------------------------------------------------------------------

## 8. Suggested GitHub repository structure

Keep the examples separate so they are easy to revisit:

``` text
ansible-practice/
├── README.md
├── inventory/
│   └── inventory.ini.example
├── playbooks/
│   ├── conditional-demo.yml
│   ├── loops-demo.yml
│   └── server-report.yml
└── notes/
    └── ansible-conditionals-loops-health-report.md
```

Do not commit private SSH keys, passwords, cloud credentials, real
secret values, or sensitive production inventory data. Use an example
inventory file with placeholders.

### Example Git commands

``` bash
git status
git add README.md notes/ playbooks/
git commit -m "Add Ansible conditionals loops and health report notes"
git push
```

------------------------------------------------------------------------

## 9. Next topics to practice

After these exercises, continue with:

1.  `register` with loops and processing task results.
2.  `failed_when` and `changed_when` for custom task status.
3.  `block`, `rescue`, and `always` for error handling.
4.  Handlers and service restart workflows.
5.  Templates with Jinja2 and the `template` module.
6.  Roles, defaults, vars, handlers, and reusable task structures.
7.  Ansible Vault for secrets.
8.  Delegation and `run_once` for centralized reporting.
9.  Dynamic inventories and cloud automation.

------------------------------------------------------------------------

## 10. Completion checklist

-   [x] Inventory groups for web, app, and database hosts.
-   [x] Gather Ansible facts from all managed hosts.
-   [x] Use `when` for conditional task execution.
-   [x] Select package tasks according to OS family.
-   [x] Define and use playbook variables.
-   [x] Create multiple users with `loop`.
-   [x] Understand supplementary groups and `append`.
-   [x] Capture command output using `register`.
-   [x] Use `stdout` and `stdout_lines`.
-   [x] Use `changed_when: false` for read-only checks.
-   [x] Check disk, memory, and running services.
-   [x] Add a disk-usage threshold alert.
-   [x] Generate a report file on each managed host.
-   [x] Successfully run the health report on all three hosts.

**Lab status: Completed.**
