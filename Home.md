# Welcome to the Aurora_Wiki

The idea was create a way to automate the configuration of a Dokuwiki server. This project started running on my laptop by eventually would have to go a proper (real) server so the rest of the team could use it. The idea of having to repeat the same process again, motivated the idea of automate the configuration. It's also good to have a way to create a test environment.

## Tools

The tools used to create the virtual machine are [vagrant](https://www.vagrantup.com/) and [Ansible](https://www.ansible.com/). Vagrant requires [VirtualBox](https://www.virtualbox.org/) to be installed on the machine.

## Next steps

The next steps to include in the Ansible playbook is a distribution check since this project only works on CentOS, but not in Ubuntu for example.

I would like to include some basic firewall configuration. That is, open or making sure that the ports already open. There ports are the ports "80" and "443".

## Users

To create a user use the _Admin_ link on top right part of the page. Then, use the link _User manager_, to create users. The first table lists the current users on the Wiki, and below is the option to add ausers.

### Groups

To create a new group simply add that group to the user groups. Groups can be used with ACL to control which pages a user or a group can access.

## ACL

We use ACL (Access Control List) to control what each user or group can see or edit.

## Themes

Playing with other themes.