# Introduction
A playbook consists of a list of plays, each play is a list that contains tasks. Playbooks are written in YAML, which, like Python, cares about whitespace. This document will do a walk through of a playbook and will serve as an introduction/explanation to Ansible playbooks and YAML. Specifically when to use YAML constructs when creating a playbook and what they mean.  

This was written using Ansible version 2.4.0
# The Playbook
Below is the playbook we will be looking at today:
`
    ---
    - hosts: webservers
    become: yes
    tasks:
        - name: Install apache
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
`