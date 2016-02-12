# Vagrant with Ansible

## About

**Vagrant** is virtual machine management tool. But for your automatization you need more than just Vagrant.
You need after creation virtual machine also install and configure stuffs in your new vm. Provisioning tools can help you. Examples : Chef, Salt, Puppet, **Ansible**.
Without provisioning you can also have automatization but not so good. You will end up with shell scripts.  

## See

### vagrant-with-

If you see **Ansible** first time see please directory **vagrant-with-ansible-linux**. It consist simple example of Vagrant and Ansible integration. You can see there **playbook.yml** and **Vagrantfile**. Playbook does nothing :) because of empty tasks  keyword in playbook.yml.

Than you can look at simple Ansible project in directory **vagrant-with-ansible-linux**. This project do : 

.....


## Installed

- bento/debian-7.8-i386 virtual machine (yes 32 bit)
- xfce
- chromium browser
- maven
- unzip

Last project is about role usage. Roles are independent Ansible project that increases the reusability of Ansible. See please directory **ansible-galaxy-roles**.


## Pros and cons

**Varant + Ansible ==**

- good generality (Ansible)
- good reusability (Ansible roles)
- failure tolerance : (with Ansible)
- good ability to distribution (because of Vagrant)


**But be careful please.**

- your script can in time be broken because of changes that you cannot influent. For example : package deletion from repository etc.

- in theory (what i see) you can write one script that would work for most of operating systems. How much time will it costs to write this script ? Its better focus on groups of operating systems. For example scripts for all linuxes, all windowses...

- be aware when you use ansible modules like ignore_errors. Its really ok ignore errors in your case ?

- good reusability you have now with [Ansible galaxy and roles](https://galaxy.ansible.com/)

- you have also good generality with Ansible. For example generality is more powerful since version 2 with new module named [package](http://docs.ansible.com/ansible/package_module.html).


## Conclusions

Vagrant like a virtual management tool with Ansible like a provisioning tool are now powerful enough to create automatization for your OS infrastructures.