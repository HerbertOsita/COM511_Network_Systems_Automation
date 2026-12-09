[Personal Learning Record](../../personal_journal/personal_journal.md) | [Session Notes](../sessions/README.md) 

# Session 2

## Topics covered
This session covered the automation of networks using Vagrant, VirtualBox, SSH, and Ansible:

* Virtual machine creation and management using Vagrant and VirtualBox.
* Connection to remote servers through SSH, both password and key-based.
* Automation of administrative activities using Ansible from a controlling server.
* Writing Ansible inventory files, host groupings, and YAML scripts.
* Using the Ansible Ping module to test connectivity.
* Determining the OS family by collecting facts about the system.
* Installing and configuring Apache on Ubuntu and Rocky Linux, along with firewall configuration.
* Usage of Ansible roles so that one script works for different OSs.



## Personal Notes and research following this session
This was my first hands-on encounter with infrastructure automation, which affected my perspective on server configuration. With Vagrant, I got to define machines using code, and with Ansible, I could describe the state I wished for many machines at once.

My lab setup was a host-only network with three virtual machines:

Virtual machine	    IP address	     Operating system
ansible_controller	192.168.56.10	      Ubuntu
ubuntu_1	          192.168.56.20	      Ubuntu
rocky_1	            192.168.56.30	      Rocky Linux

I spent most of my time resolving an SSH authentication issue: Ansible would keep authenticating via the vagrant account instead of admin, leading to "permission denied" and "unreachable" errors. I logged into each machine individually to verify that the admin account worked, verified the problem was inventory-related and not networking-related, and fixed the username. In the process of experimenting with key authentication, I mistakenly stored an SSH key with the incorrect filename, preventing ssh-copy-id from recognizing it automatically.

Overall, it seems that automation merely shifts troubleshooting without eliminating it. Most problems were either related to identities and configurations, and reading the error message proved to be way more helpful than randomly issuing commands.

Research and References
* https://github.com/HerbertOsita/COM511_Network_Systems_Automation/blob/main/myPracticeCourseWork/session2/docs/sessionNotes.md
* https://developer.hashicorp.com/vagrant/docs
* https://www.virtualbox.org/manual/
* https://docs.ansible.com/ansible/latest/inventory_guide/intro_inventory.html
* https://docs.ansible.com/ansible/latest/playbook_guide/index.html
* https://docs.ansible.com/ansible/latest/collections/ansible/builtin/ping_module.html
* https://httpd.apache.org/docs/

## Exercises and results
Exercise 2.1 and 2.2 - Virtual Machine and SSH conection.
The virtual network was established, and I connected to the controller using vagrant ssh ansible_controller. Then I tested my connection to each host:

ssh admin@192.168.56.10
ssh admin@192.168.56.20
ssh admin@192.168.56.30

Conclusion: all three devices recognized the admin account, showing that both the host and login details were correct before I even considered Ansible.

Exercise 2.3 - Testing Ansible Connectivity
The first ping test didn’t work since Ansible was using the incorrect SSH username. I fixed the inventory:

[controllers]
ansible_controller ansible_host=192.168.56.10

[ubuntu_hosts]
ubuntu_1 ansible_host=192.168.56.20

[rocky_hosts]
rocky_1 ansible_host=192.168.56.30

[all:vars]
ansible_user=admin

and re-ran:
ansible -i inventory.ini all -m ping -u admin -k

Results: All 3 hosts returned SUCCESS with “ping”: “pong”. There were some python interpreter discovery warnings but no problems.











## Summary of learning
*What did you learn through these exercises*
