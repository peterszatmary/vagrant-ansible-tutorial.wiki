# How to create my own Vagrant box

If you want own box with own linux that is not in box [repository](https://atlas.hashicorp.com/boxes/search) than this guide will help you.

## What is box ##


Box consist your os and few additional software at least :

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
3. Go to **Build Vagrant boxes with Packer and Atlas** 

![4.png](https://bitbucket.org/repo/568LqB/images/3376544285-4.png)

4. Create build for box.

![creating-vagrant-box-1.png](https://bitbucket.org/repo/568LqB/images/609713316-creating-vagrant-box-1.png)

Do you have template ? If you say no, GUI creates for you basic Packet project with template.json that need to be changed for you.

### template.json ###


```
#!java

{
    "push": {
      "name": "",
      "vcs": true
    },
    "variables": {
        "atlas_username": "{{env `ATLAS_USERNAME`}}",
        "atlas_name": "{{env `ATLAS_NAME`}}"
    },
    "provisioners": [
        {
            "type": "shell",
            "scripts": [
                "scripts/base.sh",
                "scripts/virtualbox.sh",
                "scripts/vmware.sh",
                "scripts/vagrant.sh",
                "scripts/dep.sh",
                "scripts/cleanup.sh",
                "scripts/zerodisk.sh"
            ],
            "override": {
                "virtualbox-iso": {
                    "execute_command": "echo 'vagrant'|sudo -S bash '{{.Path}}'"
                },
                "vmware-iso": {
                    "execute_command": "echo 'vagrant'|sudo -S bash '{{.Path}}'"
                }
            }
        }
    ],
    "builders": [
        {
            "type": "virtualbox-iso",
            "boot_command": [
                "<esc><esc><enter><wait>",
                "/install/vmlinuz noapic preseed/url=http://{{ .HTTPIP }}:{{ .HTTPPort }}/preseed.cfg ",
                "debian-installer=en_US auto locale=en_US kbd-chooser/method=us ",
                "hostname={{ .Name }} ",
                "fb=false debconf/frontend=noninteractive ",
                "keyboard-configuration/modelcode=SKIP keyboard-configuration/layout=USA keyboard-configuration/variant=USA console-setup/ask_detect=false ",
                "initrd=/install/initrd.gz -- <enter>"
            ],
            "headless": true,
            "boot_wait": "10s",
            "disk_size": 20480,
            "guest_os_type": "Ubuntu_64",
            "http_directory": "http",
            "iso_checksum": "7eb3b7e9261aa7fda811dae53f5ecb80",
            "iso_checksum_type": "md5",
            "iso_url": "http://icode.sk/linuxmint-17-xfce-dvd-32bit.iso",
            "ssh_username": "vagrant",
            "ssh_password": "vagrant",
            "ssh_port": 22,
            "ssh_wait_timeout": "1000s",
            "shutdown_command": "echo '/sbin/halt -h -p' > shutdown.sh; echo 'vagrant'|sudo -S bash 'shutdown.sh'",
            "guest_additions_path": "VBoxGuestAdditions_{{.Version}}.iso",
            "virtualbox_version_file": ".vbox_version"
        },
        {
            "type": "vmware-iso",
            "boot_command": [
                "<esc><esc><enter><wait>",
                "/install/vmlinuz noapic preseed/url=http://{{ .HTTPIP }}:{{ .HTTPPort }}/preseed.cfg ",
                "debian-installer=en_US auto locale=en_US kbd-chooser/method=us ",
                "hostname={{ .Name }} ",
                "fb=false debconf/frontend=noninteractive ",
                "keyboard-configuration/modelcode=SKIP keyboard-configuration/layout=USA keyboard-configuration/variant=USA console-setup/ask_detect=false ",
                "initrd=/install/initrd.gz -- <enter>"
            ],
            "boot_wait": "10s",
            "disk_size": 20480,
            "guest_os_type": "Ubuntu-64",
            "headless": true,
            "http_directory": "http",
            "iso_checksum": "7eb3b7e9261aa7fda811dae53f5ecb80",
            "iso_checksum_type": "md5",
            "iso_url": "http://icode.sk/linuxmint-17-xfce-dvd-32bit.iso",
            "skip_compaction": true,
            "ssh_username": "vagrant",
            "ssh_password": "vagrant",
            "ssh_port": 22,
            "ssh_wait_timeout": "1000s",
            "shutdown_command": "echo '/sbin/halt -h -p' > shutdown.sh; echo 'vagrant'|sudo -S bash 'shutdown.sh'",
            "tools_upload_flavor": "linux"
        }
    ],
    "post-processors": [
        [{
            "type": "vagrant",
            "keep_input_artifact": false
        },
        {
            "type": "atlas",
            "only": ["vmware-iso"],
            "artifact": "{{user `atlas_username`}}/{{user `atlas_name`}}",
            "artifact_type": "vagrant.box",
            "metadata": {
                "provider": "vmware_desktop",
                "version": "0.0.1"
            }
        },
        {
            "type": "atlas",
            "only": ["virtualbox-iso"],
            "artifact": "{{user `atlas_username`}}/{{user `atlas_name`}}",
            "artifact_type": "vagrant.box",
            "metadata": {
                "provider": "virtualbox",
                "version": "0.0.1"
            }
        }]
    ]
}
```

I changed **ssh_wait_timeout**, **iso_checksum**, **iso_checksum_type**, **iso_url**.


![creating-vagrant-box-2.png](https://bitbucket.org/repo/568LqB/images/3661846849-creating-vagrant-box-2.png)

3. ...

![creating-vagrant-box-3.png](https://bitbucket.org/repo/568LqB/images/4219769977-creating-vagrant-box-3.png)

3. ...


![creating-vagrant-box-5.png](https://bitbucket.org/repo/568LqB/images/695787332-creating-vagrant-box-5.png)
