# Little talk about generality

Ansible gives you ability to create general script for automatic provision. That means you can write one Ansible script for more than just one specific operating system. That really good.But the question is that for how many operating system is Ansible script suitable ? How can I write more general Ansible scripts ?


## Best practises for more general Ansible provisioning

- use just more general Ansible roles
- use package module instead of specific modules for installing software
- dont use specific modules at all, try to find out more general ones.
- dont write specific shell scripts


## Project ansible-galaxy-roles

You need to find out the generality of all roles. The role that have worst generality will be answer for whole ansible project.


## Project vagrant-with-ansible-linux

You can see usage of **apt_repository** module. Module [apt_repository](http://docs.ansible.com/ansible/apt_repository_module.html) is just for Debian like linuxes so whole project is just in best case for Debian like linuxes. It doesnt matter that we used [package](http://docs.ansible.com/ansible/package_module.html) module  for installation.

## Project vagrant-without-ansible-linux

You can see init.sh. In best case you will have shell script that will be ok for group of opering systems. In this case the script is ok for Debian linuxes because of apt usage.


