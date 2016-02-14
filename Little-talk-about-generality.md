# Little talk about generality

Ansible gives you ability to create general script for automatic provision. Question is that for how many operating system is ansible script suitable ? How write more general Ansible scripts ?


## Project ansible-galaxy-roles

You need to find out the generality of all roles. The role that have worst generality will be answer for whole ansible project.


## Project vagrant-with-ansible-linux

You can see usage of **apt_repository** module. Module [apt_repository](http://docs.ansible.com/ansible/apt_repository_module.html) is just for Debian like linuxes so whole project is just in best case for Debian like linuxes. It doesnt matter that we used [package](http://docs.ansible.com/ansible/package_module.html) module  for installation.

## Project vagrant-without-ansible-linux

You can see init.sh. In best case you will have shell script that will be ok for group of opering systems. In this case the script is ok for Debian linuxes because of apt usage.