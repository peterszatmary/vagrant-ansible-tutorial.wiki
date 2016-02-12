# Vagrant with Ansible

## About

**Vagrant** is virtual machine management tool. But for your automatization you need more than just Vagrant.
You need after creation virtual machine also install and configure stuffs in your new vm. Provisioning tools can help you. Examples : Chef, Salt, Puppet, **Ansible**.
Without provisioning you can also have automatization but not so good. You will end up with shell scripts.  


## See

### Project hello-vagrant-ansible 

If you see **Ansible** first time see please directory **hello-vagrant-ansible**. It consist simple example of Vagrant and Ansible integration. You can see there **playbook.yml** and **Vagrantfile**. Playbook does nothing :) because of empty tasks  keyword in playbook.yml.

**Installed**

- bento/debian-7.8-i386 virtual machine (yes 32 bit)
- nothing else (because of example simplicity)



### Project vagrant-with-ansible-linux 

Than you can look at simple Ansible project in directory **vagrant-with-ansible-linux**.


**Installed**

- bento/debian-7.8-i386 virtual machine (yes 32 bit)
- xfce (by JamesSmaldon.xfce role)
- added some apt repositories (just for debian linuxes)
- maven versions 2 and 3
- chromium browser
- unzip


### Project ansible-galaxy-roles

Last project is about role usage. [Roles](http://www.azavea.com/blogs/labs/2014/10/creating-ansible-roles-from-scratch-part-1/) are independent Ansible project that increases the reusability of Ansible. See please directory **ansible-galaxy-roles**.

**Installed**

- xfce (by role peterszatmary.xfce)
- java 1.8 (by role tunght13488.java) 
- gradle (by role MagneDavidsen.gradle)
- jenkins (by role binarytemple.jenkins)
- maven 3 (by role jgoodall.maven3)

**Preparation**

You need to run at first on your local

- ansible-galaxy install peterszatmary.xfce
- ansible-galaxy install tunght13488.java
- ansible-galaxy install MagneDavidsen.gradle
- ansible-galaxy install binarytemple.jenkins
- ansible-galaxy install jgoodall.maven3

This downloads all roles to your local. It is a standard way how to use roles.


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