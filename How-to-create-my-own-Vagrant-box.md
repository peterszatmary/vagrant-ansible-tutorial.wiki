# How to create my own Vagrant box

If you want own box with own linux that is not in box [repository](https://atlas.hashicorp.com/boxes/search) than this guide will help you.

## What is box ##


Box consist your virtual machine and few additional software at least :

- Package manager
- SSH
- SSH user so Vagrant can connect
- Perhaps Chef, Puppet, etc. but not strictly required.


In addition to this, each provider may require additional software. 

**Creating a base box is actually provider-specific.**


## Creating own vagrant box ##


**Atlas** and **Packer** will help and is strongly recommend to use them. Simplify things.

**Packer** creates reproducible builds for your base boxes, **Atlas** automates the builds.


1. install [Packer](https://packer.io/) 
2. Go to https://atlas.hashicorp.com/ create new account and log in
3. Go to **Build Vagrant boxes with Packer and Atlas** and follow the straightforward guide.  



