Voici le cycle de bootstrap du/des serveurs ansible : 

![image](../img/bootstrap-serveur_ansible_general.png)

Phase 1 — Prepare boot media with Raspberry Pi Imager
- Raspberry Pi Imager writes corresponding Ubuntu Server.
- Provide cloud-init configuration files(user-data, meta-data and network-config).

Phase 2 — Cloud-init
Cloud-init is responsible for the initial system provisioning required to execute Ansible. It prepares the bootstrap account, configures SSH access, installs the required dependencies and retrieves the Ansible repository.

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
