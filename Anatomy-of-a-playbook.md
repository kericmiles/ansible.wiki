# Introduction
A playbook consists of a list of plays, each play is a list that contains tasks. Playbooks are written in YAML, which, like Python, cares about whitespace. This document will do a walk through of a playbook and will serve as an introduction/explanation to Ansible playbooks and YAML. Specifically when to use YAML constructs when creating a playbook and what they mean.  

This was written using Ansible version 2.4.0
## The Playbook
Below is the playbook we will be looking at today:  
```yaml
---
- hosts: webservers
  become: yes
  tasks:
    - name: install apache
      apt:
        name: apache2
        state: latest
      notify: restart apache

    - name: create empty index if it doesn't exist
      file:
        state: touch
        path: /var/www/html/index.html

    - name: add line to index if not present
      lineinfile:
        state: present
        path: /var/www/html/index.html
        line: '<html>The machine hostname is {{ansible_hostname}}</html>'

  handlers:
  - name: restart apache
    service:
      name: apache2
      state: restarted

- hosts: webservers_alt
  become: yes
  tasks:
    - name: Install apache
      apt:
        name: apache2
        state: latest
      notify: restart apache
      
  handlers:
  - name: restart apache
    service:
      name: apache2
      state: restarted
```
You may also see playbooks written out in with key=value pairs for parts of the syntax like so:
```yaml
- hosts: webservers
  become: yes
  tasks:
    - name: Install apache
      apt: name=apache2 state=latest
      notify: restart apache

    - name: create empty index if it doesn't exist
      file: state=touch path=/var/www/html/index.html
```
While this is a supported way to write playbooks, it is [not recommended by Ansible](https://www.ansible.com/blog/ansible-best-practices-essentials). This style makes it harder to parse what the playbook is doing. If you see the key=value style in Ansible documentation or elsewhere, just keep in mind the recommended way of writing playbooks is using native YAML and not the key=value shorthand.

## Reading YAML
I had some issues reading YAML when I first starting writing playbooks until it clicked. If you are like me then this section is for you. You may notice the dash next to `hosts: webservers`; in YAML the dash indicates an entry in a list. A list entry can have multiple key:value pairs that are on new lines. In the first case the first list item has four key entries (hosts, become, tasks, handlers) and each of these keys has 

## Defining the Playbook
Let's look at the first line:
```yaml
---
```
This line starts every playbook. The three dashes tell the interpreter that this is a YAML document.
```yaml
- hosts: webservers
```
Here we are starting the first play in our playbook.