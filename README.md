# Automatisation d'infrastructure avec Ansible

Déploiement automatisé d'un serveur web **Nginx** avec **Ansible** (playbooks et rôles) sur un nœud cible **Docker**, depuis une machine de contrôle **Kali Linux** (VirtualBox).

> Projet réalisé dans le cadre de ma formation en ingénierie informatique (spécialité **Systèmes et Réseaux**), ISI Kef – Université de Jendouba.

## Table des matières

- [Présentation du projet](#présentation-du-projet)
- [Architecture](#architecture)
- [Prérequis](#prérequis)
- [Structure du projet](#structure-du-projet)
- [1. Installation d'Ansible](#1-installation-dansible)
- [2. Inventaire et nœud cible](#2-inventaire-et-nœud-cible)
- [3. Playbooks](#3-playbooks)
- [4. Rôles Ansible](#4-rôles-ansible)
- [Résultats obtenus](#résultats-obtenus)
- [Problèmes rencontrés et solutions](#problèmes-rencontrés-et-solutions)
- [Points d'attention sécurité](#points-dattention-sécurité)
- [Commandes de vérification](#commandes-de-vérification)
- [Pistes d'amélioration](#pistes-damélioration)
- [Technologies utilisées](#technologies-utilisées)

## Présentation du projet

Ce projet illustre les bases de l'**automatisation d'infrastructure** (*Infrastructure as Code*) avec **Ansible**, l'un des outils DevOps les plus utilisés en entreprise : au lieu d'installer un serveur à la main, on décrit son état final dans des fichiers YAML, et Ansible l'applique.

### Pourquoi automatiser ?

| Avantage | Description |
|---|---|
| **Reproductibilité** | Un playbook donne la même configuration sur 1 ou 1000 serveurs |
| **Gain de temps** | Ce qui prend des heures à la main se fait en quelques minutes |
| **Documentation vivante** | Le playbook est à la fois le script et la documentation |
| **Traçabilité** | Les fichiers YAML versionnés avec Git gardent l'historique de chaque modification |

### Les 4 étapes du projet

```
1. Contrôle   →  Installer Ansible sur la machine de contrôle
2. Inventaire →  Définir les nœuds cibles dans un fichier d'inventaire
3. Playbooks  →  Automatiser l'installation de Nginx
4. Rôles      →  Organiser le code en rôles réutilisables
```

## Architecture

```
Machine hôte Windows
└── VirtualBox
    └── VM Kali Linux (machine de contrôle)
        ├── Ansible 2.20.3
        ├── Docker 28.5.2
        └── Conteneur Docker : node1 (nœud cible)
            ├── Ubuntu 22.04
            ├── SSH (port 2222 de Kali → port 22 du conteneur)
            ├── Python 3.10
            └── Nginx 1.18.0 (déployé par Ansible)
```

```
[Kali Linux]  ──SSH──►  [node1 / Ubuntu 22.04]
   Ansible                  Nginx déployé
   (contrôle)               (nœud cible)
```

> **Pourquoi Docker plutôt qu'une seconde VM ?**
> Docker est léger et rapide à mettre en place. Pour Ansible, un conteneur accessible en SSH et équipé de Python se comporte comme un vrai serveur Linux distant.

## Prérequis

- Machine virtuelle **Kali Linux** (VirtualBox) avec accès Internet
- **Ansible** ≥ 2.14
- **Docker** ≥ 24.0
- **sshpass** (authentification SSH par mot de passe)

## Structure du projet

```
ansible-projet/
├── ansible.cfg                  # Configuration générale
├── inventaire/
│   └── hosts.ini                # Déclaration des nœuds cibles
├── playbooks/
│   ├── test.yml                 # Playbook de validation
│   ├── install_nginx.yml        # Playbook direct (sans rôle)
│   └── site.yml                 # Playbook principal (via le rôle)
├── roles/
│   └── nginx/
│       ├── tasks/main.yml       # Tâches d'installation
│       ├── handlers/main.yml    # Redémarrage conditionnel
│       ├── files/index.html     # Page d'accueil personnalisée
│       ├── defaults/main.yml    # Variables par défaut
│       ├── meta/main.yml        # Métadonnées du rôle
│       ├── tests/               # Fichiers de test générés par ansible-galaxy
│       └── vars/main.yml        # Variables internes
└── captures/                    # Captures d'écran du README
```

> Le projet local contient aussi des dossiers vides (`inventaire/group_vars/`, `templates/`, `roles/nginx/templates/`), qui ne sont pas versionnés par GitHub.

![Structure du projet](captures/04-structure-projet.png)
*Arborescence du projet affichée avec `ls -R`.*

## 1. Installation d'Ansible

Ansible s'installe **uniquement sur la machine de contrôle** (Kali). Les nœuds cibles n'ont besoin que de SSH et de Python.

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y ansible
ansible --version
```

![Version d'Ansible](captures/01-version-ansible.png)
*Ansible core 2.20.3 installé via `apt` (`/usr/bin/ansible`), avec Python 3.13.14.*

## 2. Inventaire et nœud cible

### Création du nœud cible (conteneur Docker)

```bash
# Installer Docker
sudo apt install -y docker.io
sudo systemctl enable --now docker

# Créer le conteneur node1 (SSH exposé sur le port 2222)
sudo docker run -d --name node1 -p 2222:22 ubuntu:22.04 sleep infinity

# Installer SSH, sudo et Python dans le conteneur
sudo docker exec -it node1 bash -c "apt update && apt install -y openssh-server sudo python3"

# Créer l'utilisateur ansible
sudo docker exec -it node1 bash -c "useradd -m -s /bin/bash ansible && echo 'ansible:<MOT_DE_PASSE_LAB>' | chpasswd && usermod -aG sudo ansible"

# Démarrer SSH
sudo docker exec -it node1 bash -c "mkdir -p /var/run/sshd && service ssh start"

# Tester la connexion
ssh ansible@localhost -p 2222
```

![Conteneur Docker](captures/02-conteneur-docker.png)
*Conteneur `node1` (Ubuntu 22.04) actif, port 2222 de l'hôte redirigé vers le port 22 du conteneur.*

### Inventaire (`inventaire/hosts.ini`)

```ini
[local]
localhost ansible_connection=local

[webservers]
node1 ansible_host=127.0.0.1 ansible_port=2222 ansible_user=ansible ansible_password=<MOT_DE_PASSE_LAB> ansible_ssh_common_args='-o StrictHostKeyChecking=no'

[all:children]
local
webservers
```

![Inventaire](captures/05-inventaire.png)
*Fichier d'inventaire (mot de passe masqué).*

### Configuration générale (`ansible.cfg`)

```ini
[defaults]
inventory         = inventaire/hosts.ini
host_key_checking = False
roles_path        = roles/

[privilege_escalation]
become        = False
become_method = sudo
become_user   = root
```

### Test de connexion

```bash
sudo apt install -y sshpass
ansible all -m ping
```

![Test ping](captures/03-ping-ansible.png)
*`ansible all -m ping` : `localhost` et `node1` répondent `pong`. Les avertissements violets concernent l'interpréteur Python détecté automatiquement (voir « Pistes d'amélioration »).*

## 3. Playbooks

Un **playbook** est un fichier YAML qui liste, dans l'ordre, les tâches à exécuter sur les machines cibles.

### Playbook de validation (`playbooks/test.yml`)

```yaml
---
- name: Test Ansible de base
  hosts: local
  tasks:
    - name: Afficher un message
      debug:
        msg: "Ansible fonctionne sur {{ ansible_hostname }}"

    - name: Vérifier l'espace disque
      command: df -h
      register: disk_space

    - name: Afficher le résultat
      debug:
        var: disk_space.stdout_lines
```

```bash
ansible-playbook playbooks/test.yml
```

### Playbook Nginx (`playbooks/install_nginx.yml`)

```yaml
---
- name: Installer et configurer Nginx sur node1
  hosts: webservers
  become: true
  become_method: sudo
  vars:
    ansible_become_password: <MOT_DE_PASSE_LAB>

  tasks:
    - name: Mettre à jour le cache apt
      apt:
        update_cache: yes

    - name: Installer Nginx
      apt:
        name: nginx
        state: present

    - name: Démarrer Nginx
      service:
        name: nginx
        state: started

    - name: Vérifier que Nginx tourne
      command: nginx -v
      register: nginx_version

    - name: Afficher la version de Nginx
      debug:
        var: nginx_version.stderr
```

```bash
ansible-playbook playbooks/install_nginx.yml
```

## 4. Rôles Ansible

Un **rôle** range un playbook en modules réutilisables (tâches, handlers, fichiers, variables), pour pouvoir le réutiliser sur d'autres projets.

```bash
ansible-galaxy init roles/nginx
```

### Tâches (`roles/nginx/tasks/main.yml`)

```yaml
---
- name: Mettre à jour le cache apt
  apt:
    update_cache: yes
  become: true

- name: Installer Nginx
  apt:
    name: nginx
    state: present
  become: true
  notify: Redémarrer Nginx

- name: Démarrer et activer Nginx
  service:
    name: nginx
    state: started
    enabled: yes
  become: true

- name: Déployer la page d'accueil personnalisée
  copy:
    src: index.html
    dest: /var/www/html/index.html
    mode: '0644'
  become: true
```

![Tâches du rôle](captures/08-role-nginx.png)
*Contenu de `roles/nginx/tasks/main.yml`.*

### Handler (`roles/nginx/handlers/main.yml`)

Un **handler** ne s'exécute que si une tâche l'a déclenché avec `notify` : ici, Nginx n'est redémarré que s'il vient d'être installé ou modifié.

```yaml
---
- name: Redémarrer Nginx
  service:
    name: nginx
    state: restarted
  become: true
```

### Variables par défaut (`roles/nginx/defaults/main.yml`)

```yaml
---
nginx_port: 80
```

### Page d'accueil (`roles/nginx/files/index.html`)

```html
<!DOCTYPE html>
<html>
<head><title>Mon Projet Ansible</title></head>
<body>
    <h1>Bienvenue sur node1</h1>
    <p>Cette page a été déployée automatiquement par un rôle Ansible !</p>
</body>
</html>
```

### Playbook principal (`playbooks/site.yml`)

```yaml
---
- name: Déployer Nginx via le rôle sur node1
  hosts: webservers
  become: true
  vars:
    ansible_become_password: <MOT_DE_PASSE_LAB>
  roles:
    - nginx
```

```bash
ansible-playbook playbooks/site.yml
```

## Résultats obtenus

![Exécution du playbook](captures/06-playbook.png)
*Exécution de `site.yml` : 5 tâches `ok`, dont 1 `changed` (mise à jour du cache apt), 0 échec.*

![Test HTTP](captures/07-nginx-http.png)
*Requête HTTP vers le nœud : statut 200, serveur `nginx/1.18.0 (Ubuntu)` et page « Bienvenue sur node1 » renvoyée.*

| Test | Commande | Résultat |
|---|---|---|
| Ansible installé | `ansible --version` | `ansible [core 2.20.3]` |
| Ping de tous les nœuds | `ansible all -m ping` | `localhost` et `node1` : SUCCESS |
| Déploiement via le rôle | `ansible-playbook playbooks/site.yml` | `ok=5 changed=1 failed=0` |
| Service HTTP | `ansible webservers -m uri -a "url=http://localhost:80"` | `status: 200` |
| Page personnalisée | `return_content=yes` | « Bienvenue sur node1 » |

## Problèmes rencontrés et solutions

### Problème 1 : `Unable to locate package ansible`

**Symptôme :** `sudo apt install ansible` échoue, paquet introuvable.
**Cause :** cache APT non à jour, ou dépôts manquants.
**Solution :** mettre à jour les dépôts avec `sudo apt update`, puis relancer l'installation (voir l'étape 1). En dernier recours, installer avec `pip` :

```bash
sudo apt install -y python3-pip
pip3 install ansible --break-system-packages
```

### Problème 2 : pas de connexion Internet depuis la VM

**Symptôme :** `Temporary failure in name resolution`.
**Cause :** une adresse IP statique codée en dur dans le profil NetworkManager créait un conflit de routage, malgré le mode DHCP.
**Solution :**

```bash
sudo nmcli connection modify "Wired connection 1" ipv4.method auto
sudo nmcli connection modify "Wired connection 1" -ipv4.addresses ""
sudo nmcli connection modify "Wired connection 1" -ipv4.gateway ""
sudo nmcli connection down "Wired connection 1"
sudo nmcli connection up "Wired connection 1"
```

### Problème 3 : dépendances circulaires entre paquets Kali

**Symptôme :** `apt upgrade` bloqué sur `pyinstaller-hooks-contrib ↔ pyinstaller ↔ python3-pyinstaller`.
**Cause :** conflit de transition de paquets propre à Kali Linux (distribution *rolling release*), sans rapport avec Ansible.
**Solution :**

```bash
sudo dpkg --remove --force-remove-reinstreq --force-depends \
  python3-pyinstaller-hooks-contrib pyinstaller-hooks-contrib \
  pyinstaller python3-pyinstaller powershell-empire

sudo dpkg --configure --force-depends kali-linux-headless
sudo dpkg --configure --force-depends kali-linux-default
sudo dpkg --configure -a
sudo apt --fix-broken install
```

### Problème 4 : `Missing sudo password`

**Symptôme :** `ansible all -m ping` échoue avec `Task failed: Missing sudo password`.
**Cause :** `ansible.cfg` forçait `become = True` globalement, sans mot de passe sudo.
**Solution :** passer `become = False` dans `ansible.cfg` et activer `become` uniquement dans les playbooks qui en ont besoin, avec `ansible_become_password`.

### Problème 5 : conflit de clés SSH après recréation d'un conteneur

**Symptôme :** `WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!`.
**Cause :** un nouveau conteneur a une nouvelle clé SSH d'hôte, mais l'ancienne est encore mémorisée dans `known_hosts`.
**Solution :** supprimer l'ancienne entrée (le port est celui du conteneur, ici `2222`).

```bash
ssh-keygen -f '/root/.ssh/known_hosts' -R '[127.0.0.1]:2222'
ssh-keygen -f '/root/.ssh/known_hosts' -R '[localhost]:2222'
```

### Problème 6 : verrou apt résiduel après une interruption

**Symptôme :** `Failed to lock /var/lib/apt/lists/` après un `Ctrl+C` pendant un playbook.
**Cause :** l'agent distant d'Ansible est resté actif sur le nœud cible et tenait encore le verrou apt.
**Solution :**

```bash
# Dans le conteneur
ps aux | grep python
kill -9 <PID>
rm -f /var/lib/apt/lists/lock /var/lib/dpkg/lock-frontend /var/lib/dpkg/lock
dpkg --configure -a
```

### Problème 7 : conteneurs arrêtés après le redémarrage de Docker

**Symptôme :** tous les conteneurs en statut `Exited (255)`.
**Cause :** le redémarrage du service Docker de l'hôte arrête tous les conteneurs.
**Solution :**

```bash
sudo docker start node1
sudo docker exec -it node1 service ssh start
sudo docker exec -it node1 service nginx start
```

## Points d'attention sécurité

Ce projet est un **laboratoire** : certains choix simplifient les tests mais ne conviendraient pas en production.

| Choix du lab | Risque | En production |
|---|---|---|
| Mot de passe dans l'inventaire et les playbooks | Secret lisible par quiconque ouvre le dépôt | Clés SSH + **Ansible Vault** |
| `host_key_checking = False` | Pas de vérification de l'identité du serveur | Garder la vérification activée |
| Connexion SSH par mot de passe | Attaque par force brute possible | Désactiver le mot de passe, clés uniquement |
| Travail en `root` sur la machine de contrôle | Droits excessifs | Utilisateur dédié avec `sudo` |

Dans ce dépôt, le mot de passe réel est remplacé par `<MOT_DE_PASSE_LAB>`.

## Commandes de vérification

```bash
ansible --version                       # Ansible installé
sudo docker ps                          # Conteneurs actifs
ansible all -m ping                     # Connexion à tous les nœuds
ansible-playbook playbooks/site.yml     # Déploiement complet
ansible webservers -m uri -a "url=http://localhost:80 return_content=yes"   # Nginx répond
ansible node1 -m setup | grep ansible_distribution   # Informations système du nœud
```

## Pistes d'amélioration

- Remplacer l'authentification par mot de passe par des **clés SSH** et chiffrer les secrets avec **Ansible Vault**
- Supprimer l'avertissement Python en fixant l'interpréteur : `interpreter_python = auto_silent` dans `ansible.cfg`, ou `ansible_python_interpreter=/usr/bin/python3` dans l'inventaire
- Construire l'image du nœud avec un **Dockerfile** (SSH et Python inclus) pour ne plus configurer le conteneur à la main
- Utiliser **Docker Compose** pour gérer plusieurs nœuds cibles
- Ajouter un template **Jinja2** pour générer la page d'accueil à partir de variables
- Ajouter un test automatique avec **Molecule** ou `ansible-lint`

## Technologies utilisées

| Outil | Version | Rôle |
|---|---|---|
| Ansible | 2.20.3 | Automatisation de l'infrastructure |
| Docker | 28.5.2 | Conteneurisation du nœud cible |
| Nginx | 1.18.0 | Serveur web déployé automatiquement |
| Kali Linux | 2026 | Machine de contrôle |
| Ubuntu | 22.04 | Système du nœud cible (conteneur) |
| Python | 3.13 (contrôle) / 3.10 (cible) | Requis par Ansible |

## Auteure

**Fatma Benmaaouia** – étudiante en ingénierie informatique (Systèmes et Réseaux), ISI Kef, Université de Jendouba
GitHub : [benmaaouiafatma23-commits](https://github.com/benmaaouiafatma23-commits)
