Voici le cycle de bootstrap du/des serveurs ansible : 

![image](../img/bootstrap-serveur_ansible_general.png)

Phase 1 — Prepare boot media with Raspberry Pi Imager
- Raspberry Pi Imager writes corresponding Ubuntu Server.
- Provide cloud-init configuration files.
- Configure hostname, bootstrap account and SSH key.
- Define initial network configuration.

Phase 2 — Cloud-init
Cloud-init is only responsible for the configuration of Ansible and the recuperation of git code.

- cloud-init executes on first boot.
- Install Git and Ansible.
- Clone the Ansible repository.
- Install and enable the systemd bootstrap service.

![image](../img/bootstrap-serveur_ansible_cloud-init.png)

Phase 3 — Ansible bootstrap
- Execute the bootstrap playbook on the raspberry
- Create permanent accounts (ansible and administrator).
- Configure SSH and the server.
- Validate configuration before disabling the temporary bootstrap account.

Phase 4 — updates operation with Ansible