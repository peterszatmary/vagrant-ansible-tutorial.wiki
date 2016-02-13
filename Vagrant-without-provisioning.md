# Vagrant without provisioning

## About

**Vagrant** is virtual machine management tool. But for your automatization you need more than just Vagrant.
You need after creation virtual machine also install and configure stuffs in your new vm. Provisioning tools can help you. Examples : Chef, Salt, Puppet, **Ansible**.
Without provisioning you can also have automatization but not so good. You will end up with well known shell scripts. And this is not what you need.  

## See

For better understanding see please directory **vagrant-without-ansible-linux**. You can find there just  _Vagrantfile_ and our own script **init.sh** that will do some provisioning.

## Installed

- bento/debian-7.8-i386 virtual machine (yes 32 bit)
- xfce
- virtualbox-guest-*
- unzip
- maven 3.3.9
- chromium browser


## Pros and cons

Disadvantage is that your script will not ok in every time and will not suite all operating systems (low generality).

And if you have already your own scripts you feel that you did just small change in your automatization. You still have

- week generality
- week reusability
- failure tolerance : you must thing about crashes and solve them in scripts

- good ability to distribution (becaues of Vagrant)


Advantage that you have already with Vagrant is good ability to distribute your solution. You have just Vagrantfile and one or more scripts. Better than have big iso file without Vagrant that was created in most cases manually.

## Conclusions

Better than just use Vagrant and scripts is using some provisioning tool like for example Ansible. Without provisioning tool you will end up with scripts or your vagrant file will consist all provisioning. It is not proper way.