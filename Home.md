# Welcome to the Aurora_Wiki

The idea was create a way to automate the configuration of a Dokuwiki server. This project started running on my laptop by eventually would have to go a proper (real) server so the rest of the team could use it. The idea of having to repeat the same process again, motivated the idea of automate the configuration. It's also good to have a way to create a test environment.

## Tools

The tools used to create the virtual machine are [vagrant](https://www.vagrantup.com/) and [Ansible](https://www.ansible.com/). Vagrant requires [VirtualBox](https://www.virtualbox.org/) to be installed on the machine.

## Next steps

The next steps to include in the Ansible playbook is a distribution check since this project only works on CentOS, but not in Ubuntu for example.

I would like to include some basic firewall configuration. That is, open or making sure that the ports already open. There ports are the ports "80" and "443".

## Users

How to create and manage users. Separation between end users and administrators. Different side bars for different group of users or section.

## Themes

Playing with other themes.