# Advanced Ansible Playbook Examples – Unit VI

These examples are designed for a disposable Linux lab. Replace inventory groups and paths with values from your own environment.

## 1. Syntax check and dry-run style preview

```bash
ansible-playbook -i inventory.ini site.yml --syntax-check
ansible-playbook -i inventory.ini site.yml --check
ansible-playbook -i inventory.ini site.yml --list-tasks
```

Check mode is not a guarantee that every module can predict every change.

## 2. Install a package and start a service

```yaml
---
- name: Configure web service
  hosts: web
  become: true

  tasks:
    - name: Install Nginx
      ansible.builtin.package:
        name: nginx
        state: present

    - name: Enable and start Nginx
      ansible.builtin.service:
        name: nginx
        state: started
        enabled: true
```

## 3. Use a handler

```yaml
---
- name: Update web configuration
  hosts: web
  become: true

  tasks:
    - name: Deploy configuration file
      ansible.builtin.copy:
        dest: /tmp/int333-web.conf
        content: "server_name int333-lab;\n"
      notify: Restart example service

  handlers:
    - name: Restart example service
      ansible.builtin.debug:
        msg: "A configuration change notified this handler."
```

The debug handler demonstrates notification safely without restarting a real service.

## 4. Use tags

```yaml
---
- name: Tagged tasks
  hosts: web
  tasks:
    - name: Display installation phase
      ansible.builtin.debug:
        msg: "Install phase"
      tags: install

    - name: Display verification phase
      ansible.builtin.debug:
        msg: "Verification phase"
      tags: verify
```

Run only one phase:

```bash
ansible-playbook -i inventory.ini tags.yml --tags verify
```

## 5. Use facts

```yaml
---
- name: Display host facts
  hosts: all
  tasks:
    - name: Display hostname and OS
      ansible.builtin.debug:
        msg: "Host={{ ansible_facts['hostname'] }}, OS={{ ansible_facts['distribution'] }}"
```

## 6. Use a role

Create the standard role structure and put tasks in `roles/webserver/tasks/main.yml`. Then call it from a playbook:

```yaml
---
- name: Apply webserver role
  hosts: web
  become: true
  roles:
    - webserver
```

## 7. Run a playbook

```bash
ansible-playbook -i inventory.ini site.yml
```

Always verify the target hosts before running a playbook with elevated privileges.
