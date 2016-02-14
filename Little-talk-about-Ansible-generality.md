# Little talk about generality

Ansible gives you ability to create general script for automatic provisioning. That means you can write one Ansible script for more than just one specific operating system. Thats really good. But the question is, for how many operating system is Ansible script suitable ? How can I write more general Ansible scripts ?


## Best practises for more general Ansible provisioning

- use more general [Ansible roles](https://galaxy.ansible.com/list#/roles?page=1&page_size=10)
- use [package module](http://docs.ansible.com/ansible/package_module.html) instead of [specific modules for installing software](http://docs.ansible.com/ansible/list_of_packaging_modules.html) (since Ansible 2.0)
- dont use specific modules at all, try to find out more general ones.
- dont write specific shell scripts
- think, is software specific to operating system ? If yes try to find out if package module can deal with it. If not you need to find other solution.
- in some cases [ignore_errors](http://docs.ansible.com/ansible/playbooks_error_handling.html) module can really help. But be carefull when and how you use it. 


How you can see more general Ansible scripts need more time to create it. Obviously.


## Project ansible-galaxy-roles

You need to find out the generality of all roles. The role that have worst generality will be answer for whole ansible project.


## Project vagrant-with-ansible-linux

You can see usage of **apt_repository** module. Module [apt_repository](http://docs.ansible.com/ansible/apt_repository_module.html) is just for Debian like linuxes so whole project is just in best case for Debian like linuxes. It doesnt matter that we used [package](http://docs.ansible.com/ansible/package_module.html) module  for installation.

## Project vagrant-without-ansible-linux

You can see init.sh. In best case you will have shell script that will be ok for group of operating systems. In this case the script is ok for Debian linuxes because of apt usage.


