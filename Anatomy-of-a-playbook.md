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
```
You may also see playbooks written out in with key=value pairs for parts of the syntax like so:
```yaml
- hosts: webservers
  become: yes
  tasks:
    - name: install apache
      apt: name=apache2 state=latest
      notify: restart apache

    - name: create empty index if it doesn't exist
      file: state=touch path=/var/www/html/index.html
```
While this is a supported way to write playbooks, it is [not recommended by Ansible](https://www.ansible.com/blog/ansible-best-practices-essentials). This style makes it harder to parse what the playbook is doing. If you see the key=value style in Ansible documentation or elsewhere, just keep in mind the recommended way of writing playbooks is using native YAML and not the key=value shorthand.

## Reading YAML
I had some issues reading YAML when I first starting writing playbooks until it clicked. If you are like me then this section is for you. You may notice the dash next to `- hosts: webservers`; in YAML the dash indicates an entry in a list. A list entry can have multiple key:value pairs that are on new lines. In our playbook the first (and only) list entry has four keys (*hosts*, *become*, *tasks*, *handlers*) and each of these keys has a value (*webservers*, *yes*, a list, a list, respectively). In this playbook there is only one root list entry but you can add more entries. Each entry uses those same four keys to perform other tasks on hosts. Remember that new list entries start with the dash and any line that is at the same indent level as the line with the dash is another key for that list entry.  

Of the four keys in our list entry there are two that also contain lists themselves as values: tasks and handlers. You can see that tasks has a list that contains three list entries and those entries have multiple keys. If we look at the first list entry for tasks we can see that it has three keys: *name*, *apt*, *notify*. 
```yaml
tasks:
  - name: install apache
    apt:
      name: apache2
      state: latest
    notify: restart apache
```
One of the keys, apt, has multiple keys itself but no dash which means it is not a list. Since both of the lines below apt are indented but do not have a dash, they are read as **properties** of the apt key. Each of these properties has their own key and value.  

For our purposes today the main YAML constructs we will be using are lists and properties.

## Defining the Playbook
Let's look at the first line:
```yaml
---
```
This line starts every playbook. The three dashes tell the interpreter that this is a YAML document.
```yaml
- hosts: webservers
```
Here we are starting the first play in our playbook. Each play is defined in a YAML as a list entry and has to have at least two keys, hosts and tasks (or roles). These entries can be in any order as long as they are present. The hosts entry can either be a individual host in the inventory or an inventory group.
```yaml
become: yes
```
This line will have the playbook run as root. This can be added as an argument to the command to run the playbook
```yaml
tasks:
  - name: install apache
    apt:
      name: apache2
      state: latest
    notify: restart apache
```
This is where the action happens. The tasks section contains all of the tasks that will run on the hosts defined earlier. Each separate task is a list entry under this section and contain one or more modules. Modules are scripts created by Ansible (or you!) that are able to be used execute changes on remote hosts and have defined arguments that allow for easy consumption. A complete list of all modules available can be found on [Ansible's documentation site](http://docs.ansible.com/ansible/latest/modules_by_category.html).
```yaml
- name: add line to index if not present
  lineinfile:
    state: present
    path: /var/www/html/index.html
    line: '<html>The machine hostname is {{ansible_hostname}}</html>'
```
Further down the playbook we see an example of a variable, `{{ansible_hostname}}`. Variables can be set by a variety of sources including the command line and the inventory file. This particular variable will be set when Ansible runs through the fact gathering phase of the host, which provides the playbook run with a wide range of information that you can use in your playbooks. Be sure to wrap any variables in your playbooks with single or double quotes since curly brackets single the start of a dictionary in YAML.
```yaml
handlers:
- name: restart apache
  service:
    name: apache2
    state: restarted
```
And finally we have handlers. The line `notify: restart apache` in our first task kicks off this handler if there was a change that was required to be made by that task. This means if Apache wasn't installed or a new version was found the handler will be run and apache will be restarted.


