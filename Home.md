# Welcome to the Aurora_Wiki!

The idea was create a way to automate the configuration of a Dokuwiki server. This project started running on my laptop by eventually would have to go a proper (real) server so the rest of the team could use it. The idea of having to repeat the same process again, motivated the idea of automate the configuration.

# Tools

The tools in use are Vagrant and Ansible. This was my first experience with Vagrant and it was a revelation. It's so easy to start and learn that I was wondering why I didn't started earlier. But there is a noise in my head about the security of the images. Who made them? How secure they are? We see quite often of doggy apps in the Google Android store, and I think about the images that we use with Vagrant. Ansible is well established and it's very powerful.


# Next steps

The next steps to include in the Ansible playbook is a distribution check since this project only works on CentOS, but not in Ubuntu for example.

I would like to include some basic firewall configuration. That is, open or making sure that the ports already open. There ports are the ports "80" and "443".