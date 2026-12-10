Voici le cycle de bootstrap du/des serveurs ansible : 

![image](../img/bootstrap-serveur_ansible_general.png)

Phase 1 — Préparation de la carte
Avec Raspberry Pi Imager, on prépare :
- L'image Ubuntu Server adaptée au Raspberry Pi.
- Le nom d'hôte.
- Le compte initial.
- La clé publique SSH de ton poste d'administration.
- Les paramètres réseau nécessaires au premier démarrage.

Phase 2 — Cloud-init
Cloud-init réalise uniquement les opérations nécessaires pour rendre Ansible opérationnel :
1. Mettre à jour les index de paquets.
2. Installer Git et les prérequis Python.
3. Créer le répertoire de travail.
4. Créer un environnement virtuel Python.
5. Installer une version déterminée d'Ansible.
6. Cloner le dépôt GitHub public en HTTPS.
7. Lancer le playbook de bootstrap.

Phase 3 — Ansible configure son propre serveur

Le playbook de bootstrap configure :
- La configuration Ansible (ansible.cfg, inventaire, variables).
- Les utilisateurs et leurs permissions.
- SSH serveur et client.
- Les clés publiques autorisées.
- La configuration Git.
- La configuration réseau Netplan.
- Les paramètres EEPROM.
- Les outils de diagnostic.

Phase 4 — Fonctionnement normal